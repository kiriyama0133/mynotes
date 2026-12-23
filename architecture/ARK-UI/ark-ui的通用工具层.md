---
date: 2026-12-23
tags:
  - arkui
  - ark-ui
  - components
  - architecture
  - vue
  - react
---
ark-ui的通用工具层很重要，前面学习的popover、numberInput等组件，表面是不同的ui组件，但是实际上都是用着相同的基础设施。

比如：

- `createContext`：封装 Vue 的 `provide / inject`，实现组件间通信。
    
- `mergeProps`：合并 Zag API、Ark 组件和用户传入的属性。
    
- `useForwardExpose`：处理组件实例和 DOM 元素的暴露。
    
- `useEnvironmentContext`：获取 DOM 环境信息。
    
- `useId`：生成组件需要的稳定 ID。
    
- `useRenderStrategy`：统一处理延迟挂载和退出卸载策略。

我们学习这一层时，不应该只记住每个函数的用法，而要回答一个更重要的问题：ark为啥要自己去封装这些工具？分别解决了vue原生能力力的什么问题？

Ark 的架构可以分成四层：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798025672470-glcgs1xj.webp)

Ark 官方的 [Custom Machines 指南](https://ark-ui.com/docs/guides/custom-machine?utm_source=chatgpt.com) 很值得读：它展示了如何不依赖 Ark 已有组件，直接使用 `createContext`、`mergeProps` 和 `ark` Factory，把自己的 Zag Machine 包装成 Ark 风格的 Vue 组件。

这说明通用工具层并不是某个组件的辅助代码，而是 Ark 组件体系的基础设施。`create-context.ts` 我们之前实现过，就不在阐述，这个解决了父子组件共享api的问题。

merge-props.ts可以解决多个来源的DOM属性如何安全合并的问题；`use-forward-expose.ts` 可以将内部DOM暴露给外部；`use-id.ts`、环境相关工具、`use-render-strategy.ts`

### createContext：

```ts
export const [PopoverProvider, usePopoverContext] =
  createContext<UsePopoverContext>('PopoverContext')
```

将 Vue 的 `provide` 和 `inject` 封装成一组有类型约束的函数。实现：

```ts
import { inject, provide, type InjectionKey } from 'vue'

interface PopoverContext {
  open: boolean
  setOpen: (value: boolean) => void
}

const PopoverContextKey: InjectionKey<PopoverContext> =
  Symbol('PopoverContext')

export function providePopoverContext(value: PopoverContext) {
  provide(PopoverContextKey, value)
}

export function usePopoverContext() {
  const context = inject(PopoverContextKey)

  if (!context) {
    throw new Error('PopoverContext is missing')
  }

  return context
}
```

这样组件自己不需要去维护provider inject consumer 类型还有context缺失的错误了。

### **mergeProps**

这是第二个最重要的工具，假设popover trigger同时有三种属性来源：

```ts
const machineProps = popover.getTriggerProps()

const arkProps = {
  class: 'trigger',
}

const userProps = {
  class: 'my-button',
  onClick: () => console.log('clicked'),
}
```

如果直接这样写：

```ts
const props = {
  ...machineProps,
  ...arkProps,
  ...userProps,
}
```

会出现一个问题：后面的属性可能覆盖前面的属性，例如，Machine 原本的 `onClick` 负责打开 Popover，而用户又传入了自己的 `onClick`，普通对象展开后，Machine 的事件处理函数可能就丢失了。

因此 Ark 提供 `mergeProps`：

```ts
const props = mergeProps(
  machineProps,
  arkProps,
  userProps,
)
```

它会按照自身规则合并属性，尤其关注：

- `class`：合并样式类。
- `style`：合并内联样式。
- 事件处理函数：避免用户事件覆盖组件行为。
- 其他普通属性：按照合并规则处理。

这也是官方 Custom Machines 示例中特别强调的地方：每个 Part 使用 `mergeProps` 将 Machine 属性和用户属性组合起来，而不是简单覆盖。

### **useForwardExpose**

为什么需要暴露内部的DOM呢，考虑一个vue组件：

```vue
<Popover.Anchor>
  <input />
</Popover.Anchor>
```

外部用户可能会这样使用：

```vue
<script setup lang="ts">
import { ref } from 'vue'

const anchorRef = ref()
</script>

<template>
  <Popover.Anchor ref="anchorRef">
    <input />
  </Popover.Anchor>
</template>
```

问题是：`Popover.Anchor` 是一个 Vue 组件，而不是原生 DOM，外部拿到的 `ref` 默认可能指向组件实例，而不是用户真正需要的 HTML 元素，这时就涉及 `useForwardExpose()`。

它的目标是处理组件内部暴露对象的转发，让外部能够正确访问组件所对应的 DOM 元素或实例接口，Ark 官方也专门有一篇 [Refs 文档](https://ark-ui.com/docs/guides/ref?utm_source=chatgpt.com)，介绍不同框架如何访问底层 HTML 元素。

这里暂时不要把 `useForwardExpose` 等同于简单的 `ref` 转发。具体怎么实现，要看它内部如何处理 `expose`、`$el` 和 Factory 的引用。

### **useRenderStrategy**

刚刚在 Popover Root 中看到了：

```ts
const presence = usePresence(
  computed(() => ({
    present: popover.value.open,
    lazyMount: props.lazyMount,
    unmountOnExit: props.unmountOnExit,
  })),
  emits,
)
```

以及：

```ts
RenderStrategyPropsProvider(
  computed(() => ({
    lazyMount: props.lazyMount,
    unmountOnExit: props.unmountOnExit,
  })),
)
```

这涉及两个不同的职责：

|工具|负责什么|
|---|---|
|`usePresence`|根据显示状态管理存在状态和退出过程|
|`useRenderStrategy`|提供或使用统一的挂载策略配置|
例如：

```vue
<Popover.Root
  :lazy-mount="true"
  :unmount-on-exit="true"
>
  ...
</Popover.Root>
```

这两个属性影响组件何时创建 DOM，以及关闭后是否保留 DOM。

### **Environment 和 ID 工具**

popover需要知道DOM所属的是什么环境，当前的document，当前的window，DOM根节点，portal应该使用哪个根节点，之前的代码里有：

```ts
const env = useEnvironmentContext(DEFAULT_ENVIRONMENT)
```

随后：

```ts
getRootNode: env?.value.getRootNode
```

这说明 Machine 并不是直接假定所有组件都运行在同一个全局 document 中，这对于 iframe、Portal、测试环境等场景很有价值。Popover 的多个 Part 需要互相关联，例如：

```html
<button aria-controls="popover-content-id">

<div id="popover-content-id">
```

ID 工具负责生成和管理这些关联标识，保证组件内部的 ARIA 关系能够正确建立。


