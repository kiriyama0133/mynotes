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
ark ui vue目前并不是独立的`ContextMenu.Root` **来实现上下文菜单，而是复用** `Menu` **组件，在其中增加** `Menu.ContextTrigger`**。**

也就是说，右键菜单和普通下拉菜单使用的是同一套 Menu Machine、菜单内容部件和键盘交互逻辑，只是触发方式、定位方式不同，这也是ark-ui的一个特点，触发方式和状态机是完全解耦开来的。

官方文档也把 Context Menu 放在 [Menu 的使用示例](https://ark-ui.com/docs/components/menu?utm_source=chatgpt.com) 中：使用 `Menu.ContextTrigger` 响应右键，并支持触摸或手写笔长按。这个和之前的Popover的思路很像，先找到Root，再去追踪各个Part，最后看它们如何调用zag的connect api。

一个基础的右键菜单大致是这样：

```vue
<script setup lang="ts">
import { Menu } from '@ark-ui/vue/menu'
</script>

<template>
  <Menu.Root>
    <!-- 右键或长按的目标区域 -->
    <Menu.ContextTrigger>
      Right click me
    </Menu.ContextTrigger>

    <!-- 菜单定位容器 -->
    <Menu.Positioner>
      <Menu.Content>
        <Menu.Item value="edit">Edit</Menu.Item>
        <Menu.Item value="copy">Copy</Menu.Item>
        <Menu.Item value="delete">Delete</Menu.Item>
      </Menu.Content>
    </Menu.Positioner>
  </Menu.Root>
</template>
```

这里的几个组件职责如下：

|组件|作用|是否必需|
|---|---|---|
|`Menu.Root`|创建菜单 Machine、提供 Context|必需|
|`Menu.ContextTrigger`|接收右键和长按事件|必需|
|`Menu.Positioner`|根据鼠标位置定位菜单|必需|
|`Menu.Content`|菜单内容容器|必需|
|`Menu.Item`|菜单选项|按需求添加|
|`Menu.Arrow`|菜单定位箭头|可选|
|`Menu.ArrowTip`|箭头尖端|可选|
|`Menu.Separator`|菜单分隔线|可选|
|`Menu.ItemGroup`|菜单选项分组|可选|
|`Menu.ItemGroupLabel`|分组标题|可选|
|`Menu.CheckboxItem`|复选菜单项|可选|
|`Menu.RadioItemGroup` / `Menu.RadioItem`|单选菜单项|可选|

这些部件都来自同一个 Menu 组件体系，并不是另外拼装了一套 ContextMenu。官方的组件 Anatomy 也采用这套结构。

当前 Ark 仓库的 Vue 实现位于：

**packages/vue/src/components/menu/**

[menu-root.vue](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu-root.vue?utm_source=chatgpt.com) 核心 Root：创建 Machine、提供 Context、管理 Presence。

[use-menu.ts](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/use-menu.ts?utm_source=chatgpt.com) 核心 调用 Zag 的 machine、useMachine 和 connect。

[use-menu-context.ts](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/use-menu-context.ts?utm_source=chatgpt.com) 定义菜单 API 的 Context Provider 和 Consumer。

[menu-context-trigger.vue](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu-context-trigger.vue?utm_source=chatgpt.com) 重点 Context Menu 的实际触发组件。

[menu-positioner.vue](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu-positioner.vue?utm_source=chatgpt.com) 获取定位属性并渲染 Positioner。

[menu-content.vue](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu-content.vue?utm_source=chatgpt.com) 合并 Menu API 与 Presence 属性。

[menu-item.vue](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu-item.vue?utm_source=chatgpt.com) 处理菜单选项的状态和事件。

**其他值得看的文件**

- [menu.ts](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu.ts?utm_source=chatgpt.com)：Menu 命名空间的部件导出。
    
- [menu.types.ts](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu.types.ts?utm_source=chatgpt.com)：Root Props、Emits 类型。
    
- [menu.anatomy.ts](https://github.com/chakra-ui/ark/blob/main/packages/vue/src/components/menu/menu.anatomy.ts?utm_source=chatgpt.com)：Menu Anatomy。

## 触发原理

Menu.Trigger 里是没有任何的业务逻辑，逻辑在machine里，核心就是 `@zag-js/menu` 的 `getTriggerProps`：

```ts
// node_modules/@zag-js/menu/dist/menu.connect.mjs:219
getTriggerProps(props = {}) {
  const { value } = props
  const current = value == null ? false : triggerValue === value
  return normalize.button({
    ...parts.trigger.attrs,          // data-scope="menu" data-part="trigger"
    id: getTriggerId(scope, value),  // menu:${id}:trigger[:value]
    "data-uid": prop("id"),          // ← 多个 menu 实例时用它区分归属
    ...(value != null && { "data-ownedby": scope.id, "data-value": value, "data-current": dataAttr(current) }),
    "aria-haspopup": composite ? "menu" : "dialog",
    "aria-controls": getContentId(scope),
    "aria-expanded": value == null ? open : open && current,
    "data-state": open ? "open" : "closed",
    onPointerDown(e) { if (isTargetDisabled(e.currentTarget)) return; if (isContextMenuEvent(e)) return; e.preventDefault() },
    onClick(e) {
      if (e.defaultPrevented || isTargetDisabled(e.currentTarget)) return
      send({ type: open && value != null && !current ? "TRIGGER_VALUE.SET" : "TRIGGER_CLICK",
             target: e.currentTarget, value })
    },
    onKeyDown(e) { /* ArrowDown/ArrowUp/Enter/Space → ARROW_DOWN / ARROW_UP */ },
    onPointerMove / onPointerLeave   // 仅 submenu trigger-item 用（hover intent 多边形）
  })
}
```

请注意，在状态机模式里，真正触发的是onClick的send而非onPointerDown；`onPointerDown` 只做 `preventDefault()`，避免抢焦点、避免触发 focus 时的 `TRIGGER_FOCUS → closed`。

在状态机侧，当idle收到了`TRIGGER_CLICK` → 受控时只 `invokeOnOpen + setTriggerValue`，非受控 `target: "open"`；

`open` 收到 `TRIGGER_CLICK` → `closed` + `invokeOnClose` + `focusTrigger`（焦点还给 trigger）；

多 trigger 场景：`value` 使 `open && value != null && !current` 时发 `TRIGGER_VALUE.SET`，动作是 `setTriggerValue → setAnchorPoint → reposition → focusMenu`，即"换锚点"。

我们使用了是配置器模式，用`@zag-js/vue`（适配层）+ `@ark-ui/vue`（组件层）来完成了对应的包装。

zag 的 props 是 React 命名：`onPointerDown`、`onKeyDown`。而 Vue 的 `runtime-dom` 里：

```ts
// @vue/runtime-dom parseName
const event = name[2] === ":" ? name.slice(3) : hyphenate(name.slice(2))
```

`hyphenate("PointerDown")` → `"pointer-down"`，**监听器永远不会触发**。所以 `@zag-js/vue/src/normalize-props.ts` 做了重写：

```ts
function toCase(txt) { return txt.charAt(0).toUpperCase() + txt.substr(1).toLowerCase() }
const propMap = { htmlFor: "for", className: "class", onDoubleClick: "onDblclick",
                  onChange: "onInput", onFocus: "onFocusin", onBlur: "onFocusout",
                  defaultValue: "value", defaultChecked: "checked" }
function toVueProp(prop) {
  if (prop in propMap) return propMap[prop]
  if (prop.startsWith("on")) return `on${toCase(prop.substr(2))}`   // onPointerDown → onPointerdown
  if (preserveKeys.includes(prop)) return prop
  return prop.toLowerCase()
}
```

于是 `onPointerDown → onPointerdown → hyphenate → pointerdown` ✅，`onClick → onClick → click` ✅。

`use-menu.ts` 里 `const api = computed(() => menu.connect(machine, normalizeProps))`。所以每次状态机变化，模板里的 `menu.getTriggerProps(props)` 会重新求值。

menu-trigger.vue是个很薄的壳子：

```vue
<script setup lang="ts">
const props = defineProps<MenuTriggerProps>()
const menu = useMenuContext()      // createContext → provide/inject
useForwardExpose()
</script>
<template>
  <ark.button v-bind="menu.getTriggerProps(props)" :as-child="asChild">
    <slot />
  </ark.button>
</template>
```

props上挂着`onClick/onPointerDown`，用户又写 `@click`，所以是可以处理自己的点击和用户的点击事件的。

`asChild` 把 props 融进用户自己的元素。并且这里用了useForwardExpose()，把 `$el`、props 和子组件 expose 一并转发。

