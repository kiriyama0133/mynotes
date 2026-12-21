---
date: 2026-05-10
tags:
  - vue
  - components
---
useVirtualList是vueuse提供的一个composable，用于实现虚拟列表，它解决的问题是：当列表有大量数据时，不需要把所有数据都渲染成 DOM，只渲染当前可视区域附近的部分数据。

## 基础实现

```ts
const { list, containerProps, wrapperProps, scrollTo } = useVirtualList(computed(() => props.items), {
  itemHeight: heightAt,
  overscan: props.overscan,
})
```

vueuse返回的对象里，这四个成员分别作用于：

| 返回值              | 作用                      |
| ---------------- | ----------------------- |
| `list`           | 当前需要渲染的数据项及其原始索引        |
| `containerProps` | 滚动容器需要绑定的属性、ref 和滚动处理逻辑 |
| `wrapperProps`   | 内部包装容器需要绑定的样式等属性        |
| `scrollTo`       | 滚动到指定列表索引的方法            |
最重要的是list：

```vue
<VirtualListItem
  v-for="entry in list"
  :key="props.itemKey(entry.data, entry.index)"
>
  <slot :item="entry.data" :index="entry.index" />
</VirtualListItem>
```

entry不是原始数组的单纯的一个元素，而是vueuse虚拟列表提供的列表项描述对象，概念上可以理解为：

```ts
interface VirtualListEntry<T> {
  data: T
  index: number
}
```

假设原始数据：

```ts
const messages = [
  { id: 'a', content: 'Hello' },
  { id: 'b', content: 'World' },
  { id: 'c', content: 'Vue' },
  { id: 'd', content: 'VirtualList' },
]
```

当前滚动位置只需要渲染第 2、3 条，那么 `list` 概念上就是：

```ts
[
  {
    data: { id: 'b', content: 'World' },
    index: 1,
  },
  {
    data: { id: 'c', content: 'Vue' },
    index: 2,
  },
]
```

这样data是原始列表项，index是原始数组中的索引，而不是当前可视列表里的索引，这也是我们代码里使用：

```vue
<slot :item="entry.data" :index="entry.index" />
```

而不是直接传递 `entry`。

虚拟容器需要一个动态高度的计算函数，如果你有好几个组件：

```
消息 A：高度 80px
消息 B：高度 150px
消息 C：高度 220px
消息 D：高度 100px
```

### 高度测量

VueUse 计算列表项的位置时，需要知道每个列表项的高度。因此需要设计一个heightAt(index)来祖泽提供信息，你可以用ResizeObserver 测量并保存的真实高度，如果还没有测量结果，就使用 `estimateSize` 估算高度。

```ts
function heightAt(index: number): number {
  const item = props.items[index]
  if (item === undefined) return props.estimateSize

  return heights.value[props.itemKey(item, index)] ?? props.estimateSize
}
```

ok，实现了之后还需要让父组件在更新items的时候，vueuse可以及时通过响应式数据感知列表变化从而来更新虚拟列表。因此可以传入computed：

```ts
computed(() => props.items)
```

belike：

```ts
interface Props {
  items: readonly T[]
  /** 稳定 key：测量缓存与 v-for 都靠它，重排后必须不变 */
  itemKey: (item: T, index: number) => string
  /** 未测量前的估算高度，偏差越大首屏滚动条越容易跳 */
  estimateSize?: number
  /** 视口上下各多渲染多少项 */
  overscan?: number
  /** 贴底跟随：内容变长自动滚到底部，用户上翻后停手，回到底部自动恢复 */
  followLatest?: boolean
  class?: HTMLAttributes['class']
}

const props = withDefaults(defineProps<Props>(), {
  estimateSize: 120,
  overscan: 5,
  followLatest: false,
})
```

## 根据 `itemHeight` 和滚动位置计算出 `list`

由于每个组件的高度我们是可以通过测量来得到的，因此我们可以根据元素来计算偏移值。只是计算的时候，要考虑每个元素的实际高度，而不能简单用固定高度乘以索引。

假设有 5 条消息，每条消息的高度不同：

|Index|高度|起始 Offset|
|---|---|---|
|0|100px|0px|
|1|150px|100px|
|2|80px|250px|
|3|120px|330px|
|4|200px|450px|

计算公式：

$$
 Offset(i)=\sum_{k=0}^{i-1}Height(k) 
$$

例如第 3 个元素（index=2）：

$$
 Offset(2)=100+150=250px 
$$

所以它在整个列表中的起始位置是 250px。

浏览器滚动容器可以通过 element.scrollTop 来获取当前的垂直滚动距离，假设 element.scrollTop = 280，

我们需要找到满足以下条件的元素：

$$
 Offset(i) \leq ScrollTop < Offset(i+1) 
$$

按照刚才的数据：

- index 0：0～100px
- index 1：100～250px
- index 2：250～330px

所以当前滚动位置对应 index=2，实际虚拟列表还需要考虑容器高度，因为可视区域可能同时包含多个元素。

## Overscan 预渲染

我们怎么防止滚动的时候出现白屏现象，这个现象的本质就是以为只渲染视口的一部分，当你快速滚动的时候发现超出了这份部分的组件没来得及渲染，所以就白屏了，因此 overscan 是一种用额外 DOM 数量换取滚动连续性的策略。

目前理解的是：

$$
 Offset(i)=\sum_{k=0}^{i-1}Height(k) 
$$

这很好，但它引出了一个性能问题。

假设列表有 100,000 条数据：

- 每次滚动都从 index 0 开始累加高度，可能需要遍历大量元素。
- 每次测量高度变化后，如果重新计算所有元素的偏移量，也可能产生很大开销。

因此，成熟的动态高度虚拟列表通常需要考虑更高效的数据结构，例如：

- **Prefix Sum（前缀和）**：保存累计高度，快速查询位置。
- **Fenwick Tree（树状数组）**：支持高度更新和前缀和查询。
- **Binary Search（二分查找）**：根据 Offset 快速定位元素。

这也是为什么动态高度虚拟列表比固定高度虚拟列表复杂得多。

### 树状数组

假设我们有 8 个元素，代表虚拟列表中 8 条消息的高度：


```
Index:    1   2   3   4   5   6   7   8
Height:  10  20  30  40  50  60  70  80
```

我们经常要做的是查询前n个元素的高度总和，这个叫做前缀和，英文prefix sum。还有修改一个元素的高度，例如：

$$
PrefixSum(5)=10+20+30+40+50=150 
$$
如果直接使用数组：

```ts
function prefixSum(index: number) {
  let sum = 0

  for (let i = 1; i <= index; i++) {
    sum += heights[i]
  }

  return sum
}
```

复杂度就是On，如果列表有非常多的数据，就会造成频繁查询和修改，有较大的开销，树状数组就是为了解决这个问题而设计的。

它通过二进制运算，让数组中的每个位置负责管理一个特定长度的区间。

关键是这个函数：

$$
 lowbit(i)=i\ \&\ (-i) 
$$
它的作用是取出整数 i 二进制表示中最低位的 1 所代表的数值。

例如：

|i|二进制|lowbit(i)|
|---|---|---|
|1|0001|1|
|2|0010|2|
|3|0011|1|
|4|0100|4|
|5|0101|1|
|6|0110|2|
|7|0111|1|
|8|1000|8|
于是，树状数组中的每个位置负责一个区间：

$$
 C[i]=\sum_{k=i-lowbit(i)+1}^{i}A[k] 
$$

例如：

- $C[1] 管理 A[1]。$
- $C[2] 管理 A[1]～A[2]。$
- $C[3] 管理 A[3]。$
- $C[4] 管理 A[1]～A[4]。$
- $C[6] 管理 A[5]～A[6]。$
- $C[8] 管理 A[1]～A[8]。$

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1797841890838-58z4zd2c.webp)

注意，这些区间有重叠，并不是普通树那种互不重叠的子树结构。

如果我们去查询  $PrefixSum(7)$  ，我们不需要累加，直接访问 $C[7] → C[6] → C[4]$ ，对应区间：

```
C[7]：A[7]
C[6]：A[5] + A[6]
C[4]：A[1] + A[2] + A[3] + A[4]
```

合并后：

$$
 PrefixSum(7)=70+110+100=280 
$$

```ts
function prefixSum(index: number): number {
  let sum = 0

  while (index > 0) {
    sum += tree[index]
    index -= index & -index
  }

  return sum
}
```

### 元素高度变化

这个是动态高度虚拟列表要解决的问题，树状数组不需要重新计算所有区间。它只需要更新受 `A[3]` 影响的节点：

```ts
function update(index: number, delta: number) {
  while (index <= n) {
    tree[index] += delta
    index += index & -index
  }
}
```

从 index=3 开始：

```
3 → 4 → 8
```

只需要修改 $C[3]、C[4]、C[8]$。

因此：

|操作|普通数组前缀和|树状数组|
|---|---|---|
|查询前缀和|O(N)|O(log N)|
|单点更新|O(N)，若维护前缀和|O(log N)|
|空间复杂度|O(N)|O(N)|

当然也有缺点，树状数组不擅长动态改变数组结构


```
原始数据：

Index:  1   2   3   4   5
Value: 10  20  30  40  50
```

原来 index=3 之后的所有元素都发生了位置变化。

就代表原来有的索引关系会失效、需要重新维护被影响的树状数组节点，可能要移动大量的数据，状数组的单点更新是 $O(\log N)$，但这不代表任意插入、删除也是 $O(\log N)$。

因此它更适合的是长度固定、元素位置比较稳定的数据集合，就比如说我们刚才的这种场景。

