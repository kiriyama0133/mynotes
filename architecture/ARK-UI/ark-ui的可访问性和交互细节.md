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
前面已经了解了zag machine到connect再到ark vue factory再到各个part组件，已经清晰了解了ark ui 的组件实现，现在开始学习 可访问性和交互细节。

学习了这一个章节，你将可以问答一个重要问题：

>一个组件不仅要能够响应鼠标点击，还必须让键盘、屏幕阅读器、辅助技术，以及不同输入设备的用户，都能正确地理解和操作它。

因此得分为两个层次：

1. **Accessibility：组件在语义上是否正确、辅助技术能否理解它。**
2. **Interaction：组件在不同输入方式下如何响应，以及如何管理焦点、状态和用户操作。**

两者紧密相关，但不是同一件事，比如 `aria-expanded` 属于可访问性状态表达，而按下 `ArrowDown` 后打开菜单属于交互行为。Ark UI 的可访问性不是简单地给 DOM 添加几个 `aria-*` 属性，而是将一套完整的交互规范落实到组件中。

它主要涉及五个方面：

|维度|解决的问题|典型实现|
|---|---|---|
|语义（Semantics）|屏幕阅读器如何理解组件|`role`、`aria-label`|
|状态（States）|用户能否感知组件状态|`aria-expanded`、`aria-selected`|
|键盘导航（Keyboard）|不使用鼠标能否操作|Enter、Space、方向键|
|焦点管理（Focus）|焦点应该在哪里|focus、tabIndex、Focus Trap|
|辅助技术反馈|屏幕阅读器能否获得动态信息|live region、aria-live|
这里有个很重要的概念：**WAI-ARIA Design Patterns**。

WAI-ARIA 不只是定义了一些HTML属性，还定义了常见交互组件应该遵循的行为模式，比如Menu、Dialog、Tabs、Listbox 都有各自的规范。

可以先阅读：

- [W3C：Developing a Keyboard Interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/?utm_source=chatgpt.com)
- [Ark UI GitHub：Accessibility First](https://github.com/chakra-ui/ark/blob/main/README.md?utm_source=chatgpt.com)

用之前我们讲解过的Menu来举例，可访问性的实现，假设组件的最终生成的类大致如下：

```html
<button
  type="button"
  aria-haspopup="menu"
  aria-expanded="false"
  aria-controls="menu-content"
>
  Open Menu
</button>

<div
  id="menu-content"
  role="menu"
  aria-labelledby="menu-trigger"
>
  <div role="menuitem" tabindex="-1">Edit</div>
  <div role="menuitem" tabindex="-1">Delete</div>
</div>
```

这些属性分别承担了不同的职责：

- `aria-haspopup="menu"`：告诉辅助技术，这个按钮会打开一个菜单。
- `aria-expanded`：表达菜单当前是否展开。
- `aria-controls`：建立 Trigger 和 Content 的关联。
- `role="menu"`：声明这个区域是菜单。
- `role="menuitem"`：声明内部元素是菜单项。
- `tabindex="-1"`：允许程序主动聚焦菜单项，但不让每个菜单项都成为普通 Tab 顺序中的独立停靠点，这个不是aria。

>注意：这里是帮助理解的简化示例，不是 Ark UI 某个版本的完整 DOM 输出。


Ark 的核心思路是让 Zag Connect 根据 Machine 当前状态生成这些属性。例如：

```ts
getTriggerProps() {
  return normalize.button({
    id: dom.getTriggerId(scope),
    'aria-haspopup': 'menu',
    'aria-expanded': state.open,
    'aria-controls': dom.getContentId(scope),
    onClick(event) {
      // ...
    },
  })
}
```

这段代码展示了一个重要设计：

Machine 决定状态，Connect 将状态映射成 DOM 属性和交互行为。因此，当 Machine 从 `closed` 变为 `open` 时，Connect 可以输出新的 `aria-expanded` 值。屏幕阅读器便能感知状态变化。

Menu 的具体键盘规则可以查看 [Ark UI Menu 官方文档](https://ark-ui.com/docs/components/menu?utm_source=chatgpt.com)。

真正复杂的内容是焦点管理，这一部分是这个笔记里最值得深入学习的部分。以Menu为例，用户打开菜单后，系统不仅要把菜单显示出来，还要处理：

1. 菜单打开时，焦点应该移动到哪里？
2. 按方向键时，焦点如何移动？
3. 按 Enter 或 Space 时，如何触发选项？
4. 按 Escape 时，菜单关闭后焦点回到哪里？
5. 点击菜单外部时，如何关闭菜单？
6. 打开子菜单时，如何协调父菜单和子菜单的焦点？

ark-ui的Menu文档说了默认行为，打开的时候焦点会移动到菜单内容；关闭的时候焦点返回Trigger，可以通过`initialFocusEl` 和 `finalFocusEl` 自定义焦点目标。

例如：

```vue
<Menu.Root
  :initial-focus-el="() => searchInputRef"
  :final-focus-el="() => saveButtonRef"
>
  <!-- Menu parts -->
</Menu.Root>
```

焦点管理并不是简单地在 `onClick` 里面调用一次 `element.focus()`，它需要和 Machine 生命周期结合：

```
TRIGGER_CLICK
      │
      ▼
Machine: closed → open
      │
      ▼
进入 open 状态
      │
      ▼
执行焦点管理逻辑
      │
      ▼
焦点移动到菜单
      │
      ▼
用户进行键盘操作
      │
      ▼
Escape / Select / Outside Interaction
      │
      ▼
Machine: open → closed
      │
      ▼
恢复焦点
```

这也是为什么 Zag 会将焦点管理、外部交互监听等封装成状态机相关的副作用，而不是让每个 Vue Part 自己处理。

我建议把下面这些机制作为源码学习重点。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798034017415-90b4095g.webp)

继续更新....