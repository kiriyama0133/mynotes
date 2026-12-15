---
date: 2026-12-13
tags:
  - loss
  - cv
  - dl
  - torch
---
冯米赛斯-费舍尔分布简称vMF，是单位球面比如如 $\mathbb{S}^2 \subset \mathbb{R}^3$上的方向概率分布，可以把它看作欧氏空间高斯分布（正态分布）在球面上的“自然对应物”。

## 余弦相似度和余弦损失的基本形式

余弦损失经常在人脸识别任务里使用，思想是关注向量之间的夹角/方向，而不是向量的绝对长度模长。

人脸特征通常分布在超球面上（同一人的特征向量方向接近，不同人的特征向量方向分离）；蓝莓轴向任务里，预测轴向和真值本身就是单位球面上的方向向量。

设两个非零向量 $\mathbf{a}, \mathbf{b} \in \mathbb{R}^d$，夹角为 $\theta \in [0, \pi]$：

$$\cos\theta = \frac{\mathbf{a}^\top \mathbf{b}}{\Vert{}\mathbf{a}\Vert{}_2\,\Vert{}\mathbf{b}\Vert{}_2}$$

当两者都已经做过 $L_2$ 归一化（即 $\Vert{}\hat{\mathbf{a}}\Vert{}_2 = \Vert{}\hat{\mathbf{b}}\Vert{}_2 = 1$）时，余弦相似度直接退化为内积：

$$\cos\theta = \hat{\mathbf{a}}^\top \hat{\mathbf{b}}$$

常见的余弦损失写法有几种等价或近似形式：

**基础余弦距离损失**：

$$\mathcal{L}_{\cos} = 1 - \cos\theta$$

取值范围 $[0, 2]$：同向（$\theta=0^\circ$）时为 $0$，正交（$\theta=90^\circ$）时为 $1$，完全反向（$\theta=180^\circ$）时为 $2$；

平方余弦损失 / 球面欧氏距离平方： 由于 $\Vert{}\hat{\mathbf{a}} - \hat{\mathbf{b}}\Vert{}_2^2 = 2 - 2\cos\theta = 2(1 - \cos\theta)$，在单位球面上，**余弦损失和欧氏距离平方是严格线性相关的**。

测地角损失：$$\mathcal{L}_{\text{ang}} = \theta = \arccos(\text{clip}(\cos\theta, -1+\epsilon, 1-\epsilon))$$
相比于均方根MSE误差直接回归特征向量或者3D方向向量来说，余弦损失更优秀。MSE 会强迫网络去拟合向量的长度变化，而人脸识别看重的是“身份方向”而非特征范数大小；方向对了但模长不对，仍会产生较大 MSE。

人脸识别中余弦损失的演进：

纯余弦损失只衡量“两个向量是不是朝同一方向”，但在**多类别开集人脸识别**（训练集 ID 和测试集 ID 不重叠）中，光靠拉近同类、推远异类往往不够，特征在超球面上的类间间隔（Margin）可能太小，导致测试时出现误判。于是衍生出了著名的角度间隔系列：

- **CosineFace（AM-Softmax）**：对目标类别的 $\cos\theta_y$ 减去一个固定边距 $m$（例如 $\cos\theta_y - m$），要求同类相似度不仅要高，还要比异类高出 $m$。
- **ArcFace（Additive Angular Margin）**：直接在角度空间加边距，即 $\cos(\theta_y + m)$。相比在 $\cos\theta$ 上加减，在 $\theta$ 上加 $m$ 的几何意义更清晰——在超球面上强迫同类样本之间留出明确的角度间隔 $m$（弧度），判别边界更干净。
- **SphereFace**：在角度上做乘法（如 $\cos(m\theta_y)$），早期训练难度和数值稳定性不如 ArcFace/CosineFace 容易调。

在3D方向/法向量/饼轴预测任务中，预测目标本质是单位球面上的点$\mathbf{y} \in \mathbb{S}^{d-1}$，用 vMF 建模能把**方向误差**和预测置信度（不确定性）统一起来。

在人脸识别任务中，输出头就不再是一个普通的mlp回归头，而是分成了训练时的分类/角度margin头和推理时的特征嵌入层。现代人脸识别模型的尾部一般是特征聚合和投影层，带BN+FC，而非普通MLP：

Backbone 提取特征图后，常用 **Flatten / Global Pool / GDC（Global Depthwise Conv）** 接一个**全连接层（Linear，通常不加激活函数）**，再接一个 **BatchNorm1d**，最后做 **$L_2$ 归一化**，得到单位球面上的特征向量 $\mathbf{x} \in \mathbb{R}^D$（$\Vert{}\mathbf{x}\Vert{}_2 = 1$）。

为什么很少用多层非线性 MLP 直接叠在最后？因为人脸特征需要在超球面上保持平滑、紧凑且泛化到**未见过的身份（Open-Set）**，过多非线性层容易过拟合训练集的特定 ID。

## vMF

vMF 分布的数学形式与直觉：

在 $d$ 维单位球面 $\mathbb{S}^{d-1}$（满足 $\Vert{}\mathbf{x}\Vert{}_2 = \Vert{}\boldsymbol{\mu}\Vert{}_2 = 1$）上，vMF 分布的概率密度函数为：

$$p(\mathbf{x} \mid \boldsymbol{\mu}, \kappa) = C_d(\kappa) \exp\left(\kappa\,\boldsymbol{\mu}^\top \mathbf{x}\right)$$

**平均方向 / 均值方向 $\boldsymbol{\mu} \in \mathbb{S}^{d-1}$**：球面上的“中心方向”，相当于高斯分布的均值 $\mu$。
**集中度参数 $\kappa \ge 0$**：相当于高斯分布中方差 $\sigma^2$ 的倒数（$1/\sigma^2$），决定分布围绕 $\boldsymbol{\mu}$ 的集中程度：
- $\kappa \to 0$：趋近球面上的均匀分布，表示极度不确定（比如被严重遮挡、视角模糊时）。
- $\kappa$ 很大：样本高度集中在 $\boldsymbol{\mu}$ 附近，表示预测非常确定（比如清晰可见、几何线索明确时）。
**归一化常数 $C_d(\kappa)$**：保证在球面上积分等于 $1$。对于 $d=3$（三维单位球面 $\mathbb{S}^2$），解析形式非常干净：
$$C_3(\kappa) = \frac{\kappa}{4\pi \sinh(\kappa)}$$

注意 $\boldsymbol{\mu}^\top \mathbf{x} = \cos\theta$（$\theta$ 是 $\mathbf{x}$ 与 $\boldsymbol{\mu}$ 之间的夹角），因此指数部分直接由**夹角余弦**驱动。

给定真实单位方向标签 $\mathbf{y}$ 和网络预测的 $(\hat{\boldsymbol{\mu}}, \hat{\kappa})$，最大似然估计等价于最小化**负对数似然（Negative Log-Likelihood, NLL）**：

$$\mathcal{L}_{\text{NLL}}(\hat{\boldsymbol{\mu}}, \hat{\kappa}; \mathbf{y}) = -\log p(\mathbf{y} \mid \hat{\boldsymbol{\mu}}, \hat{\kappa}) = -\log C_3(\hat{\kappa}) - \hat{\kappa}\,(\hat{\boldsymbol{\mu}}^\top \mathbf{y})$$

把 $C_3(\hat{\kappa}) = \frac{\hat{\kappa}}{4\pi\sinh(\hat{\kappa})}$ 代入并去掉与参数无关的常数项（如 $\log(4\pi)$），同时注意到 $\hat{\boldsymbol{\mu}}^\top \mathbf{y} = 1 - (1 - \hat{\boldsymbol{\mu}}^\top \mathbf{y})$：

- 令余弦误差 $e_{\cos} = 1 - \hat{\boldsymbol{\mu}}^\top \mathbf{y} \ge 0$，则 $-\hat{\kappa}\,\hat{\boldsymbol{\mu}}^\top \mathbf{y} = \hat{\kappa}\,e_{\cos} - \hat{\kappa}$。
    
- 另一部分来自 $-\log C_3(\hat{\kappa})$，当 $\hat{\kappa}$ 较大时 $\sinh(\hat{\kappa}) \approx \frac{1}{2}e^{\hat{\kappa}}$，因此 $-\log C_3(\hat{\kappa}) \approx \hat{\kappa} - \log\hat{\kappa} + \text{const}$。

可以看到，**精确 NLL 中包含两股相反的力量来自动学习 $\hat{\kappa}$**：

1. **$\hat{\kappa}\,e_{\cos}$**：当预测方向误差 $e_{\cos}$ 较大时，为了不让损失爆炸，梯度会压低 $\hat{\kappa}$（表示“我不确定”）；当误差很小时，可以允许 $\hat{\kappa}$ 升高。
    
2. **$\log \hat{\kappa}$ 项（来自归一化常数）**：阻止 $\hat{\kappa}$ 无限制趋近于 $0$（否则损失会退化为 trivial 解 $\hat{\kappa}=0$，网络摆烂不学方向）。

```python
cos_sim = torch.sum(pred_axis * y_gt, dim=1).clamp(-0.99995, 0.99995)
cos_err = 1.0 - cos_sim
geo_rad = torch.acos(cos_sim)

kappa_c = torch.clamp(kappa, min=1.0, max=25.0)
vmf_per = kappa_c * cos_err - 0.18 * torch.log(kappa_c)
```

## 优化

在多帧或多视角融合时，理论上高 $\kappa$ 的观测具有更高的方向权重；如果后续在端侧或后处理中需要做时序平滑，也可以利用不确定度信息做加权。



