---
date: 2026-12-28
tags:
  - components
  - vue
---
之前的笔记写的很烂，所以我这里准备从源头和实现上来解释keepalive组件。希望这篇笔记能够让我们更深地理解这个组件的实现。

`KeepAlive` 是 Vue 内置组件中非常有代表性的一个，表面是一个组件缓存工具，但是实际上背后涉及了组件的生命周期、VNode、组件的实例管理、渲染器、缓存策略和内存管理。

因此不要仅仅停留在如何使用`<KeepAlive>`”，而是把它当成一个源码阅读案例：先理解它为什么存在，再研究 Vue 如何实现，最后看 Nuxt 等框架如何把它整合进路由和页面管理。

跳过赘述，我们都知道它解决的是**组件暂时离开当前渲染位置时，保留它的组件实例；再次进入时，复用之前的实例，而不是重新创建。**

这里有个重要的设计区别：**缓存的不是 HTML 字符串，也不只是 DOM 节点，而是组件实例及其关联的渲染状态。**

## 核心设计哲学

有一个很重要的思想，组件的生命周期不应该完全等同于它是否会出现在DOM，普通组件的生命周期是比较直观的：

```
创建组件
   ↓
挂载到 DOM
   ↓
从 DOM 移除
   ↓
卸载组件
```

但是 KeepAlive 引入了第三种状态，`deactivated`，之前我们写过vue的核心实现，那么都知道这几个生命周期：

- `mounted`：组件首次挂载。
    
- `activated`：组件首次挂载，以及从缓存中重新激活。
    
- `deactivated`：组件被移入缓存，以及最终卸载时。
    
- `unmounted`：组件真正销毁时。


因此，keepalive可以让组件爱你暂时离开活动的渲染树，但是任然保留实例。Vue 官方文档也明确区分了 `activated` / `deactivated` 与 `mounted` / `unmounted`。

但是为什么不去使用display:none？如果只是：

```css
.component {
  display: none;
}
```

那么组件仍然处于原来的组件树和 DOM 结构中，它没有真正经历 Vue 渲染器所管理的组件停用过程。

它可能仍然会去参与响应式更新、生命周期不会发生变化、仍然会占据原来的组件树位置、无法自然与组件缓存淘汰机制结合。

但是但是！KeepAlive 要解决的不是简单的视觉隐藏，而是**组件实例在渲染树中的状态管理**。

我们可以接近原码来看看，vue3的原码定位于：

https://github.com/vuejs/core/blob/main/packages/runtime-core/src/components/KeepAlive.ts?utm_source=chatgpt.com

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798449922955-rpk8gk9l.webp)

缓存的是VNode，就能保留它与组件实例之间的关联，以及渲染器后续恢复所需要的信息。还需要有 **storageContainer**


```ts
const {
  renderer: {
	p: patch,
	m: move,
	um: _unmount,
	o: { createElement },
  },
} = sharedContext
const storageContainer = createElement('div')
```

这是一个用于临时存放停用组件的容器，当组件从活动状态切换到停用状态时，Vue 不会直接销毁它，而是通过渲染器的 `move()` 将它移动到这个容器。

简化来看：

```ts
sharedContext.deactivate = (vnode) => {
  move(
    vnode,
    storageContainer,
    null,
    MoveType.LEAVE,
    parentSuspense
  )
}
```

重新激活时：

```ts
sharedContext.activate = (
  vnode,
  container,
  anchor
) => {
  move(
    vnode,
    container,
    anchor,
    MoveType.ENTER,
    parentSuspense
  )
}
```
`move()` 很重要，不是重新创建组件，也不是重新执行一次完整的挂载流程，而是移动已经存在的渲染节点。

这就解释了为什么组件实例ref、响应式状态能够得到保留，并且这里强调一下，这个容器是渲染器创建的内部存储容器，并不是把组件简单地设置为 `display: none`。

源码中有两个特殊标记：

```ts
ShapeFlags.COMPONENT_SHOULD_KEEP_ALIVE
ShapeFlags.COMPONENT_KEPT_ALIVE
```

它们的作用可以这样理解：

|标记|含义|
|---|---|
|`COMPONENT_SHOULD_KEEP_ALIVE`|这个组件应该进入 KeepAlive 的停用流程，而不是普通卸载|
|`COMPONENT_KEPT_ALIVE`|这个组件已经存在于缓存中，应该恢复实例，而不是重新挂载|
这涉及到了两个过程，一个组件被标记为应该进入keepalive缓存机制；一个组件已经存在于缓存里了，下一次渲染的时候应该直接复用它，而不是重新创建，它们不是同一个状态。

我自己也写过一个move的实现：

```ts
const move = (
  vnode: VNode,
  container: Container,
  anchor: Node | null
) => {
  if (
    vnode.shapeFlag & ShapeFlags.COMPONENT &&
    vnode.component?.subTree
  ) {
    move(vnode.component.subTree, container, anchor);
    return;
  }

  if (vnode.type === Fragment) {
    // 移动 Fragment 对应的节点
    // ...
    return;
  }

  if (vnode.el) {
    hostInsert(vnode.el, container, anchor);
  }
};
```
这个就已经和keepalive的设计有了联系了，move可以遇到组件的时候递归移动它的subTree，遇到遇到 Fragment 时，移动整个 Fragment 对应的节点范围，遇到普通节点时，移动对应的 DOM 节点。

而 KeepAlive 恰好需要这样的能力。但是刚才那个代码里还没有实现keepalive需要的组件激活、停用和缓存管理。

下面我需要涉及几个更加深入的设计问题：

**Renderer 和 Component 的职责边界。**
为什么 KeepAlive 是一个组件，却需要访问 Renderer 的 `move`、`patch`、`unmount` 等内部能力？
**VNode 和 ComponentInstance 的关系。**
为什么缓存 Map 保存的是 VNode，而不是直接保存 DOM 节点或者 ComponentInstance？
**组件生命周期和渲染生命周期的区别。**
为什么组件被 KeepAlive 停用时，不能直接执行 `unmountComponent()`？这又意味着我们需要怎样扩展生命周期系统？
**Renderer 的宿主抽象。**
为什么 KeepAlive 不应该直接使用 `document.createElement()` 和 `appendChild()`，而应该通过 Renderer 提供的宿主操作完成节点移动？

我会结合我自己的mini-vue项目和vue3的源码一起来讲。

来吧，首先是第一个问题，我们知道：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798451283242-44gmgo0s.webp)

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798451291786-6d4oee5d.webp)

`runtime-core/index.ts` 中的 Renderer 会使用这些操作，决定什么时候创建、插入、移动、删除节点。

两个 VNode 的 `type` 不同。

于是 `patch` 会执行：

```ts
unmount(oldVNode)
n1 = null
```

然后继续挂载新组件：

```ts
processComponent(null, newVNode, container, anchor)
```

这就是普通组件切换时，旧组件被卸载、新组件被挂载的过程。

**KeepAlive 要解决的恰恰就是这里的问题。** `unmountComponent`不仅可以删除DOM，还会执行：

```ts
// 简化表达
const unmountComponent = (instance) => {
  // beforeUnmount
  invokeHooks(instance.bum)

  instance.isUnmounted = true

  // 停止响应式副作用
  instance.effect.stop()

  // 卸载组件对应的子树
  unmount(instance.subTree)

  // unmounted
  invokeHooks(instance.um)
}
```

注意这里有一个非常重要的操作：

```ts
instance.effect.stop()
```

假设 ComponentA 内部有：

```ts
const count = ref(0)

watch(count, () => {
  console.log('count changed')
})
```

当组件真正卸载时，组件关联的响应式副作用会被清理，而 KeepAlive 想要的不是这个结果。

它要的是ComponentA暂时不显示、DOM节点被移动到缓存容器的同时，组件实例还能保留下来响应式状态也可以保留下来，以至于切换的时候可以直接恢复。

因此，KeepAlive 不能简单地调用普通 `unmountComponent`！！这就是为什么keepalive要介入patch和unmount，普通的组件切换和keepalive的组件切换是不同的，它根本就不会执行真正的unmount，而是deactivate。

因此他要让Renderer知道哪些组件应该被缓存，哪些应该进入停用阶段，而不是卸载。哪些已经存在缓存里，可以直接激活；哪些组件被淘汰的时候必须真正卸载。

vue的源码不是让renderer自己去猜测组件是否应该缓存，使用的是一种协作机制：

- `KeepAlive` 组件负责管理缓存策略：哪些组件要缓存、缓存在哪里、什么时候淘汰。
- `Renderer` 负责执行底层操作：遇到需要缓存的组件时停用它，遇到缓存命中的组件时重新激活它。

先看 Vue 3 的 `KeepAlive.ts`。

它在 `setup()` 中创建了缓存结构：

```ts
const cache = new Map()
const keys = new Set()
let current = null
```
- `cache`：保存缓存的 VNode，里面有组件实例引用。
- `keys`：记录缓存访问顺序，用于实现 LRU 淘汰。
- `current`：记录当前正在显示的 VNode。

然后在 KeepAlive 自己的 render 函数中，Vue 会根据当前组件是否符合缓存条件，给 VNode 设置标记。

**当前组件符合缓存条件**

```ts
vnode.shapeFlag |= ShapeFlags.COMPONENT_SHOULD_KEEP_ALIVE
```

它相当于告诉 Renderer：

> 这个组件以后如果走到卸载流程，不要直接销毁它，而应该尝试停用并缓存。

注意，此时还不代表组件已经缓存成功，只是告诉 Renderer 应该采用 KeepAlive 的特殊处理方式。

**情况二：缓存中已经存在这个组件**

```ts
const cachedVNode = cache.get(key)

if (cachedVNode) {
  vnode.el = cachedVNode.el
  vnode.component = cachedVNode.component

  vnode.shapeFlag |= ShapeFlags.COMPONENT_KEPT_ALIVE
}
```

它把缓存 VNode 中的：`el`：对应的宿主节点、`component`：对应的组件实例，复制到当前的新 VNode 上。

然后打上：

```ts
COMPONENT_KEPT_ALIVE
```
意思是：

> 这个组件不是一个需要重新 mount 的新组件，它已经存在于缓存中，应该重新激活。

最后，符合缓存条件的 VNode 还会设置 `COMPONENT_SHOULD_KEEP_ALIVE`。

来源：[Vue 3 KeepAlive.ts](https://github.com/vuejs/core/blob/main/packages/runtime-core/src/components/KeepAlive.ts?utm_source=chatgpt.com)。

**Renderer 如何拿到 KeepAlive 的能力？**

Vue 并没有让 Renderer 直接 import `KeepAlive`，而是通过组件实例的 `ctx` 传递内部接口。

在 KeepAlive 的类型定义中，有这样一个上下文：

```ts
interface KeepAliveContext {
  renderer: RendererInternals

  activate: (
    vnode,
    container,
    anchor,
    namespace,
    optimized
  ) => void

  deactivate: (vnode) => void
}
```

也就是说，KeepAlive 实例的上下文里会有：

- `renderer`：Renderer 暴露出来的底层操作。
- `activate`：KeepAlive 自己实现的激活逻辑。
- `deactivate`：KeepAlive 自己实现的停用逻辑

Renderer 在创建 KeepAlive 组件实例时，会识别它的特殊标记 `__isKeepAlive`，并把内部操作接口注入：

```ts
instance.ctx.renderer = internals
```

这里的 `internals` 包含 Renderer 的核心能力，例如 `patch`、`move`、`unmount` 等。这个其实就是依赖注入的一种实现，**通过依赖注入，把底层 Renderer 的能力交给 KeepAlive，让 KeepAlive 不需要直接依赖具体的 DOM 实现。**

Vue 这里使用的是一种基于对象上下文的依赖注入，而不是我们平时使用的 `provide / inject` API。

KeepAlive 在自己的 `setup()` 中，就可以拿到这些能力：

```ts
const {
  renderer: {
    p: patch,
    m: move,
    um: unmount,
    o: {
      createElement
    }
  }
} = instance.ctx
```
注意 Vue 源码中这些缩写的含义：

|属性|对应能力|
|---|---|
|`p`|patch|
|`m`|move|
|`um`|unmount|
|`o`|host 操作集合|

这样 KeepAlive 就获得了操作 VNode 和宿主节点的能力。实际上，Vue 的设计不只是 Renderer 把能力交给 KeepAlive。

KeepAlive 也会把自己的能力暴露给 Renderer。

例如，KeepAlive 内部会定义：

```ts
sharedContext.activate = (vnode, container, anchor) => {
  // 将缓存组件移动回来
  move(vnode, container, anchor)

  // 必要时更新组件
  patch(...)
}

sharedContext.deactivate = (vnode) => {
  // 将组件移动到缓存容器
  move(vnode, storageContainer, null)
}
```

于是形成了这样的关系：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798453588660-1xtby18h.webp)

例如 Renderer 卸载组件时，会判断：
```ts
if (shapeFlag & ShapeFlags.COMPONENT_SHOULD_KEEP_ALIVE) {
  parentComponent.ctx.deactivate(vnode)
  return
}

unmountComponent(instance)
```

而在处理一个已经命中缓存的组件时，则会调用：

```ts
if (n2.shapeFlag & ShapeFlags.COMPONENT_KEPT_ALIVE) {
  parentComponent.ctx.activate(n2, container, anchor)
  return
}
```

这就解释了一个有意思的设计，Renderer 不需要知道 KeepAlive 的缓存 Map 是怎么实现的；KeepAlive 不需要知道 Renderer 内部完整的渲染流程；双方只需要约定好需要交换的能力和调用时机。

再看第二个问题：为什么缓存 Map 保存的是 VNode，而不是直接保存 DOM 节点或者 ComponentInstance？

vue选择了缓存VNode：

```ts
const cache: Map<CacheKey, VNode> = new Map()
```
而不是：

```ts
const cache: Map<CacheKey, HTMLElement> = new Map()
```

或者：

```ts
const cache: Map<CacheKey, ComponentInstance> = new Map()
```

原因在于：**VNode 恰好是连接 ComponentInstance 和真实 DOM 的中间层。**

**不直接缓存 ComponentInstance** 的话，ComponentInstance 确实保存了 KeepAlive 想要保留的大部分东西：

```ts
interface ComponentInstance {
  vnode: VNode
  type: Component
  props: Data
  setupState: Data
  effect: ReactiveEffect
  subTree: VNode
  update: SchedulerJob
}
```

如果只从保留组件状态的角度看，缓存 ComponentInstance 似乎已经足够了。

但关键问题是Renderer要操作VNode啊，而不是组件实例，比如 Renderer 在卸载阶段接收到的是：

```ts
unmount(vnode)
```

而不是：

```ts
unmountComponent(instance)
```

Renderer 需要从 VNode 获取很多信息：

它需要type来判断节点的类型；用key判断节点身份；flag来判断节点属于什么类型；el获取对应宿主节点；anchor来获取范围节点边界；component获取组件实例。

这些信息共同决定 Renderer 应该如何处理节点，如果缓存的是 ComponentInstance，那么激活时就必须重新构造一个合适的 VNode：

```ts
const vnode = createVNode(
  instance.type,
  instance.vnode.props,
  instance.vnode.children
)

vnode.component = instance
```

这看似可行，但实际上你还需要正确处理一堆数据，从新旧VNode身份关系再到children和slots再到一堆el、anchor等宿主节点引用，因此需要重新构造一份Renderer本来就需要的对象，既然 ComponentInstance 已经挂在 VNode 上，为什么不直接缓存 VNode？

所以 Vue 的缓存关系实际上是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798454662866-th5dyzrm.webp)


源码里有个细节，缓存了之后还要更新VNode，Vue 的 KeepAlive 源码中有类似这样的逻辑：

```ts
const cachedVNode = cache.get(key)

if (cachedVNode) {
  // 复用之前的组件实例
  vnode.el = cachedVNode.el
  vnode.component = cachedVNode.component

  // 标记为已经缓存
  vnode.shapeFlag |= ShapeFlags.COMPONENT_KEPT_ALIVE
}

// 保存当前 VNode
cache.set(key, vnode)
```

这里非常值得注意：

**Vue 并不是每次都直接拿缓存中的旧 VNode 作为当前渲染结果，而是将缓存 VNode 中的重要引用转移到当前 VNode。**

因为每次父组件重新渲染，都会产生新的 VNode。例如：

```ts
// 第一次渲染
const vnodeA1 = createVNode(ComponentA, { title: 'A' })

// 切换出去，再切回来
const vnodeA2 = createVNode(ComponentA, { title: 'A' })
```

它们是两个不同的 VNode 对象：

```ts
vnodeA1 !== vnodeA2
```

但是它们应该对应同一个被缓存的组件实例：

```ts
vnodeA1.component === vnodeA2.component
```

因此，Vue 需要把旧 VNode 中的 `el` 和 `component` 等引用复用到新 VNode 上，再让 Renderer 执行激活流程。

这也是为什么缓存 VNode，而不是简单缓存一个 DOM 或 ComponentInstance。

然后是组件生命周期和渲染生命周期的区别。

keepalive最特殊的地方就是可以改变组件的渲染状态但不一定改变组件的存活状态。组件的生命周期用于描述组件实例从创建再到销毁的过程，渲染生命周期描述VNode被创建、挂载和更新、移动、卸载的过程，关注的是不同对象。

**Vue 为什么专门设计 activated / deactivated**的原因就是为了引入KeepAlive，实现一种普通组件的生命周期无法表达的状态：实例存活但不处于活动渲染状态。

## 扩展

Vue Router这个vue生态里使用的最广的路由组件里，使用了KeepAlive来支持路由页面支持缓存，Vue Router 4 可以和 KeepAlive 配合使用。

例如：

```vue
<RouterView v-slot="{ Component }">
  <KeepAlive>
    <component :is="Component" />
  </KeepAlive>
</RouterView>
```

这里有一个值得注意的设计：

`RouterView` 负责提供当前匹配的路由组件，`KeepAlive` 负责缓存这些组件实例。

两者职责分离，RouterView决定当前渲染哪个页面；keepavlie决定页面实例是否保留；renderer来负责实际的 VNode patch、move 和 unmount。这样路由系统就不需要自己管理组件实例、DOM节点和响应式effect。

Nuxt同理，他把KeepAlive给集成到了NuxtPage里，这个封装更有意思，因为它在 Vue Router 之上又抽象了一层页面系统。

Nuxt 提供了 `<NuxtPage>`，它本质上是对 `RouterView` 的进一步封装，同时处理页面状态、过渡动画和异步页面渲染等问题。

Nuxt 的页面渲染结构可以简化理解为：

```vue
<RouterView v-slot="{ Component }">
  <Transition>
    <KeepAlive>
      <Suspense>
        <component :is="Component" />
      </Suspense>
    </KeepAlive>
  </Transition>
</RouterView>
```

实际是否启用 Transition 和 KeepAlive，取决于配置。

https://fossies.org/linux/www/nuxt-4.6.2.tar.gz/nuxt-4.6.2/docs/4.api/1.components/2.nuxt-page.md?utm_source=chatgpt.com

Nuxt 允许你通过几种方式启用缓存。

**方式一：在 NuxtPage 上启用**

```vue
<template>
  <NuxtPage keepalive />
</template>
```

**方式二：针对单个页面配置**

```vue
<script setup lang="ts">
definePageMeta({
  keepalive: true
})
</script>
```

**方式三：传递 KeepAlive 的配置**

```vue
<NuxtPage
  :keepalive="{
    include: ['UserPage', 'ProductPage'],
    max: 10
  }"
/>
```

这些配置最终会传递给 Vue 原生的 KeepAlive。Nuxt 文档也明确说明，`keepalive` 可以是布尔值，也可以是 KeepAlive 的属性配置对象。

 **Nuxt 有没有对 KeepAlive 做扩展？**

有，但这里区分：**Nuxt 扩展的是页面缓存的管理策略，而不是重新实现底层 Renderer 缓存机制。**

看 Nuxt 的 `NuxtPage` 源码：

[NuxtPage 源码（page.ts）](https://github.com/nuxt/nuxt/blob/main/packages/nuxt/src/pages/runtime/page.ts?utm_source=chatgpt.com)

其中有一个值得关注的逻辑：

```ts
if (routeProps.route.meta.keepalive && componentName) {
  keepAliveInclude.add(componentName)
}
```

Nuxt 会根据路由页面的 `keepalive` 元数据，收集需要缓存的组件名称，它还会维护一个 `keepAliveInclude` 集合，在页面切换时合并缓存配置，避免某些页面切换到未启用缓存的页面后，原有缓存策略被意外覆盖。

这意味着 Nuxt 做了额外的事情：

- 将页面路由元数据转换成 KeepAlive 的缓存配置。
- 管理页面级别的缓存范围。
- 将页面缓存策略与 Nuxt 的路由系统结合。
- 将配置交给 Vue 原生 KeepAlive 执行。

后续我在学习Vue-Router相关代码的时候，也顺带学习一下其他的Vue核心能力、

