---
date: 2026-12-13
tags:
  - cv
  - backbone
  - dl
---
这两个模型是很值得学习的，代表了CNN中两种的设计思路，在我重点学习开发之前，也就是做视觉开发的那段时间里，这两个骨架模型帮助我完成了很多的任务。这两种模型的设计哲学各有不同，通过这个笔记我们可以记录其相关性和各个侧重的不同地方。

RestNet-18通过残差连接让网络能够稳定地加深，我们在这里重点是理解残差快、Shortcut、特征图尺寸变化。残差连接这些内容很基础，而且也是非常的出名，是Kaiming团队做出来的成果，也就是那个暗通道先验的作者，我个人也很喜欢他。

MobilNet是通过深度可分离卷积等轻量化设计，减少计算量和参数量，重点是理解Depthwise Convolution、Pointwise Convolution，以及为什么它比普通卷积更省计算。我们需要清楚的是，当我们输入了一张WxH的RGB图片之后，特征图经过了每一层的时候。尺寸、通道数和语义信息分别发生了什么变化。

## 模型的整体

RestNet-18 是微软研究院提出的残差网络，主要用于解决的核心问题是CNN越堆越深，训练会变得更加困难，普通的卷积网络是：

$$
 x \rightarrow Conv \rightarrow ReLU \rightarrow Conv \rightarrow ReLU \rightarrow y 
$$
如果我们希望这两层卷积学习一个映射：
$$
 y=H(x) 
$$
那么ResNet的思路就是不让网络直接学习完整的H，而是学习残差：
$$
 F(x)=H(x)-x 
$$
最终输出得到：
$$
 \boxed{y=F(x)+x} 
 
$$
这就是残差连接（Residual Connection，也叫 Shortcut）。

普通的网络需要让新的层学习Hx = x，但是残差网络就只需要学习F = 0，可以让网络更容易保留原有的信息。但是最重要的优势就是梯度传播，对于 $y=F(x)+x$ 来说，求导可以得到：
$$
 \frac{\partial y}{\partial x} = \frac{\partial F(x)}{\partial x}+1 
$$
其中的恒等映射项 1，为梯度提供了一条直接传播路径。

ResNet-18使用BasicBlock，一个基本模块通常包含了3x3卷积，BatchNorm、ReLU、3x3卷积、BatchNorm、和输入ShortCut相加、ReLU。

可以写成：

$$
 y=ReLU(BN(Conv_2(\cdots))+x) 
$$
当输入和输出的通道数、空间尺寸不同时，需要对 Shortcut 做变换，通常使用 1×1 卷积调整通道数和步长。

### ResNet-18 的整体结构

|阶段|BasicBlock 数量|输出通道|空间尺寸（224 输入）|
|---|---|---|---|
|Conv1|—|64|112×112|
|MaxPool|—|64|56×56|
|Layer1|2|64|56×56|
|Layer2|2|128|28×28|
|Layer3|2|256|14×14|
|Layer4|2|512|7×7|
|原始分类头|—|1000|1×1|
这里的 18 指的是网络中主要的带权重层数，并不是说它只有 18 个模块。

### MobileNet 的结构

MobileNet的设计哲学和ResNet不一样，ResNet更强调深层网络的训练效果，这个更强调用更少的参数量、计算量；更低的推理延迟，更加适合移动设备和嵌入式设备。

它的设计思想之一是深度可分离卷积。普通的卷积是输入特征图 $H\times W\times C_{in}$ ， 输出特征图：

$$
 H\times W\times C_{out} 
$$
使用一个 $3\times3$ 普通卷积，其计算量大约为：
$$

 FLOPs=H W C_{in}C_{out}K^2 
$$
其中K=3，普通卷积同时可以完成两件事情：

提取空间特征、融合不同的通道的信息。但是MobileNet会将两件事拆开，深度卷积会对每个输入的通道执行一个卷积核，如果说输入通道有32个通道，就分别进行32次卷积：

$$
 FLOPs_{DW}=HW C_{in}K^2 
$$
它负责提取每个通道内部的空间特征。

第二步的Pointwise Conv 会使用1v1卷积来融合不同通道的信息：
$$
 FLOPs_{PW}=HW C_{in}C_{out} 
$$
它负责通道之间的信息交互。两者结合后的计算量：
$$
 FLOPs_{DS} = HW C_{in}(K^2+C_{out}) 
$$
与普通卷积相比，计算量比例为：

$$
 \frac{FLOPs_{DS}}{FLOPs_{Standard}} = \frac{1}{C_{out}}+\frac{1}{K^2} 
$$
假设 K=3，输出通道数为 64：

$$
 \frac{1}{64}+\frac{1}{9} \approx 0.1267 
$$
理论计算量约为普通卷积的 12.7%。

>注意：这是卷积部分的理论计算量比较，不代表实际推理速度一定提升相同比例。实际速度还取决于硬件、内存访问和算子实现。

MobileNet还有不同的版本，而是一个系列。

|版本|核心设计|主要特点|
|---|---|---|
|MobileNetV1|Depthwise Separable Conv|经典轻量化卷积|
|MobileNetV2|Inverted Residual + Linear Bottleneck|倒残差结构|
|MobileNetV3|NAS + SE + h-swish 等|进一步优化移动端性能|
我个人使用的是**MobileNetV3-Small。** 他有几个机制值得去了解，分别是倒残差和SE注意力机制和h-swish激活函数。

倒残差是传统残差块的优化版本，传统版本在较宽的通道空间里进行计算，MobileNetV2/V3 的倒残差块则采用：

$$
 C \rightarrow tC \rightarrow tC \rightarrow C' 
$$

其中：

- Expansion：1×1 卷积扩展通道数。
- Depthwise：进行空间卷积。
- Projection：1×1 卷积压缩通道数。

它与 ResNet 的残差块有明显区别。

SE注意力机制会根据通道的重要程度来为每个通道分配不同的权重，假设网络提取了 100 个通道的特征，其中一些通道更关注果实的花萼、一些关注果粉纹理、一些关注背景，SE 尝试学习每个通道的重要性：
$$
 \hat{x}_c=s_c x_c 
$$

其中 $s_c$ 是学习到的通道权重。

h-swish激活函数：
$$
h\text{-}swish(x)=x\frac{ReLU6(x+3)}{6} 
$$
是swish的一种计算友好的近似形式。

## 实践

这里我将自己训练的蓝莓轴向预测的模型结构给放出来，v1的基线设计了BasicDiscAxisNet+CoordSpatialAxisHead：

```mermaid
flowchart TD
    A["输入 rgb<br/>[B,3,128,128]"] --> B["v1 Backbone<br/>resnet18 / mobilenet_v3_small<br/>末端 stride 调整，输出 8×8 特征"]
    B --> C["feat_map<br/>ResNet18: 512×8×8<br/>MobileNetV3-Small: 576×8×8"]
    C --> D["CoordSpatialAxisHead"]

    subgraph H1["v1 单路耦合头"]
        D --> D1["构造坐标通道<br/>gx, gy, r²"]
        D1 --> D2["concat(feat_map, gx, gy, r²)<br/>Conv3×3+BN+Hardswish<br/>Conv1×1+Hardswish"]
        D2 --> D3["1×1 spatial_attn<br/>+ center prior: -gain·r²"]
        D3 --> D4["Softmax 空间注意力<br/>attn_weights [B,1,8,8]"]
        D4 --> D5["加权池化<br/>pooled_feat = Σ fused·attn"]
        D4 --> D6["期望坐标<br/>centroid = (Σgx·attn, Σgy·attn)"]
        D5 --> D7["MLP<br/>Linear(H+2→160)<br/>Hardswish Dropout0.15<br/>Linear(160→5)"]
        D6 --> D7
        D7 --> D8["拆分 raw<br/>axis3 / vis_logit / raw_kappa"]
        D8 --> D9["axis = L2 normalize<br/>kappa = softplus(raw_kappa)+1<br/>vis_prob = sigmoid(vis_logit)"]
    end

    D9 --> O1["训练输出<br/>axis, vis_logit, kappa"]
    D9 --> O2["导出输出 axis_and_vis<br/>[B,4] = axis3 + vis_prob"]
```

v1的设计主要是单尺度8x8末端特征；固定图像中心先验`-gain·r²` 加在空间注意力 logits 上，轴向、可见度、`kappa` 由同一个 MLP 耦合输出，导出时只输出 `axis_and_vis = [axis_x, axis_y, axis_z, vis_prob]`。

末端stride调整：

```python
# v1 resnet18
base.layer4[0].conv1.stride = (1, 1)
base.layer4[0].downsample[0].stride = (1, 1)

# v1 mobilenet_v3_small
base.features[9].block[1][0].stride = (1, 1)

# v2 ResNet18FullFPNBackbone 里同样两行
base.layer4[0].conv1.stride = (1, 1)
base.layer4[0].downsample[0].stride = (1, 1)

# v2 MobileNetV3FPNBackbone
base.features[9].block[1][0].stride = (1, 1)
```

指的是把backbone最后一个下采样阶段的卷积步长从2改成1，从而让末端特征图的分辨率翻倍。


```mermaid
flowchart LR
    I["rgb 128×128"] --> C1["conv1 7×7 s2<br/>64×64"]
    C1 --> MP["maxpool 3×3 s2<br/>32×32"]
    MP --> L1["layer1<br/>64ch 32×32"]
    L1 --> L2["layer2 s2<br/>128ch 16×16"]
    L2 --> L3["layer3 s2<br/>256ch 8×8"]
    L3 --> L4["layer4 s2<br/>512ch 4×4"]
```

BN+Hardswish的代码：

```python
nn.Conv2d(in_ch, out_ch, kernel_size=3, padding=1, bias=False),
nn.BatchNorm2d(out_ch),
nn.Hardswish(),
```

这是一个标准的卷积->批归一化->激活函数三件套，其中BN是批归一化，hardswish是一种廉价的平滑激活函数，是swish的硬近似，两者组合的目的：**先让卷积输出的分布稳定，再送入一个平滑、非线性、移动端友好的激活**。

对每个通道 `c`，在一个 mini-batch 的所有样本和空间位置上统计：

​![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797174356986-r19mkzdr.webp)

其中 `γ`、`β` 是可学习的仿射参数（初始 `γ=1, β=0`），`ε` 是数值稳定项（默认 `1e-5`）。

v1的输出是直接用MLP来回归3D分量输出：

```mermaid
flowchart LR
    A["pooled_feat + spatial_centroid"] --> B["MLP<br/>Linear(H+2→160)<br/>Hardswish Dropout<br/>Linear(160→5)"]
    B --> C["raw [B,5]"]
    C --> D["raw[:, :3] → axis_raw"]
    C --> E["raw[:, 3] → vis_logit"]
    C --> F["raw[:, 4] → raw_kappa"]
    D --> G["axis = F.normalize(axis_raw, p=2, dim=1)<br/>得到单位向量 [x,y,z]"]
```


问题有点大，对遮挡/背面果，回归到错误的半球；训练容易不稳定，因为raw值尺度不受控；没有利用果心-花萼这条几何的线索；


v2整体结构：三种16x16 FPN Backbone + 解耦双分支头：

```mermaid
flowchart TD
    A["输入 rgb<br/>[B,3,128,128]"] --> B["v2 Backbone 三选一"]

    subgraph BB["16×16 FPN Backbone"]
        B --> F["resnet18_fpn_v2<br/>ResNet18FullFPNBackbone"]
        B --> L["resnet18_fpn_lite_v2<br/>ResNet18LiteFPNBackbone"]
        B --> M["mobilenet_v3_fpn_v2<br/>MobileNetV3FPNBackbone"]

        subgraph FPN_FULL["Full FPN"]
            F1["stem + layer1 + layer2<br/>c2:128×16×16"] --> F2["layer3<br/>c3:256×8×8"]
            F2 --> F3["layer4 stride 改 1<br/>c4:512×8×8"]
            F1 --> F4["lat2:128→256"]
            F2 --> F5["concat(c3,c4)<br/>768→256 lat34"]
            F3 --> F5
            F5 --> F6["上采样到 16×16"]
            F4 --> F7["相加 + fpn_smooth<br/>256×16×16"]
            F6 --> F7
        end

        subgraph FPN_LITE["Lite FPN，剪除 layer4"]
            L1["stem + layer1 + layer2<br/>c2:128×16×16"] --> L2["layer3<br/>c3:256×8×8"]
            L1 --> L3["lat2:128→224"]
            L2 --> L4["lat3:256→224<br/>上采样到 16×16"]
            L3 --> L5["相加 + fpn_smooth<br/>224×16×16"]
            L4 --> L5
        end

        subgraph FPN_MOBILE["MobileNetV3 FPN"]
            M1["stage_16<br/>24×16×16"] --> M2["stage_8<br/>576×8×8"]
            M1 --> M3["lat_16:24→192"]
            M2 --> M4["lat_8:576→192<br/>上采样到 16×16"]
            M3 --> M5["相加 + fpn_smooth<br/>192×16×16"]
            M4 --> M5
        end
    end

    F7 --> H["DecoupledDualBranchAxisHead"]
    L5 --> H
    M5 --> H

    H --> O["训练输出<br/>axis, vis_logit, kappa, aux"]
    O --> E["导出 axis_and_vis<br/>[B,4]"]
```


v2则是用几何先验+学习残差的方式，把2D关键点偏移映射成一个球面几何先验向量，再让MLP学一个残差去修正。


```mermaid
flowchart TD
    F["feat_map 16×16"] --> DC["dir_conv"]
    DC --> CM["center_mlp → c_hat = (cu, cv)"]
    DC --> RAW["calyx_heatmap_conv → raw_calyx_map"]
    RAW --> DSNT["DSNT Softmax<br/>calyx_weights"]
    DSNT --> CUV["calyx_uv_pred = (pu, pv)"]

    CM --> DELTA["Δu = (pu-cu, pv-cv)"]
    CUV --> DELTA
    DELTA --> SCALE["scaled_duv = Δu · inv_r"]
    SCALE --> RHO["rho² = ||scaled_duv||²"]
    RHO --> GEOZ["geo_z = -sqrt(relu(1-rho²)+eps)"]
    SCALE --> GP["geo_prior_vec = [scaled_duv_x, scaled_duv_y, geo_z]"]
    GEOZ --> GP

    DC --> APP["appear_vec<br/>LayerNorm(calyx_local_feat, berry_contour_feat)"]
    APP --> AIN["axis_in"]
    CM --> AIN
    CUV --> AIN
    SCALE --> AIN
    GEOZ --> AIN
    RHO --> AIN
    AIN --> AML["axis_mlp → 4维"]
    AML --> RES["res_xyz = axis_mlp[:, :3]"]
    AML --> KAP["raw_kappa = axis_mlp[:, 3]"]

    GP --> COMB["combined = res_xyz + geo_gain · geo_prior_vec"]
    RES --> COMB
    COMB --> NORM["axis = F.normalize(combined)"]
    NORM --> OUT["单位向量 [x,y,z]"]
    KAP --> KOUT["kappa = softplus(raw_kappa)+1"]
```


```python
delta_uv = calyx_uv_pred - center_uv_pred
scaled_duv = delta_uv * inv_r
rho_sq = torch.sum(scaled_duv * scaled_duv, dim=-1, keepdim=True)
geo_z = -torch.sqrt(F.relu(1.0 - rho_sq) + 1e-4)
geo_prior_vec = torch.cat([scaled_duv, geo_z], dim=-1)  # (B, 3)

raw_axis_out = self.axis_mlp(axis_in)                   # (B, 4)
combined_axis = raw_axis_out[:, :3] + geo_g * geo_prior_vec
axis = F.normalize(combined_axis, p=2.0, dim=1, eps=1e-6)
kappa = F.softplus(raw_axis_out[:, 3]) + 1.0
```


