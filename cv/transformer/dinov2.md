---
date: 2026-12-10
tags:
  - cv
  - transformer
  - dinov2
---
dinov2是一个非常值得深入学习的模型，如果我们要理解现代视觉基础的模型的工作方式，他就是一个很好的切入点。

想要系统学习dinov2的话，我们需要沿着这个路线去学习：

**自监督学习原理 → ViT 架构 → DINOv2 训练机制 → 特征提取 → 下游任务迁移 → 检测模型改造。**

Dinov2本质上是一个基于vit的视觉特征提取模型，和Yolo这类的目标检测模型有个很重要的区别是yolo是预测目标类别、位置和置信度，dinov2是输入图像来提取具有丰富语义的视觉特征的。

它是一个学会了观察图像的视觉编码器。他会把一张图像转换为一系列的特征向量：

```
Image
  |
  v
DINOv2 Backbone
  |
  v
Visual Features
  |
  +-- 全局图像特征
  |
  +-- 局部 Patch 特征
```

这些特征可以交给不同的下游任务使用，例如图像分类、语义分割、深度估计、图像检索、目标检测、特征匹配等任务，所以dinov2会经常作为基础模型来使用。

这里不谈论其他内容，主要探讨为什么dinov2的表征能力很强，这里有好几个知识点，一个是自监督学习，这是dinov2的学习第一步，传统的监督学习需要大量的人工标注数据：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796903190629-klgpy3p2.webp)


```
image_001.jpg
    car: [100, 120, 300, 400]
    person: [400, 100, 500, 350]
```

但是dinov2的预训练不依赖人工类别标签和框标注，而是使用了自监督学习，让模型从图像本身学习有用的特征，**让模型通过观察同一张图像的不同视图，学习稳定且具有语义意义的特征表示。**

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796903241705-4bxuties.webp)

同一张图片在经过了不同的数据增强比如说随机裁切、颜色变化、尺度变化、模糊等操作。虽然图像像素发生了变化，但是其中的语义信息依然是存在的，模型需要学习这种语义上的一致性。


第二是自蒸馏机制，是dinov2的核心机制之一，使用的是Teacher-Student 架构：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796903316410-6shjmwxv.webp)

学生网络正常参与反向传播，通过梯度下降来更新参数，教师网络通过学生的参数的指数移动平
均更新也就是EMA：

$$
 \theta_t^{teacher} = \lambda\theta_{t-1}^{teacher} + (1-\lambda)\theta_t^{student} 
$$

theta是模型参数，lambda是ema动量系数，teacher是相对平滑跟随student，这种机制能够帮助模型学习稳定的视觉表征。并且呢，dinov2不仅仅使用了dino自蒸馏，还引入了ibot思想，核心是掩码图像建模：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796903457490-072ab48n.webp)

把一张图像划分为了多个patch，部分patch遮挡，模型通过上下文学习这些patch的特征表示，dinov2的ibot训练目标不是简单还原rgb像素，而是进行特征层面的预测，包括了：

dino self-distillation 学习全局语义表征；ibot 学习局部Patch表征；koleo regularization 改善特征空间的分布；

dinov2使用的是vit网络，可以直接通过特征嵌入来学习，假设输入图像尺寸：

$$
224\times224\times3 
$$
DINOv2 的 Patch Size 是：
$$
 14\times14 
$$

因此：

$$
 \frac{224}{14}\times\frac{224}{14} =16\times16=256 
$$

也就是说，原始图像被划分为 256 个 Patch。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796903610001-m27oa1bh.webp)

每个Patch映射成一个向量：
$$
 X\in\mathbb{R}^{256\times D} 

$$
D是embedding dimension，dinov2还会加入一个cls token：

$$
 X'=[x_{cls},x_1,x_2,\ldots,x_{256}] 
$$

之后送入transformer encoder：
$$
 Z=Transformer(X') 
$$
最终会得到cls token偏向全局图像表征、patch tokens对应图像各个局部区域的特征，这也是 DINOv2 能够用于分类、分割、特征匹配等任务的重要原因。

官方提供了以下模型：

|模型|参数量|特征维度|
|---|---|---|
|ViT-S/14|21M|384|
|ViT-B/14|86M|768|
|ViT-L/14|300M|1024|
|ViT-g/14|1.1B|1536|

还有对应的 Register 版本，最均衡的版本是VIT-B/14，它在模型规模和特征能力之间比较均衡。





