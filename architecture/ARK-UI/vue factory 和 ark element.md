---
date: 2026-12-23
tags:
  - arkui
  - ark-ui
  - components
  - architecture
  - vue
---
**Vue Factory 和** `ark` **element 是 Ark UI 将底层行为转换成 Vue 组件的关键桥梁**。上一篇讲到了Machine把管理组件的状态和行为例如Dialog是否打开、NumberInput是否可以递增都包装进了machine里。connect把Machine 的状态和行为转换成一组 DOM props，例如 `getRootProps()`、`getInputProps()`。

那么vue Factory就可以把普通 HTML 元素包装成支持 Ark 特性的 Vue 组件。ark element可以使用Factory 创建出来的元素，例如 `ark.div`、`ark.button`。

普通的vue模板的SFC组件里：

```vue
<template>
  <div class="number-input">
    <slot />
  </div>
</template>
```

这里的 `div` 就是一个原生 HTML 元素。

而 Ark UI 中：

```vue
<script setup lang="ts">
import { ark } from '@ark-ui/vue/factory'
</script>

<template>
  <ark.div class="number-input">
    <slot />
  </ark.div>
</template>
```

里的 `ark.div` **不是原生** `div`**，而是 Ark Factory 动态创建出来的 Vue 组件**，它的目标是：保留 HTML 元素本身的能力，同时额外提供 Ark 的组件组合能力。

如：

```vue
<ark.button
  type="button"
  class="increment"
  :disabled="false"
>
  +
</ark.button>
```

它最终仍然会渲染成 HTML 的 `button`，但 Factory 可以在渲染过程中处理额外的逻辑，比如将组件接收到的属性给传递给真实的DOM，合并多个来源的class、style和事件处理函数；配合asChild，允许使用调用者提供的子元素来代替默认元素，配合vue的组件渲染机制来处理元素和插槽。

请看官方文档Ark Factory 与 Composition。
https://ark-ui.com/docs/guides/composition

In Ark UI, the `asChild` prop lets you integrate custom components, ensuring consistent styling and behavior while promoting flexibility and reusability. All Ark components that render a DOM element accept the `asChild` prop.
在 Ark UI 中， `asChild` 属性允许你集成自定义组件，从而确保一致的样式与行为，同时提升灵活性和可复用性。所有渲染 DOM 元素的 Ark 组件都接受 `asChild` 属性。

这里有一个示例，使用 `asChild` 在 `Popover` 中集成自定义的 `Button` 组件：

```vue
<script setup lang="ts">
import { Popover } from '@ark-ui/vue/popover'
</script>

<template>
  <Popover.Root>
    <Popover.Trigger asChild>
      <button>Open Popover</button>
    </Popover.Trigger>
    <Popover.Positioner>
      <Popover.Content>Content</Popover.Content>
    </Popover.Positioner>
  </Popover.Root>
</template>
```

在此示例中， `asChild` 属性允许将 `Button` 用作 `Popover` 的触发器，并从 Popover.Trigger 继承其行为。Popover不是一个单独的vue组件，而是ark ui 向外暴露的一个组件命名空间。

### Popover

`import { Popover } from '@ark-ui/vue/popover'`导入的是一个对象，这个对象上挂载了多个 Vue 子组件，所以才能这样使用：

```vue
<Popover.Root>
<Popover.Trigger>
<Popover.Positioner>
<Popover.Content>
```

它们分别对应不同的 Vue 组件，而不是一个组件内部的普通属性。popover没有实现自己的状态机，而是使用zag提供的popover模块。

Popover是一个由多个vue子组件组合而成的浮层交互组件，可以通过Zag Machine管理交互状态，通过Context共享状态，并通过connect为各个子组件提供DOM属性和事件，最后通过ark factory渲染真实的DOM。

Ark 的 Popover 不只是一个简单的显示/隐藏容器，它还负责焦点管理、浮层定位、关闭行为、无障碍语义和组件挂载生命周期。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798017507331-3f551ukp.webp)

最重要的是Root，Root是状态管理中心，其他组件是状态管理中心的视图和交互接口。看 `popover-root.vue`：

```vue
<script lang="ts">
import type { BooleanDefaults } from '../../types.ts'
import type { RenderStrategyProps } from '../../utils/use-render-strategy.ts'
import type { RootEmits, RootProps } from './popover.types.ts'

export interface PopoverRootBaseProps extends RootProps, RenderStrategyProps {}
export interface PopoverRootProps extends PopoverRootBaseProps {}
export interface PopoverRootEmits extends RootEmits {}
</script>

<script setup lang="ts">
import { computed } from 'vue'
import { RenderStrategyPropsProvider } from '../../utils/use-render-strategy.ts'
import { useForwardExpose } from '../../utils/use-forward-expose.ts'
import { PresenceProvider, usePresence } from '../presence/index.ts'
import { usePopover } from './use-popover.ts'
import { PopoverProvider } from './use-popover-context.ts'

const props = withDefaults(defineProps<PopoverRootProps>(), {
  autoFocus: undefined,
  closeOnEscape: undefined,
  closeOnInteractOutside: undefined,
  defaultOpen: undefined,
  modal: undefined,
  open: undefined,
  portalled: undefined,
  restoreFocus: undefined,
} satisfies BooleanDefaults<RootProps>)

const emits = defineEmits<PopoverRootEmits>()

const popover = usePopover(props, emits)

const presence = usePresence(
  computed(() => ({
    present: popover.value.open,
    lazyMount: props.lazyMount,
    unmountOnExit: props.unmountOnExit,
  })),
  emits,
)

PopoverProvider(popover)
PresenceProvider(presence)
RenderStrategyPropsProvider(computed(() => ({ lazyMount: props.lazyMount, unmountOnExit: props.unmountOnExit })))

useForwardExpose()
</script>

<template>
  <slot />
</template>

```

`const popover = usePopover(props, emits)` 创建了popover api，之后引入了presence，这个叫做存在性管理：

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

假设popover关闭了 open = false，我们是否应该立即从 DOM 中删除 Content？那不一定，如果立即删除，退出动画可能还没来得及播放，元素就已经消失了。因此需要presence用于管理这类生命周期：

|属性|作用|
|---|---|
|`present`|当前是否处于展示状态|
|`lazyMount`|是否等到首次展示时才挂载|
|`unmountOnExit`|退出后是否从 DOM 卸载|
因此root会管理两个状态，一个是Popover Machine的交互状态；一个是Presence 负责内容的挂载和卸载状态。

然后：

```ts
PopoverProvider(popover)
PresenceProvider(presence)
```

分别把两套状态提供给后代组件，这说明 Ark 并不是把所有功能都塞进 Popover Machine，而是会组合多个独立的能力模块。这是一个很值得借鉴的设计。

Trigger负责触发打开行为：

```ts
<template>
  <ark.button
    v-bind="popover.getTriggerProps(props)"
    :as-child="asChild"
  >
    <slot />
  </ark.button>
</template>
```

const popover = usePopoverContext() ，在通过context获取了api后，通过connect来获取dom props：

`popover.getTriggerProps(props)` 

它负责提供 Trigger 所需的 DOM 属性和交互逻辑，比如点击事件；`aria-expanded`； `aria-controls`； `data-scope`； `data-part`。具体字段以当前 Zag 版本的实现为准。

然后通过factory来渲染元素，这里的 `ark.button` 才是我们正在学习的 Vue Factory。

```vue
<ark.button
  v-bind="..."
  :as-child="asChild"
/>
```

Content：

```ts
const popover = usePopoverContext()
const presence = usePresenceContext()

const mergedProps = computed(() =>
  mergeProps(
    popover.value.getContentProps(),
    presence.value.presenceProps,
  ),
)
```

content同时依赖popover api 和presence api。Popover API 决定 Content 应该具备什么交互属性。Presence API 决定 Content 当前应该如何参与 DOM 生命周期。

然后：

```vue
<ark.div
  v-if="!presence.unmounted"
  v-bind="mergedProps"
  :as-child="asChild"
>
  <slot />
</ark.div>
```

它将两个系统的属性合并，再交给 Factory，这也说明了 `mergeProps` 在 Ark 中的重要性。如果一个组件同时使用多个行为系统，就需要把不同系统产生的 DOM props 合并起来。

看了前面两个Provider， `PopoverProvider`：共享 Popover Machine 连接出来的 API，`PresenceProvider`：共享 Presence 的状态和 DOM 生命周期控制能力。

那么第三个 `RenderStrategyPropsProvider` 是什么？

```ts
RenderStrategyPropsProvider(computed(() => ({ lazyMount: props.lazyMount, unmountOnExit: props.unmountOnExit })))
```

这个是负责向后台组件传递渲染策略配置的，不是传递popover的交互状态。Ark UI 中有一个概念叫 Render Strategy（渲染策略），后面单独抽一些章节来讲这个部分。

它主要解决一个问题：

> 一个组件关闭或者隐藏时，应该如何处理它的 DOM？

例如 Popover 关闭之后，Content 可以有几种处理方式：

1. 从未打开之前就不创建 DOM。
2. 打开过之后保留 DOM，但隐藏它。
3. 关闭后立即从 DOM 中移除。
4. 等退出动画结束后再移除 DOM。

这就涉及 `lazyMount` 和 `unmountOnExit`。这两个分别含义是延迟首次挂载，直到组件需要展示；退出后卸载DOM。

这两个配置控制的是 DOM 的生命周期策略，不是 Popover 的打开状态本身。不要和刚才说的presence给混淆了，presence重点是当前，是否应该存在、是否正在退出，来源是popover.value.open状态；后者是组件应该采用什么渲染策略，来源是lazyMount、unmountOnExit，用于传递生命周期配置，需要遵循 Root 渲染策略的后代组件。

usePopover：

```ts
export const usePopover = (
  props: MaybeRefOrGetter<UsePopoverProps> = {},
  emit?: EmitFn<RootEmits>,
) => {
```

传入props，保证可以响应式读取配置；emit接受vue组件的事件发射函数，让底层状态变化可以转换为vue事件。

整体调用关系是：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798016722378-2nokss0k.webp)

usePopover会生成唯一ID，依靠vue的useId()来生成组件实例唯一ID，它的内部有多个需要关联的元素：

- Trigger
    
- Content
    
- Title
    
- Description
    
- Positioner

这些元素之间需要通过 ID 建立 ARIA 关联。组件还会获取全局环境和语言配置：

```ts
const env = useEnvironmentContext(DEFAULT_ENVIRONMENT)
const locale = useLocaleContext(DEFAULT_LOCALE)
```

这样组件不需要自己来管理全局环境配置，而是从**上层 Context 获取。**`env` 主要用于获取 DOM 根节点：

```ts
getRootNode: env?.value.getRootNode,
```

这对 Portal、Shadow DOM 等场景很重要。`locale` 则提供方向信息：

```ts
dir: locale.value.dir,
```

例如：

- `ltr`：从左向右。
- `rtl`：从右向左。

这会影响组件的方向性和定位。context：

```ts
const context = computed<popover.Props>(() => {
  const localeProps = toValue<UsePopoverProps>(props)

  return {
    id,
    dir: locale.value.dir,
    getRootNode: env?.value.getRootNode,
    ...cleanProps(localeProps),
    // ...
  }
})
```

使用 `computed()`，意味着当 Vue Props、Locale 或 Environment 变化时，Machine 的配置可以重新计算。 `...cleanProps(localeProps),` 会把用户传入的 Popover 配置合并进来，然后它自己处理事件：

```ts
onOpenChange: (details) => {
  emit?.('openChange', details)
  emit?.('update:open', details.open)
  localeProps.onOpenChange?.(details)
},
```

因此这里做了三件事：发出标准的openChange事件；发出update:open，支持vue的 v-model:open；调用用户通过Props传入的onOpenChange回调。

这是一种非常典型的适配器设计：

```
Zag Machine Event
       │
       ▼
Ark Vue Wrapper
       │
       ├── Vue emit
       ├── v-model update
       └── User callback
```

这也是为什么 Ark 不直接把 Zag Machine 暴露给 Vue 使用，它需要处理两个框架之间的 API 约定。

```
Popover.Root
    │
    ├── usePopover()
    │      │
    │      └── ComputedRef<PopoverApi>
    │
    └── PopoverProvider(api)
              │
              ├── Popover.Trigger
              ├── Popover.Content
              ├── Popover.Positioner
              └── Popover.CloseTrigger
```

当你在模板中写：

```vue
<Popover.Root>
  <Popover.Trigger />
  <Popover.Content />
</Popover.Root>
```

Trigger 和 Content 不需要重新创建 Machine，只需要通过 `usePopoverContext()` 获取 Root 提供的 API，这就是 Compound Component 的核心协作机制。

### example


```vue
<script setup lang="ts">
import { Popover } from '@ark-ui/vue/popover'
import { XIcon } from 'lucide-vue-next'
import button from 'styles/button.module.css'
import field from 'styles/field.module.css'
import styles from 'styles/popover.module.css'
</script>

<template>
  <Popover.Root>
    <div class="hstack">
      <Popover.Trigger :class="button.Root">Click Me</Popover.Trigger>
      <Popover.Anchor :class="styles.Anchor">
        <input :class="field.Input" placeholder="Type here..." />
      </Popover.Anchor>
    </div>

    <Popover.Positioner :class="styles.Positioner">
      <Popover.Content :class="styles.Content">
        <Popover.CloseTrigger :class="styles.CloseTrigger">
          <XIcon />
        </Popover.CloseTrigger>
        <Popover.Title :class="styles.Title">Title</Popover.Title>
        <Popover.Description :class="styles.Description">Description</Popover.Description>
      </Popover.Content>
    </Popover.Positioner>
  </Popover.Root>
</template>
```

这个anchor.vue就是一个example，很适合来讲解，我们用trigger来触发popover的打开和关闭，通常是按钮。anchor负责一个定位参考元素让popover的内容可以相对于它进行定位。

这里：

```vue
<Popover.Trigger :class="button.Root">
  Click Me
</Popover.Trigger>

<Popover.Anchor :class="styles.Anchor">
  <input :class="field.Input" placeholder="Type here..." />
</Popover.Anchor>
```

意味着点击了按钮之后，会触发popover的打开，input会设置为定位的锚点，将`Popover.Content` 放置在锚点附近。

>注意，Anchor 本身不负责打开 Popover，也不等同于 Trigger。

anchor和potioner分开了，可以让前者来提供定位参考元素，后者来承载定位结果，控制内容的位置。content是告知用户内容的信息。

## ark factory

你可以使用 `ark` 工厂来创建自己的元素，这些元素与 Ark UI 组件功能完全相同。

```vue
<script setup lang="ts">
import { ark } from '@ark-ui/vue/factory'
</script>

<template>
  <ark.span as-child>
    <a href="#">Ark UI</a>
  </ark.span>
</template>
```

工厂将 child 元素替换成 `span` ，因此这会生成：

```html
<a href="#">Ark UI</a>
```

你传递给 `ark.span` 的**任何属性都会被合并到子元素上**，这就是工厂机制将样式和行为转发到你渲染的内容的方式。

## ID Composition 

在组合需要协同工作的组件时，使用 `ids` 属性来共享 ID，以确保适当的可访问性和交互。
例如：

```tsx
import { Avatar } from '@ark-ui/react/avatar'
import { Tooltip } from '@ark-ui/react/tooltip'
import { useId } from 'react'

export const TooltipWithAvatar = () => {
  const id = useId()

  return (
    <Tooltip.Root ids={{ trigger: id }}>
      <Tooltip.Trigger asChild>
        <Avatar.Root ids={{ root: id }}>
          <Avatar.Image src="https://bit.ly/sage-adebayo" />
          <Avatar.Fallback>SA</Avatar.Fallback>
        </Avatar.Root>
      </Tooltip.Trigger>
      <Tooltip.Positioner>
        <Tooltip.Content>Segun Adebayo is online</Tooltip.Content>
      </Tooltip.Positioner>
    </Tooltip.Root>
  )
}
```


