---
date: 2026-12-25
tags:
  - ssr
  - csr
  - vue
  - web-client
---
传统的ssr+水合我们已经非常了解了，可以不用赘述。这里主要讲解的同构渲染的问题，同一套应用逻辑在分别运行在node.js和浏览器这两个不同的运行环境里有什么不同。

## 传统水合和SSR

传统SSR+水合非常简单：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798200101287-s6kzdk81.webp)

只有三个重要的时间点，分别是fcp、ttfb、hydration这几个点。分别是浏览器第一次绘制文本、图片等内容；浏览器收到响应第一个字节的时间；客户端框架完成相应DOM的接管，可以响应框架绑定的交互。

SSR 主要改善首屏 HTML 的到达和展示；它不意味着客户端 JS 已经加载，也不意味着页面已经可以交互。

浏览器解析 HTML 后，确实会创建真实 DOM：

```
DOM
└── div#app
    ├── button
    │   └── "点赞"
    └── span
        └── "100"
```

用户能够看到按钮，也能看到数字，但是，这个 DOM 目前只是浏览器根据 HTML 创建的节点。HTML 本身不会携带一个可执行的 React 组件实例，也不会自动携带 `setCount` 这样的闭包。

所以客户端必须重新执行组件逻辑，建立客户端运行时所需要的状态和关系。

**Hydration 的核心就是：将已经存在的 DOM 与客户端组件树、状态和事件处理逻辑建立对应关系，尽可能复用现有 DOM，而不是从零创建一遍。**

这样水合就会加载客户端的js，恢复服务端渲染的时候使用的初始数据，客户端执行组件树，框架会根据组件逻辑得到预期结构：

```
组件树
└── App
    └── LikeButton
        ├── button
        └── count = 100
```

然后建立DOM与组件实例之间的对应关系，框架遍历已有 DOM，与客户端预期的节点结构进行匹配。匹配依赖节点类型、节点在树里的位置、文本内容和属性、组件边界、Fragment、Teleport、Suspense 等结构对应的特殊标记、React 中的 `data-reactroot` 之外的内部注释标记等实现细节。

最后接管事件和响应式更新，此后用户点击按钮，框架就能执行对应的状态更新逻辑。框架在服务端已经生成了一棵 DOM 树，客户端则重新计算一棵预期的组件树，两棵树不一样就会出现报错，叫做水合错误。

客户端：

```html
<ul>
  <li>文章 A</li>
  <li>文章 B</li>
</ul>
```

对应关系很清楚：

```html
服务端 DOM             客户端组件树

<ul>                   <ul>
  <li>文章 A</li>  ←→    <li>文章 A</li>
  <li>文章 B</li>  ←→    <li>文章 B</li>
</ul>                  </ul>
```

但如果客户端变成：

```html
<ul>
  <li>文章 B</li>
  <li>文章 A</li>
</ul>
```

或者服务端有两个 `li`，客户端只有一个，原先的对应关系就出现了问题。

这就是 Hydration Mismatch。

### ssr对seo的优化

ssr之所以对seo更加友好的原因是搜索引擎爬虫在第一次·请求页面的时候，就能从服务器返回的html中直接拿到完整的内容而不是先拿到一个几乎空白的html壳子，再依赖服务器执行javascript后才生成内容。

ssr会在服务端把页面渲染成完整的html返回，标题、正文、导航、链接和图片等信息直接存在于html源码中，爬虫无需等待js执行局就能够解析和索引主要的内容。

还可以降低对爬虫执行js的依赖。CSR的常见问题是初始的html只有`<div id="root"></div>`，内容靠 JS 加载。虽然说google的现代爬虫可以执行js，但是执行有那种排队、渲染预算、超时、失败等问题的情况下还有有些拧巴。

其他爬虫诸如社交平台抓取器、部分搜索引擎对js渲染的支持更弱。所以SSR可以让内容天然可见，更加稳妥一些。

SSR返回的html中包含着真实的 `<a href="...">` 链接，爬虫就可以顺着链接去发现和抓取更多的页面，提升站点的可发现性，CSR中的链接可能由js动态生成，发现的效率会降低。

### 对meta信息的稳定获取

首屏加载、减少白屏的内容说的已经够多了，所以这里就不再过多赘述，还有更重要的事情是Meta信息，SSR可以保证`<title>`、`meta description`、`canonical`、Open Graph、Twitter Card 等标签直接出现在 HTML 中。

这有利于搜索结果摘要和社交分享卡片的展示，CSR中这些标签可能后置注入导致部分抓取器拿不到。


## 同构渲染

同一套前端代码，既能在服务端侧运行和生成HTML，有可以在浏览器端运行接管交互，这个就叫做同构渲染。

它通常等于：

> **服务端渲染首屏 HTML + 客户端 hydration 水合接管**

服务端可能是node.js环境，执行组件代码，把页面渲染成html字符串返回给浏览器；浏览器环境加载同一套js代码，把事件、状态、路由等交互能力接上去。所以同构渲染不是单纯的服务端渲染，是一种架构方式，**服务端和客户端共享组件、路由、状态管理、数据获取逻辑等代码**。

以react/vue为例，浏览器去请求页面，node服务端匹配路由。node服务端匹配路路由，预先获取页面所需的数据，用同一套的组件代码来渲染出完整的html，把html和初始数据一起返回给浏览器。浏览器先展示html，用户很快就可以看到首屏，后面就是重复的水合操作了。

乍一看感觉和SSR很像，不过同构强调的是同一套代码，比SSR多了 **代码复用和客户端接管**。

服务端预取的数据要序列化到 HTML 中，客户端直接复用，避免首屏重复请求：

- 服务端：数据“脱水”到 `window.__INITIAL_DATA__`
- 客户端：从 `window.__INITIAL_DATA__` “注水”恢复状态

很熟悉对吧，简直和Nuxt.js一模一样，Nuxt.js就是一个典型的同构渲染框架。一个普通的 Vue 组件代码理论上会在服务端和客户端各执行一次。

在服务端会执行组件的`<script setup>` 逻辑，生成静态 HTML 字符串，这个阶段不会执行任何浏览器特有的api和dom事件监听器。客户端中浏览器先加载js，然后执行相同的组件代码进行水合，这个执行时为了将事件监听器绑定到已有的静态html中，并恢复响应式状态，使得页面变得可以交互。

这个机制正是导致需要在某些情况下明确指定“仅客户端渲染”的原因。

我们在nuxt里可以用.client.vue的命名办法讲一个组件完全从nuxt的服务端构建里排除。退而求其次则可以用`<ClientOnly>`来防止slot内容在服务端里执行。

## 流式渲染

StreamingSSR+Suspense 可以实现流式渲染，这是现代框架比如 React 18+、Vue 3、Nuxt 实现流式渲染的核心机制。

本质是将刚才说的SSR过程里的服务端渲染完整个页面这一步给拆分为多个独立的suspense边界，每个边界可以独立等待、独立流式输出，互不阻塞。

在传统的ssr里，服务端必须要等待所有数据获取和组件渲染完全不完成，才能生成完整的html字符串并发送给浏览器，任何一个慢查询或者慢API都会阻塞整个页面的首字节时间，我们叫做TTFB。

suspense的作用就是把页面切分成独立的块：

```vue
<Suspense fallback={<Skeleton />}>
  <SlowComponent />
</Suspense>
```

当服务端遇到了`<Suspense>` 边界时，不会等待其内部的异步内容完成，而是先输出一个占位符，然后继续渲染页面的其余部分。被 Suspense 包裹的慢内容，会在数据就绪后**以流的形式追加到同一份 HTML 响应中**。

这里我先讲一下suspense免得突兀。

这个是react和vue里都存在的额一种组件机制，核心作用是当组件树中的某个子组件暂时无法完成渲染的时候，暂停这部分内容的呈现，先显示一个备用UI，我们叫做fallback，等到依赖准备好了之后再去显示真正的内容。

没有 Suspense 时，开发者经常需要自己管理异步状态：

```tsx
function Recommendations() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("/api/recommendations")
      .then(res => res.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, []);

  if (loading) {
    return <RecommendationSkeleton />;
  }

  return <RecommendationList data={data} />;
}
```

如果每个组件都要去自己处理加载情况、失败情况，什么的，那么组件在复杂的时候，异步状态就会散落在很多的组件里面，这样就不方便管理了。因此suspense就提供了另一种思路，把**异步等待的边界**从组件内部提升到组件树的外部：

```tsx
function HomePage() {
  return (
    <main>
      <Header />

      <Suspense fallback={<FeedSkeleton />}>
        <Feed />
      </Suspense>

      <Suspense fallback={<RecommendationSkeleton />}>
        <Recommendations />
      </Suspense>
    </main>
  );
}
```

这样就能在组件树层面声明：

> 这部分子树如果暂时不能完成渲染，就显示我提供的 fallback。

注意：Suspense 并不会自动让普通的 `fetch()` 或 `useEffect()` 变成 Suspense 数据请求。它必须与能够向 Suspense 暴露等待状态的机制配合。

刚才展示的是react的用法，如果是Nuxt中的话，Nuxt 的 `<NuxtPage>` 内部已经集成了 Vue 的 `<Suspense>`，可以粗略理解为：

```vue
<RouterView>
  <Suspense>
    <component :is="Component" />
  </Suspense>
</RouterView>
```

因此，当你从一个页面跳转到另一个页面，而新页面存在异步依赖时，Nuxt 可以协调新页面的加载过程。它还会配合页面过渡动画、KeepAlive 等功能处理页面切换。

假设你的页面有一个用户信息组件，它需要异步加载数据：

```vue
<!-- components/UserProfile.vue -->
<script setup lang="ts">
const { data: user } = await useFetch('/api/user')
</script>

<template>
  <div>
    <h2>{{ user?.name }}</h2>
    <p>{{ user?.email }}</p>
  </div>
</template>
```

在父组件中：

```vue
<!-- pages/index.vue -->
<template>
  <div>
    <h1>首页</h1>

    <Suspense>
      <template #default>
        <UserProfile />
      </template>

      <template #fallback>
        <div>正在加载用户信息...</div>
      </template>
    </Suspense>
  </div>
</template>
```

okok讲完了，拉回我们的流式渲染的正题。

这样每个suspense边界可以独立地等待自己的异步数据，当某个边界的数据就绪的时候，服务端不会重新发送整个页面，而是流式追加一段包含已经完成html的chunk，并通过一小段内联脚本将其给替换到之前fallback占位符的位置。

后续的chunk到达的时候，react会优先对已经到达的边界进行水合，而不是等待整个页面的js全部加载完，这意味着用户可以在页面没有完全加载的时候，对已经就绪的部分进行交互。

nuxt也同样支持这种模式，而且实现方式和react高度对应，Nuxt有个实验性的功能叫做`ssrStreaming`：

```ts
export default defineNuxtConfig({
  experimental: { ssrStreaming: true }
})
```
启用后，服务端会立即发送html shell，包含了`<head>`、样式、预加载提示和入口脚本，然后使用vue的renderToWebStream()来渐进式输出主体内容。

vue中，异步组件配合`<Suspense>` 使用时，流式渲染机制是shell先发送，异步组件在suspense边界内解析完成之后，其html再被流式追加到响应中，vue的流式模型本质上就是**渲染树解析过程中对渲染输出的分块传输**。

因此我们会发现这个完全是服务端渲染管线，边界由suspense来管理，使用的是http chunked的模式，和llm场景完全不一样。

比较适用的场景是电商商品的详细页，页面结构可能有商品的标题、价格、图片等信息，还有推荐商品、用户评价等等内容，这一些列全都有可能有一系列的请求，有可能要做聚合请求。因此SSR是更好的选择，流式输出商品主信息+骨架屏。评价、推荐等内容各自在suspense的边界里等待，谁准备好了就流式替换，这样用户就可以很快看到购买信息，不阻塞首屏的加载。





