---
date: 2026-12-22
tags:
  - components
  - zag
  - ark-ui
  - architecture
---
Ark-UI 是一个跨框架的headless UI 组件库，zag.js是背后的状态机驱动的交互逻辑层，他们不是两个相互竞争的UI库，而是处于不同的架构层次，Headless UI 是无头，ARK UI 的定义：

>Unstyled, accessible UI components for your Design System.

翻译过来就是：**不预设视觉样式、但提供完整交互行为和无障碍能力的组件库。**

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797927634997-5vtpe8tm.webp)

无头组件库提供交互逻辑、DOM 语义和属性，不规定最终视觉效果，常见的就是ark-ui还有tailwindcss官方的headless ui。

ark-ui把交互和无障碍行为都交给了组件库，把视觉设计权交给了使用者，它可以与Tailwind、Panda CSS、CSS Modules、普通 CSS 等配合。它提供了组件结构和组合方式、Root、Trigger、Content等组件Part，还有HTML属性和事件绑定、ARIA属性、状态相关的data-* 的属性，还有键盘、角点等交互行为。

例如：

```vue
<Dialog.Root>
  <Dialog.Trigger>
    打开对话框
  </Dialog.Trigger>

  <Dialog.Backdrop />

  <Dialog.Positioner>
    <Dialog.Content>
      <Dialog.Title>
        确认操作
      </Dialog.Title>

      <Dialog.Description>
        确定要继续吗？
      </Dialog.Description>

      <Dialog.CloseTrigger>
        关闭
      </Dialog.CloseTrigger>
    </Dialog.Content>
  </Dialog.Positioner>
</Dialog.Root>
```

这就是 Headless 的价值：交互逻辑复用，视觉表达自由。以下是我查到的公开数据，统计口径和时间不同，不能直接当作同一指标比较。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797928100349-3ms7eepc.webp)

这说明 Ark UI 已经形成了相当规模的开源社区和实际依赖生态，但它并不是像 React、Vue 那样的基础设施级普及程度。

Ark UI 官方有一个非常值得看的页面：Showcase，它列出了多个使用 Ark UI 构建的产品和设计系统。下面这些是比较有代表性的案例。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797928380173-asup4eze.webp)

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797928390722-mtl1ntnf.webp)

外，Ark UI 官方 Showcase 还收录了 AdGuard、HASH、NDLA、Pollinations、Vrite、Storyden、Promptmetheus、Cerberus Design System、Tark UI 和 Vuzeno 等项目。

## ARK-UI基于Zag.js

这一段是ark-ui的设计哲学，为什么ark-ui会基于zag来设计。zag可不是ark-ui出现之后才引入的，他们来自Chakra UI 团队。Zag 是Segun Adebayo 等人针对复杂 UI 组件行为抽象出来的底层工具。

Zag 官方文档解释了它的设计动机：

在 Chakra UI React 和 Chakra UI Vue 的开发过程中，团队发现组件状态、事件和副作用的协调经常产生问题。

尤其是：

- `useEffect`
- `useMemo`
- `useCallback`

这些 Hook 在复杂组件中相互配合，容易形成难以维护的逻辑，比如一个Dialog组件：

```ts
const [open, setOpen] = useState(false)

// esc关闭
useEffect(() => {
  if (!open) return

  document.addEventListener(
    "keydown",
    handleKeyDown
  )

  return () => {
    document.removeEventListener(
      "keydown",
      handleKeyDown
    )
  }
}, [open])

// 焦点快照和恢复
useEffect(() => {
  if (open) {
    previousFocusElement.current =
      document.activeElement

    contentRef.current?.focus()
  } else {
    previousFocusElement.current?.focus()
  }
}, [open])
```

这是个简化的示例，之后还会出现点击Trigger打开；点击遮罩关闭；按下ESC关闭；禁止背景滚动；打开时管理焦点；关闭时恢复焦点；嵌套；受控模式等等情况。

这些逻辑如果分散在多个Hook里，很容易发生执行时机和状态同步问题。因此Zag的设计目标就是把这些组件行为给集中建模，而不是让各个框架各自组织一套复杂的Hook。

### Zag的思想

Zag.js解决问题的思路是将组件行为从框架中抽离出来，使用有限状态机和**Statecharts 描述组件的交互过程。**

我们继续用 Dialog 举例，如果只使用普通Bool值：

```ts
const [open, setOpen] = useState(false)
```

我们只能知道 Dialog 当前是否打开。但是获取不了是否正在打开；是否在关闭；现在焦点在哪；是否允许关闭；当前应该执行什么操作、关闭之后需要恢复哪个元素的焦点，这些都是状态。

状态机就可以把这些行为组织起来，概念如图：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797934717285-jd0iepk6.webp)

以前是多个 Hook 分别处理组件行为；现在我们可以在一个 Machine 中集中描述状态、事件、条件和动作。

这个可以让组件行为更容易理解、测试和维护。为了实现跨框架，因此不能使用vue 、react自身提供的composable比如说useState、ref。

Zag 把核心行为抽离后，架构变成：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797934826951-74njaos0.webp)

但是值得特别留意的地方是Zag不是简单的提供一个`createMachine()`，然后让 Ark UI 自己处理所有其他工作。本身还提供了一套UI 组件行为抽象：

|Zag 的能力|解决的问题|
|---|---|
|Machine|定义组件交互规则|
|Service|运行 Machine|
|Context|保存组件动态数据|
|Transition|描述事件引起的状态转换|
|Guard|判断转换是否满足条件|
|Action|在转换时执行操作|
|Effect|管理副作用和生命周期|
|Connect|将机器状态转换为组件属性和事件|
|Adapter|接入 React、Vue、Solid、Svelte|
其中connect是ark ui学习里非常重要的概念，它相当于machine和实际组件之间的bridge。zag的dialog machine可能会提供：

```ts
{
  open: true,

  setOpen: (open) => {},

  getTriggerProps: () => ({
    "aria-haspopup": "dialog",
    "aria-expanded": true,
    onClick: () => {},
  }),

  getContentProps: () => ({
    role: "dialog",
    "aria-modal": true,
  }),
}
```

当然，只是概念的抽象，不是真的就这样实现。

Ark UI 会把这些行为进一步封装成：

```vue
<Dialog.Root>
  <Dialog.Trigger />
  <Dialog.Content />
</Dialog.Root>
```

这样，用户只需要使用组件 API，就能获得 Machine 提供的复杂交互能力。官方的 Custom Machines 文档也展示了如何自己创建 Zag Machine，再通过 `connect` 和 Ark 的组件辅助工具将其包装为 Ark 风格组件。https://ark-ui.com/docs/guides/custom-machine?utm_source=chatgpt.com

zag包的安装方式：

```bash
npm install @zag-js/core @zag-js/anatomy @zag-js/types @zag-js/react
```

对于其他框架，请将 `@zag-js/react` 替换为 `@zag-js/solid` 、 `@zag-js/vue` 或 `@zag-js/svelte`

machine负责承担状态和逻辑，而 `connect` 将其转化为各个部分的道具。它不依赖框架，因此这个文件对于 React、Solid、Vue 和 Svelte 都是一样的。要了解如何编写这样一个machine，请参阅 Zag 文档中的“Building Machines”。

实际上的完整组件构建链：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797935478389-zjwfwtx6.webp)

我们用machine来创建组件行为：

```ts
export const anatomy = createAnatomy('counter')
  .parts('root', 'decrement', 'value', 'increment')

const parts = anatomy.build()
```

anatomy是组件结构定义，counter组件是由4个部分组成：

|Part|职责|
|---|---|
|root|组件根节点|
|decrement|减少按钮|
|value|数值显示区域|
|increment|增加按钮|

注意，这里并没有创建任何 HTML，也没有创建 React 组件。它只是定义了组件的结构名称，后续可以用于生成各部分的属性，例如：

```ts
parts.increment.attrs
```

然后定义具体的schema，将machine的组成部分描述出来：

```ts
interface CounterSchema {
  props: RequiredBy<CounterProps, 'defaultValue' | 'min' | 'max'>
  context: { value: number }
  state: 'idle' | 'focused'
  event: EventObject
  action: 'increment' | 'decrement'
  guard: 'canIncrement' | 'canDecrement'
}
```

props是外部传入的配置；context是machine内部维护的数据；state是machine目前处于的状态；event是machine能够接受的事件；action是machine可以执行的动作；guard是判断某个状态是否允许转换。

注意state表示当前的交互状态，并不是conext里的状态。如：

ldle是没有聚焦；focused 是当前数值区获得焦点。

之后我们需要machine去定义状态和数据：

```ts
props: ({ props }) => ({
  defaultValue: 0,
  min: 0,
  max: 10,
  ...props
}),
```

这个是machine的默认配置，这里我们保存默认数值0，最小0，最大10，外部传入的属性覆盖默认值。

接着：

```ts
initialState: () => 'idle',
```

初始状态为 `idle`。

然后是比较重要的 `context`：

```ts
context: ({ prop, bindable }) => ({
  value: bindable(() => ({
    defaultValue: prop('defaultValue'),
    onChange: (value) => prop('onValueChange')?.({ value }),
  })),
}),
```

这里出现了 Zag 的 `bindable`，这是zag提供的一种可绑定数据机制，它会把声明这个数据，并把这个数据和外部属性、变更通知关联起来，这里有两个重要行为：

初始值从`defaultValue` 读取，value 发生变化时，调用外部的 `onValueChange`，这意味着机器既可以管理内部数据，也可以通过回调通知外部。

例如：

```ts
<Counter.Root
  defaultValue={2}
  onValueChange={(details) => console.log(details.value)}
>
```

当数值从 2 变成 3，外部就能收到对应通知。

第三层是事件、guard和Action，这个是状态机真正能发挥作用的地方：

```ts
on: {
  INCREMENT: {
    guard: 'canIncrement',
    actions: ['increment'],
  },
  DECREMENT: {
    guard: 'canDecrement',
    actions: ['decrement'],
  },
},
```

这里定义了两种事件：

- `INCREMENT`：请求增加。
- `DECREMENT`：请求减少。

它并没有直接说收到 `INCREMENT` 就一定增加，而是先经过 Guard 判断。看 Guard：

```ts
guards: {
  canIncrement: ({ context, prop }) =>
    context.get('value') < prop('max'),

  canDecrement: ({ context, prop }) =>
    context.get('value') > prop('min'),
},
```

这相当于给状态转换增加了条件，然后Action再去负责修改数据。

```ts
actions: {
  increment: ({ context }) =>
    context.set('value', (value) => value + 1),

  decrement: ({ context }) =>
    context.set('value', (value) => value - 1),
},
```

这里指的注意：事件本身不负责修改数据，事件触发转换、Guard来判断是否允许，Action来执行具体行为。

第四层是connect把machine转换为组件API，这是最为关键的桥梁：

```ts
export function connect<T extends PropTypes>(
  service: Service<CounterSchema>,
  normalize: NormalizeProps<T>
) {
  const { state, context, prop, send } = service
  const value = context.get('value')

  return {
    value,
    focused: state.matches('focused'),

    increment: () => send({ type: 'INCREMENT' }),
    decrement: () => send({ type: 'DECREMENT' }),

    // ...
  }
}
```

service是正在**运行的状态机实例**，normalize是用于**规范化不同框架所需DOM属性和事件处理器**。service根据machine创建并运行实例，然后 `connect` 把 service 转换成一个普通对象，也就是组件 API：

```ts
increment: () => send({ type: 'INCREMENT' })
```

它把一个底层的状态机事件封装成了一个更容易理解的组件操作。外部不必知道状态机内部的事件结构，只需要调用：

```ts
api.increment()
```

再看：

```ts
getIncrementProps() {
  return normalize.button({
    ...parts.increment.attrs,
    type: 'button',
    tabIndex: -1,
    'aria-label': 'Increase',
    disabled: value >= prop('max'),
    onClick: () => send({ type: 'INCREMENT' }),
  })
}
```

它把状态机逻辑转换成了真正可以放在DOM按钮上的属性，disabled是根据当前数值来决定是否禁用；aria-label提供无障碍名称；onClick点击时向机器发送事件；tabIndex：控制键盘焦点顺序。

因此connect承担了两项工作，把 `send()` 等底层操作变成 `increment()`；把机器状态和行为映射为各个 Part 的 props。总结下来就是状态机的API封装和DOM属性的映射。

接下来wrap it in ark，真正包装为框架组件，前面几层还没有创建React组件，现在进入couter.tsx，我们要创建context：

```ts
const [CounterProvider, useCounterContext] =
  createContext<counter.CounterApi>({
    name: 'CounterContext'
  })
```


它创建了两个东西：

- `CounterProvider`：向子组件提供 Counter API。
- `useCounterContext`：让子组件读取 Counter API。

因为我们想要最终可以通过这种方式来调用：

```tsx
<Counter.Root>
  <Counter.Decrement>-</Counter.Decrement>
  <Counter.Value />
  <Counter.Increment>+</Counter.Increment>
</Counter.Root>
```

`Increment`、`Decrement` 和 `Value` 都是独立的 React 组件，因此，Root 创建机器，Provider 将 API 传递给子组件。

我们需要用Root创建并运行Machine：

```ts
export const Root = forwardRef<HTMLDivElement, RootProps>(
  (props, ref) => {
    const {
      id,
      defaultValue,
      min,
      max,
      onValueChange,
      ...rest
    } = props

    const generatedId = useId()

    const service = useMachine(counter.machine, {
      defaultValue,
      min,
      max,
      onValueChange,
      id: id ?? generatedId
    })

    const api = counter.connect(service, normalizeProps)

    return (
      <CounterProvider value={api}>
        <ark.div
          {...mergeProps(api.getRootProps(), rest)}
          ref={ref}
        />
      </CounterProvider>
    )
  }
)
```


```ts
const service = useMachine(counter.machine, {...})
```

用zag的React Adapter，把machine接入到react的生命周期和响应式更新机制里，这里就是真正运行机器的地方了。

```ts
const api = counter.connect(service, normalizeProps)
```

它将机器转换成 React 能使用的组件 API，如果换成 Vue，那么就会使用 Zag 对应的 Vue 适配机制，而不是继续使用 React 的 `useMachine`。

```html
<ark.div />
```

ark.vid是ark ui提供的元素工厂，这个不是普通div，是ark提供的多态元素组件，可以接收规范化后的 HTML 属性、事件处理器以及 ref 等。这里就可以明显看出zag决定组件应该如何工作，ark来提供框架组件接口，以及和tml元素的集成方式。

```tsx
<ark.div
  {...mergeProps(api.getRootProps(), rest)}
  ref={ref}
/>
```
 
机器提供了

```json
{
  role: 'group',
  onFocus: machineFocusHandler
}
```

然后用户又传入了：

```tsx
<Counter.Root
  onFocus={userFocusHandler}
  className="my-counter"
/>
```

直接用对象展开运算符... 去展开可能会有覆盖风险，那么用户的 `onFocus` 就可能直接覆盖机器的 `onFocus`。`mergeProps` 就是为了处理这种合并场景。

它能够按照合并规则处理属性和事件处理器，让机器行为与用户传入的属性协同工作，而不只是简单覆盖。这对 Headless UI 特别重要，因为 Headless 组件必须允许开发者自由扩展，同时又不能轻易破坏内部交互逻辑。

其他部分很好解决比如Increment：

```ts
export const Increment = forwardRef<
  HTMLButtonElement,
  HTMLProps<'button'> & PolymorphicProps
>((props, ref) => {
  const api = useCounterContext()

  return (
    <ark.button
      {...mergeProps(api.getIncrementProps(), props)}
      ref={ref}
    />
  )
})
```

这里没有创建机器，也没有处理数值逻辑，只会从context获取api，然后调用 `getIncrementProps()` 获取机器定义的属性，通过 `ark.button` 渲染真正的按钮。

Value 稍微特殊一点：

```ts
{props.children ?? api.value}
```

如果开发者提供了 children，就显示开发者的内容；否则显示机器当前的数值。这就让组件既有默认行为，又保留了定制空间。

这样，整个调用过程就可以串联起来，模拟用户点击+按钮的时候，会发生：

用户点击increment，React收到了DOM的onClick事件，然后ark wrapper中api.getIncrementProps()中提供的事件处理器会被执行；之后connect发力，调用`send({ type: 'INCREMENT' })`；zag machine收到了`INCREMENT` 事件，检查 `canIncrement` Guard；条件满足，执行Action，执行 `context.set('value', value => value + 1)`；React Adaper订阅到机器的更新，驱动machine重新渲染；然后ark wrapper更新，connect重新读取状态，Value显示新数值，Increment更新disabled状态。

## 后续的学习：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798011813576-nm6d4omj.webp)

