---
date: 2026-12-28
tags:
  - components
  - vue
  - router
---
vue router的核心职责是把URL的变化给转换为Vue组件树的变化。官方文档列出的主要能力包括嵌套路由、动态路由、导航守卫、懒加载、历史模式、滚动行为、路由参数和自动激活链接等。

其中最值得学习的是RouterView和RouterLink相关的组件系统深度应用等等内容。

RouterView可以根据当前的渲染对应组件。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798460706838-wr2carx0.webp)

RouterLink可以将普通链接封装成路由导航组件。

使用方式：

```vue
<RouterView />
```

它不是简单地根据 URL 返回一个组件，而是一个真正的 Vue 组件。内部需要去完成：

1. 获取当前路由。
2. 根据当前 RouterView 的深度找到匹配的路由记录。
3. 获取对应的组件。
4. 创建对应的 VNode。
5. 将组件交给 Renderer 渲染。

特别值得研究的是嵌套路由：

```ts
const routes = [
  {
    path: '/user',
    component: UserLayout,
    children: [
      {
        path: 'profile',
        component: UserProfile
      },
      {
        path: 'settings',
        component: UserSettings
      }
    ]
  }
]
```

页面结构：

```
/user/profile

App
 └── RouterView
      └── UserLayout
           └── RouterView
                └── UserProfile
```

这里有一个非常有意思的设计：**RouterView 如何知道自己应该渲染第几层匹配路由？**

Vue Router 使用了 `viewDepthKey` 等内部注入键来管理视图深度，并通过 `matchedRouteKey` 传递当前匹配的路由记录。

https://router.vuejs.org/api/?utm_source=chatgpt.com

和之前学习的 `provide / inject`、组件实例的 `parent`、`provides` 有直接关系。

源码入口：[RouterView 官方介绍](https://router.vuejs.org/introduction.html?utm_source=chatgpt.com)。

 **RouterLink**

```vue
<RouterLink to="/user/profile">
  用户资料
</RouterLink>
```

它不仅仅是一个 `<a>` 标签包装器，还需要处理链接激活、精确匹配、点击的时候是否拦截浏览器默认跳转；是否应该执行 `router.push()` 或 `router.replace()`；是否应该添加 `active-class`。

例如：

```vue
<RouterLink
  to="/user"
  active-class="active"
  exact-active-class="exact-active"
>
  用户中心
</RouterLink>
```

建议重点研究 `useLink()`：它把 RouterLink 的导航与激活状态逻辑抽离成 Composition API。

**useRouter 和 useRoute：响应式系统与依赖注入** 是最该研究的部分。

```ts
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

router.push('/user/123')

console.log(route.params.id)
```

两者虽然看起来神似，但职责是完全不同的

|API|本质|作用|
|---|---|---|
|`useRouter()`|获取 Router 实例|导航、注册守卫、动态添加路由|
|`useRoute()`|获取当前路由对象|读取 path、params、query、meta|

其中 `route` 是响应式对象。例如：

```ts
const route = useRoute()

watch(
  () => route.params.id,
  (newId) => {
    console.log('用户 ID 变化：', newId)
  }
)
```

当 URL 从 `/user/1` 变成 `/user/2` 时，相关响应式依赖会被触发。这里可以研究Router实例是如何通过provider注入组件树的；当前的route是如何设计成响应式对象的；为什么useRoute不需要每次调用都创建一个新的route对象。

源码入口：[Vue Router Composition API](https://router.vuejs.org/guide/advanced/composition-api.html?utm_source=chatgpt.com)。

导航守卫和异步控制流也是vue router的一个重要机制，假设用户正在编辑一篇文章，点击其他页面时，你希望先确认是否放弃未保存的内容。

```ts
router.beforeEach((to, from) => {
  if (hasUnsavedChanges) {
    const confirmLeave = confirm('确定离开吗？')

    if (!confirmLeave) {
      return false
    }
  }
})
```

Vue Router提供了三类导航守卫。

|类型|API|作用|
|---|---|---|
|全局守卫|`beforeEach`|所有导航前执行|
|路由独享守卫|`beforeEnter`|进入指定路由前执行|
|组件内守卫|`onBeforeRouteLeave`、`onBeforeRouteUpdate`|组件离开或复用更新前执行|

更重要的是，守卫支持异步操作：

```ts
router.beforeEach(async (to, from) => {
  const user = await fetchUser()

  if (!user && to.meta.requiresAuth) {
    return '/login'
  }
})
```

**这里值得研究的底层机制**，Vue Router 必须解决一个问题，一次导航可能经过多个异步守卫，如何保证只有全部通过后，才能真正提交这次导航？

这维护了一套导航解析的流程，触发导航，得到目标路由 `to` 和当前路由 `from`。

执行离开组件的守卫。
执行全局 `beforeEach`。
执行复用组件的更新守卫。
执行路由配置中的 `beforeEnter`。
解析异步路由组件。
执行进入组件的守卫和全局 `beforeResolve`。
确认导航，更新当前路由状态。
执行 `afterEach`，随后触发 Vue 的视图更新。

这是官方文档列出的完整导航解析流程。推荐研究守卫的队列是如何组织的？ 怎么等待Promise的，return false如何取消导航；重定向和导航去掉有什么区别；导航未完成的时候，又重新发起新的导航会怎么办。

这些问题涉及 Promise、异步控制流、队列管理和竞态处理，非常适合 JS/TS 学习方向。

源码入口：[Navigation Guards](https://router.vuejs.org/guide/advanced/navigation-guards.html?utm_source=chatgpt.com)。

然后最该关注的是历史api和路由匹配，这一部分是 Vue Router 的底层基础。

先看最常见的初始化：

```ts
import {
  createRouter,
  createWebHistory
} from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    {
      path: '/',
      component: Home
    },
    {
      path: '/user/:id',
      component: User
    }
  ]
})
```

这里有两个不同的概念，历史和路由组。历史用于管理浏览器地址和历史记录，路由组管理了URL和组件之间的匹配关系。

Vue Router 提供三种常见的 History 实现：

|API|底层机制|URL 示例|
|---|---|---|
|`createWebHistory()`|HTML5 History API|`/user/123`|
|`createWebHashHistory()`|URL Hash|`/#/user/123`|
|`createMemoryHistory()`|内存中的历史记录|不依赖浏览器 URL|

尤其值得研究 `createWebHistory()`：

```ts
history.pushState({}, '', '/user/123')
```

它不会像**传统页面跳转那样重新加载整个页面，而是改变浏览器地址**，再由 Vue Router 更新当前路由状态。

使用 HTML5 History 模式时，服务器还需要配置 fallback，将未匹配的页面请求交给 SPA 入口，否则直接刷新 `/user/123` 可能得到 404。

 **路由匹配**

例如：

```ts
const routes = [
  { path: '/user/:id', component: User },
  { path: '/article/:category/:id', component: Article }
]
```

访问：

```ts
/user/123
```

Router 需要匹配出：

```ts
{
  path: '/user/123',
  params: {
    id: '123'
  }
}
```

这里涉及路径解析、动态参数提取、路由记录匹配、嵌套路由记录等。建议你阅读 Vue Router 的 `matcher` 实现，重点关注：

- `createRouterMatcher`
- `addRoute`
- `removeRoute`
- `resolve`

懒加载模式和动态导入，这个功能和之前学习的 ESM、动态 `import()`、Promise 有直接联系。

普通导入：

```ts
import User from './views/User.vue'

const routes = [
  {
    path: '/user',
    component: User
  }
]
```

这种情况下，User 组件通常会进入初始构建产物所关联的模块依赖图。

懒加载：

```ts
const routes = [
  {
    path: '/user',
    component: () => import('./views/User.vue')
  }
]
```

此时：

```ts
() => import('./views/User.vue')
```

返回的是一个 Promise。

用户第一次进入该路由时，Router 才需要解析这个组件模块。配合 Vite 或 Webpack，构建工具可以将它**拆分成独立代码块**。加载后的模块也会被复用。

这里有一个非常值得注意的区别：

```ts
// Vue Router 路由懒加载
component: () => import('./User.vue')

// Vue 异步组件
component: defineAsyncComponent(
  () => import('./User.vue')
)
```

两者不是一回事，Vue Router 有自己的路由组件解析机制，官方也明确建议不要把 `defineAsyncComponent()` 包装后的异步组件作为路由组件。

动态路由、滚动行为的优先级较低，但是实际的开发里却很常见。

**动态路由**

```ts
router.addRoute({
  path: '/admin',
  name: 'admin',
  component: Admin
})

router.removeRoute('admin')
```

适用于权限系统：用户登录后，根据后端返回的权限动态注册菜单和路由，**滚动行为**

```ts
const router = createRouter({
  history: createWebHistory(),
  routes,

  scrollBehavior(to, from, savedPosition) {
    if (savedPosition) {
      return savedPosition
    }

    return { top: 0 }
  }
})
```

它可以在路由切换后恢复滚动位置，或者滚动到指定元素。**导航结果**

```ts
const failure = await router.push('/user')

if (failure) {
  console.log('导航没有正常完成')
}
```

Vue Router 提供 `isNavigationFailure()` 和相关失败类型，用于区分导航取消、重复导航等情况。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1798466521442-gndwmyit.webp)

## View/Link



