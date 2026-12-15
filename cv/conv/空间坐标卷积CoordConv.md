---
date: 2026-12-13
tags:
  - cv
  - conv
---
CoordConv是计算机视觉与深度学习中用于增强标准卷积层**空间位置感知能力**的一种轻量模块（出自 Uber ATG 论文 _An Intriguing Failing of Convolutional Neural Networks and the CoordConv Solution_, NeurIPS 2018）。

标准2D卷积具有平移等变性，依赖于共享卷积核在特征图上的滑动虽然能带来参数少、泛化强的优势，但是会导致卷积本身缺乏显式的绝对空间坐标信息。

于是在我们需要把像素或者特征位置映射到坐标空间的任务里，比如目标检测边界框回归、关键点/中心点定位、图像生成、空间变换或者机器人视觉抓取/位姿估计里，网络往往需要靠边缘填充逐层向外渗入位置线索，收敛慢且坐标映射精度有限。

这个卷积模块不改变卷积核本身的计算形式，但是执行常规卷积之前，会向输入特征图HxWxC拼接额外的坐标通道，通常为2个通道，它们分别编码归一化的行坐标i和列坐标j（常见做法是将范围线性映射到 $[-1, 1]$，或 $[0, 1]$ 并乘以缩放因子），输入通道数从C变为C+2，随后直接送入常规Conv。并且还会具有3D/空间扩展，在一些点云、体素或者特定的几何任务里，也可以按需拼接Z轴坐标或者极径等空间通道，原理完全一致。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797155408193-256z3ly6.webp)
![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797155419670-repr9no9.webp)

## 优点

优点来说很明显，他很轻量，仅需要少量的输入通道，参数量和计算开销很小。可以即插即用替换普通的conv2D，就能带来很大的空间定位和几何映射精度，在一些坐标回归、中心点预测、姿态/空间变换等任务里通常能加快收敛并提升定位表现。

## 缺点

显式注入坐标会导致削弱纯粹的平移不变/等变性；如果训练数据分布范围固定，比如说图像尺寸或者物体常见位置比较集中，会导致超出训练范围的泛化需要留意坐标归一化方式。

而且这个并非万能的增益，在一些纯纹理分布或者强局部特征任务中，收益可能不明显甚至略降，更适合空间位置敏感的头部head或特征融合层。

## 代码实现

使用torch实现的思路很简单，根据输入特征图的 `H` 和 `W` 生成归一化的行、列坐标网格，沿通道维度（`dim=1`）拼到输入张量上，再送入 `nn.Conv2d`。


```python
import torch
import torch.nn as nn


class CoordConv2d(nn.Module):
    """
    2D Coordinate Convolution 模块。
    将归一化的 y（行）、x（列）坐标通道拼接到输入特征图后执行标准 2D 卷积。
    """

    def __init__(
        self,
        in_channels: int,
        out_channels: int,
        kernel_size: int | tuple[int, int] = 3,
        stride: int | tuple[int, int] = 1,
        padding: int | tuple[int, int] = 0,
        dilation: int | tuple[int, int] = 1,
        groups: int = 1,
        bias: bool = True,
        with_r: bool = False,
        coord_range: tuple[float, float] = (-1.0, 1.0),
    ) -> None:
        super().__init__()
        self.with_r = with_r
        self.coord_range = coord_range

        extra_channels = 3 if with_r else 2
        self.conv = nn.Conv2d(
            in_channels=in_channels + extra_channels,
            out_channels=out_channels,
            kernel_size=kernel_size,
            stride=stride,
            padding=padding,
            dilation=dilation,
            groups=groups,
            bias=bias,
        )
        # 缓存 (H, W) 对应的坐标张量，随模型移动 device/dtype 自动同步
        self.register_buffer("_coord_cache", None, persistent=False)

    def _build_coords(self, h: int, w: int, device: torch.device, dtype: torch.dtype) -> torch.Tensor:
        low, high = self.coord_range
        # 行坐标 y: [H, 1]，列坐标 x: [1, W]
        y = torch.linspace(low, high, steps=h, device=device, dtype=dtype).view(h, 1).expand(h, w)
        x = torch.linspace(low, high, steps=w, device=device, dtype=dtype).view(1, w).expand(h, w)

        if self.with_r:
            # 以中心为原点的归一化半径（默认映射到 [-1, 1] 时中心为 0）
            center_y = 0.5 * (low + high)
            center_x = 0.5 * (low + high)
            r = torch.sqrt((x - center_x) ** 2 + (y - center_y) ** 2)
            coords = torch.stack([y, x, r], dim=0)  # [3, H, W]
        else:
            coords = torch.stack([y, x], dim=0)  # [2, H, W]

        return coords.unsqueeze(0)  # [1, C_extra, H, W]

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        b, _, h, w = x.shape

        if (
            self._coord_cache is None
            or self._coord_cache.shape[-2:] != (h, w)
            or self._coord_cache.device != x.device
            or self._coord_cache.dtype != x.dtype
        ):
            self._coord_cache = self._build_coords(h, w, x.device, x.dtype)

        coords = self._coord_cache.expand(b, -1, h, w)
        out = torch.cat([x, coords], dim=1)
        return self.conv(out)
```

使用方法：

```python
if __name__ == "__main__":
    device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

    # 1. 标准 CoordConv2d（新增 2 个坐标通道）
    layer = CoordConv2d(in_channels=64, out_channels=128, kernel_size=3, padding=1).to(device)
    x = torch.randn(2, 64, 32, 32, device=device)
    y = layer(x)
    print("标准 CoordConv2d 输出形状:", y.shape)  # torch.Size([2, 128, 32, 32])

    # 2. 带半径通道的 CoordConv2d（新增 3 个通道：y, x, r）
    layer_r = CoordConv2d(in_channels=64, out_channels=128, kernel_size=3, padding=1, with_r=True).to(device)
    y_r = layer_r(x)
    print("带 r 通道输出形状:", y_r.shape)      # torch.Size([2, 128, 32, 32])

    # 3. 梯度反传检查（坐标通道无学习参数，仅通过 conv 传播梯度）
    loss = y.sum()
    loss.backward()
    assert x.grad is not None and layer.conv.weight.grad is not None
    print("反向传播梯度检查通过")
```


## 场景结合

我举个比较切合实际的场景，那就是比如单目3D轴向预测蓝莓的轴向。这个不是普通的图像语义，而是和图像空间位置、几何关系密切相关的三维方向，使用空间坐标卷积可以给cnn补充一个普通卷积不容易直接获取的信息：特征究竟来自于图像的哪个位置。

我们输入一张128x128的图像，希望预测：

$$
 \mathbf{y}=(y_x,y_y,y_z) 
$$

其中：

- \(y_x\)：饼轴在图像水平方向的分量。
- \(y_y\)：饼轴在图像垂直方向的分量。
- \(y_z\)：饼轴在相机深度方向的分量。

普通 CNN 的卷积核主要提取局部纹理、边缘、形状等特征，他可以识别得到蓝莓的果粉、花萼的纹理、果实的边缘、凹陷的区域，但是却没有直接接受到一个明确的坐标通道，告诉卷积模块这个花萼特征在果实中心朝向哪里，虽然 CNN 可以通过感受野、边界效应等间接学习位置信息，但这并不是普通卷积最擅长的事情。

因此我们通过coordconv增加了坐标通道，假设目标蓝莓中心位于裁剪图像中心，花萼中心位于右上方，二维投影方向大致为：

$$
\mathbf{d}_{2D}= \begin{bmatrix} u_{\text{calyx}}-u_{\text{center}}\\ v_{\text{calyx}}-v_{\text{center}} \end{bmatrix} 
$$
模型需要从 RGB 图像中推断这种空间关系，进而预测三维单位向量：

$$
 \mathbf{y}_{3D}= \begin{bmatrix} y_x\\y_y\\y_z \end{bmatrix} 
$$
CoordConv 提供的坐标信息，能够帮助网络建立：
$$
 \text{图像位置} \longrightarrow \text{局部空间关系} \longrightarrow \text{三维方向预测} 
$$
除此以外这个设计和后面的中心先验注意力实际上是配合使用的，我们要使用注意力计算：
$$
A(u,v)= \operatorname{Softmax} \left( S(u,v)-\lambda r^2 \right) 
$$
其中：

$$
 r^2=u^2+v^2 
$$
coordconv的u、v、r^2 让特征提取网络可以感知空间位置， 中心先验注意力的$-\lambda r^2$ 可以让注意力倾向于图像中心。这样就可以给网络提供空间信息，还可以提供空间先验，特别是 $r^2$在 CoordConv 中可以帮助网络学习径向位置相关的纹理模式，而在 Attention 中则直接参与注意力权重计算。

## 改良手段

如果只对单个通道做全局的softmax(8x8权重和恒为1.0)，再把同一个 pooled_feat 送进同一个 MLP 同时输出 。如果果实的花萼完全不可见，softmax会把1.0的注意力全部押在反光、阴影交接或者角落邻果上，导致遮挡分支被假的峰值误导，轴向回归需要盯紧几像素的花萼局部峰值，而遮挡判别与扁球倾角需要看整颗中心果球的轮廓全貌，两者特征需求相反。

### 遮挡问题

那么我们就需要拆分成双分支的解耦头，方向分支（DSNT / Soft-Argmax 热力图头）：在高分辨率特征图上预测花萼相对果心的 2D概率热力图，并且做可微期望坐标来提取期望坐标u,v，在这个基础上结合轮廓特征回归y_z，具备天然的几何平移/旋转归纳偏置（比全连接 MLP 硬回归 3D 向量准得多）。

要做遮挡分支的优化的话，我们需要使用中心掩膜全局池化头，单独对中心圆域（r ≤ 0.85）做 Masked Avg+Max Pool 判别 vis_logit，彻底摆脱 Softmax 假峰值干扰。



