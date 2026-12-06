---
date: 2026-12-07
tags:
  - architecture
  - playcanvas
  - oop
  - genocs
---
今天不聊被聊烂了的OOP，组合与继承，而是来讲一下一种在现代游戏引擎里非常流行的软件架构模式ECS，PlayCanvas就是ECS架构的典型代表。

ECS的核心哲学是组合优于继承，我们可以拿它和传统的面向对象编程OOP做个对比并记忆它的核心部分哲学。

在一个场景里，里面有玩家和NPC，如果要我们去实现这个场景的话，开发者会如何做。传统OOP中，我们会创建一个基类Character，然后玩家Player继承Character，Enemy也继承Character。但是如果有一天需要一个能移动，能开火，但是不会受伤的隐形摄像头，继承树就会变得及其复杂且恶心。

这个时候ECS会把移动、开火、生命值拆分为独立组件，我们需要什么物体，只需要像搭积木一样，把模块拼接上去就行了。PlayCanvas中概念就很清晰，Entity实体仅仅是一个拥有唯一ID的容器，本身没有行为和数据，唯一作用就是挂载组件。

PlayCanvas对应pc.Entity，我们在代码里写的`<Entity>` 标签。

C是Component，Component指的是组件，是纯数据，只负责记录状态，不负责执行逻辑，我们给Entity赋予各种能力和属性的时候。一个Entity可以挂载任意数量的组件。在PC里，对应着`Render`（渲染网格）、`Collision`（碰撞体）、`Rigidbody`（刚体）、`Camera`（相机）等。

S指的是System，是纯逻辑的的，负责处理数据的引擎底层代码，它会遍历场景中所有拥有特定组件组合的Entity，并对它们进行操作比如说渲染系统会找出所有挂了Render组件的Entity，把他们画在屏幕上，物理系统会找出所有挂了Rigidbody的Entity，计算重力。

当我们写下一行代码，比如说渲染一个特定材质并携带阴影的box entity：

```tsx
<Entity name="box" position={[0, 0.5, 0]} rotation={[0, 45, 0]}>
    <Render type="box" material={material} castShadows receiveShadows/>
</Entity>
```

ECS的视角下，Entity创建了一个叫做box的容器节点，并赋予了它position和rotaion，在PlayCanvas中，Transform位置信息是Entity自带的，但是在纯ECS中，这也是一个Transform组件。

我们在里面挂载了Render组件，这个组件附带了type="box"，material和阴影配置这些数据。

System每帧回去扫描，发现这个Entity身上有Render1组件，把这个紫色的盒子画到屏幕上；阴影系统发现Render组件里写明了`castShadows = true`，就会把它加入阴影贴图的渲染队列；物理系统发现了这个Entity没有挂`Collision` 和 `Rigidbody`，所以当其他物体掉下来时，会直接穿过这个盒子。

由于ECS这种不用写复杂继承树，随意拼装的自由度；所有Entity的同一组件，往往被连续存储在紧凑数组里，系统遍历的时候cpu缓存命中极高，性能极高；负责物理的不用官缓存，负责渲染的不用管网络，比如你想把 WebGL 换成 WebGPU，只需要重写 Render System，Entity 和 Component 完全不用动；这些原因，所以ECS会被PlayCanvas这些引擎所采纳。

