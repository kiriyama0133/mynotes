---
date: 2026-12-06
tags:
  - web-client
  - components
  - architecture
---
这个模块的作用是将不同的前端技术栈开发的微前端可以聚合在一起，很大地解决开发团队技术栈不统一或者进度不一同步的问题，可以提高开发效率和方便分发。

它的核心概念是remote远端容器、expose远端暴露给外部的模块、shared两端约定好只保留一份的依赖。

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796554640369-v14lxnsz.webp)

## federation的配置

这一整条链路中，远端被加载的时候不会把自己的那份vue、pinia一起带过来，他通过shareScope协商，使用的是宿主已经加载好的那一份，这个就是微前端能够看起来像一个应用的基础。我们可以在vite.config.ts里看到相关模块的配置信息：

```ts
 plugins: [
      vue(),
      tailwindcss(),
      federation({
        name: 'host_app',
        filename: 'remoteEntry.js',
        remotes: {
          // 基座仅内置工具与微应用市场；其余业务微应用（Chat / Agent / Design 等）全部动态安装与 OTA 更新
          remote_tools: {
            type: 'module',
            name: 'remote_tools',
            entry: remoteToolsEntry,
            entryGlobalName: 'remote_tools',
            shareScope: 'default',
          },
        },
        shared: {
          vue: {
            singleton: true,
          },
          pinia: {
            singleton: true,
          },
          'vue-i18n': {
            singleton: true,
          },
          '@agent/locales': {
            singleton: true,
          },
          '@agent/app-state': {
            singleton: true,
          },
          '@agent/design-system': {
            singleton: true,
          },
          '@agent/tools': {
            singleton: true,
          },
          '@kiriyama-agent/remote-sdk': {
            singleton: true,
          },
        },
      }),
    ],
```

name和宿主的key是一致的，我们在`useDynamicRemotes.ts` 里调用的 `loadRemote('remote_agent/AgentApp')`，其中 `remote_tools` 这一部分就是远端的 `name`。如果拼错就会加载失败。

expoes的路径必须以./开头，对应路径基于该app的根目录，远端能够暴露多个模块，宿主并不需要一次性全部加载。你们的 `AgentApp`、`AgentSidebar`、`AgentTopDock` 就是分别按需使用的；点开 Agent 之前，`AgentSidebar` 根本不会被下载，我们来看个远端应用的配置就懂了：

```ts
 plugins: [
      vue(),
      tailwindcss(),
      federation({
        name: 'remote_agent',
        filename: 'remoteEntry.js',
        exposes: {
          './AgentApp': './src/components/AgentApp.vue',
          './AgentSidebar': './src/components/AgentSidebar.vue',
          './AgentTopDock': './src/components/AgentTopDock.vue',
          './AgentSettings': './src/components/AgentSettings.vue',
          './App': './src/App.vue',
        },
        // @agent/fs 故意没有列进来：它持有 OPFS 的 Workspace 单例，一旦宿主也开始用它，
        // 必须两端同时登记 singleton，否则会各建一个实例、看到两份目录缓存。
        shared: {
          vue: {
            singleton: true,
          },
          pinia: {
            singleton: true,
          },
          'vue-i18n': {
            singleton: true,
          },
          '@agent/locales': {
            singleton: true,
          },
          '@agent/app-state': {
            singleton: true,
          },
          '@agent/design-system': {
            singleton: true,
          },
          '@agent/tools': {
            singleton: true,
          },
          '@kiriyama-agent/remote-sdk': {
            singleton: true,
          },
        },
      }),
    ],
```

标记了singleton的模块只会保留一份，但是不会解决版本问题，如果宿主提供的版本不满足远端的`requiredVersion`，联邦默认会**回退到远端自己的那份依赖**，此时两份 `vue` 同时存在，`inject`、`provide` 会全部失效，界面不会报错，但全局状态不再变化。

>所以要么不写 `requiredVersion`，要么就让两端的版本严格对齐。

shared里没列出来的模块内部会被打成bundle，这里没有列`@agent/fs`：因为它它持有 OPFS 单例，只有两端都登记成 singleton 才安全。如果只登记一端，远端就会自己创建一个实例，各自维护自己的目录缓存。

在开发环境中，需要把`@module-federation/vite` 排除掉 dep optimize：

```ts
optimizeDeps: {
  exclude: [
	'vite',
	'@vitejs/plugin-vue',
	'@tailwindcss/vite',
	'@tailwindcss/oxide',
	'@module-federation/vite',
  ],
  // mafs-core 的 dist 顶层有 await（Node/OPFS 后端探测），esbuild 默认的 es2020 target
  // 无法降级 TLA 会直接报错；esnext 不做任何降级，dev 预构建才能过
  esbuildOptions: {
	target: 'esnext',
  },
},
```

前面几个是联邦插件改写Import时候需要的，esnext是因为依赖链里有顶层await，esbuild默认的chrome87目标无法降低，会导致整次预构建失败。

注意，远端需要开启cores: true，因为它由宿主的页面发起跨源请求，向 `localhost:3002` 拉取 chunk。

## 处理公共state

这一块要分成两个层次，否则容易把状态和上下文混为一谈：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/12/1796555296059-xp8nnnfh.webp)

跨应用共享的状态可以在模块中使用模块作用域，全应用有唯一实例：

```ts
// pinia.ts
export const pinia = createPinia()          // 模块作用域，全应用唯一实例

// globalStore.ts
export const globalStore = useGlobalStoreDefinition(pinia)  // 直接在模块顶层实例化

```

我贴一段完整代码：

```ts
import { computed, ref } from 'vue'
import { defineStore } from 'pinia'
import { setI18nLocale, type SupportedLocale } from '@agent/locales'
import { pinia } from './pinia'

export type ThemeMode = 'light' | 'dark'
export type LocaleCode = SupportedLocale
export type FontSize = 'sm' | 'md' | 'lg'
export type UserStatus = 'active' | 'inactive' | 'unactivated'

export interface GlobalUserProfile {
  userId: string
  username: string
  email: string
  tenantId: string
  companyName: string
  status: UserStatus
  avatarUrl?: string
}

/** 字号写进 CSS 变量，design-system 的 html 规则消费它，Tailwind 的 rem 尺寸随之等比缩放 */
export const FONT_SIZE_PX: Record<FontSize, string> = {
  sm: '14px',
  md: '16px',
  lg: '18px',
}

function applyThemeToDocument(nextTheme: ThemeMode) {
  if (typeof document !== 'undefined') {
    document.documentElement.classList.toggle('dark', nextTheme === 'dark')
  }
}

function applyFontSizeToDocument(nextFontSize: FontSize) {
  if (typeof document !== 'undefined') {
    document.documentElement.style.setProperty('--app-font-size', FONT_SIZE_PX[nextFontSize])
  }
}

const useGlobalStoreDefinition = defineStore('host-global', () => {
  const user = ref<GlobalUserProfile | null>(null)
  const theme = ref<ThemeMode>('light')
  const fontSize = ref<FontSize>('md')
  const locale = ref<LocaleCode>('zh-cn')

  const isAuthenticated = computed(() => user.value !== null && user.value.status === 'active')

  function setTheme(nextTheme: ThemeMode) {
    theme.value = nextTheme
    applyThemeToDocument(nextTheme)
  }

  function toggleTheme() {
    setTheme(theme.value === 'light' ? 'dark' : 'light')
  }

  function setFontSize(nextFontSize: FontSize) {
    fontSize.value = nextFontSize
    applyFontSizeToDocument(nextFontSize)
  }

  function setLocale(nextLocale: LocaleCode) {
    locale.value = nextLocale
    setI18nLocale(nextLocale)
  }

  function toggleLocale() {
    setLocale(locale.value === 'zh-cn' ? 'en' : 'zh-cn')
  }

  function setUser(nextUser: GlobalUserProfile | null) {
    user.value = nextUser
  }

  return {
    user,
    theme,
    fontSize,
    locale,
    isAuthenticated,
    setTheme,
    toggleTheme,
    setFontSize,
    setLocale,
    toggleLocale,
    setUser,
  }
})

export const globalStore = useGlobalStoreDefinition(pinia)
export type GlobalStoreInstance = typeof globalStore

```

我们没有像普通的vue组件一样在setup里调用`useGlobalStore()`，而是**直接从外部引入了 `pinia` 实例并传入**。远端组件在setup里直接 `import { globalStore }` 就能使用，不需要宿主经过`app.use(pinia)`。

远端是挂在宿主页面里的，并非一个独立的app实例，因此它自己没有 `app.use()` 的机会；如果靠 `useStore()` 去从 `getActivePinia()` 里取 pinia，在远端里会直接抛错。

因为 `@agent/app-state` 是 federation 的 `singleton`，宿主和所有远端 import 到的是**同一个模块实例**，也就 import 到了同一个 `createPinia()` 的返回值。所以 `globalStore.theme = 'dark'` 在任何一端执行，另一端立刻响应。

宿主的`usePreferences.ts` 负责写入：读取 localStorage，然后调用 `globalStore.setTheme`。远端则只读：

```ts
// remote-Chat/src/components/ChatApp.vue
const isDark = computed(() => globalStore.theme === 'dark')
```

这个叫做写端单一，读端分散，这个规则很重要，如果各个远端都直接修改`globalStore`，那么下次你排查“主题为什么突然变了”时，会找遍所有应用。宿主负责持久化和DOM副作用，例如applyThemeToDocument，如果远端需要改动，就通过`setTheme` 这类 action 写入。

我们通过RemoteHostProvider来注入远端应用注册的控件：

```vue
  <div class="flex min-w-0 items-center gap-2 overflow-hidden">
	<RemoteHostProvider v-for="w in topLeftWidgets" :key="w.widgetKey" :context="w.hostContext">
	  <component :is="w.component" />
	</RemoteHostProvider>
  </div>
```

组件里`RemoteHostProvider` 做的事情是 `provideRemoteHost(context)`，远端通过 `useRemoteHost()` 注入 `RemoteHostContext`。这里的 `ipc`、`registerSlotComponent`、`navigate`、`registerLifecycle` 属于**能力注入**，而非数据共享。

该组件的定义如下：

```ts
<script setup lang="ts">
import { provideRemoteHost, type RemoteHostContext } from '@kiriyama-agent/remote-sdk'

const props = defineProps<{
  context: RemoteHostContext
}>()

provideRemoteHost(props.context)
</script>

<template>
  <slot />
</template>

...
/**
 * 使用 Symbol.for 确保跨 Module Federation chunk 与动态加载的微应用拿到同一个注入键。
 */
export const REMOTE_HOST_CONTEXT_KEY: InjectionKey<RemoteHostContext> = Symbol.for(
  '@kiriyama-agent/remote-sdk/host-context'
)
/** 供宿主应用在 RemoteBoundary / SidebarOutlet 外层提供上下文 */
export function provideRemoteHost(context: RemoteHostContext): void {
  provide(REMOTE_HOST_CONTEXT_KEY, context)
}
/**
 * 在微应用组件（App / Sidebar / NavActions）内获取宿主上下文。
 * 独立启动（standalone dev）时返回 null，方便微应用优雅降级运行。
 */
export function useRemoteHost(): RemoteHostContext | null {
  return inject(REMOTE_HOST_CONTEXT_KEY, null)
}
/**
 * 宿主向微应用注入的统一通信、共享容器与受控 IPC 契约。
 * 微应用只依赖此接口，严禁反向 import `host-app` 源码或联邦模块。
 */
export interface RemoteHostContext {
  readonly appId: string
  readonly isSidebarCollapsed: Readonly<Ref<boolean>>
  /** 受控桌面原生 / Node.js 能力桥 */
  readonly ipc: RemoteIpcBridge
  /** 向宿主共享容器动态注册 Vue 组件（行为由组件自行定义）；返回清理函数 */
  registerSlotComponent(slot: ShellSlotName, component: Component): () => void
  /** 向宿主顶部/底部固定高度 Dock 栏注册常驻或应用级组件；返回清理函数 */
  registerDockWidget(widget: RemoteDockWidget): () => void
  /** 向宿主全局设置面板（SettingsPanel）动态注册设置页签；返回清理函数 */
  registerSettingsSection(section: RemoteSettingsSection): () => void
  /** 更新本微应用在左侧导航项上的角标（如未读数、运行中状态点，传 null 清除） */
  setNavBadge(badge: string | number | null): void
  /** 运行时动态覆写本微应用导航项的 label 或 icon */
  setNavMeta(patch: RemoteNavMetaPatch): void
  /** 注册激活/切离拦截等生命周期回调；返回清理函数 */
  registerLifecycle(hooks: RemoteLifecycleHooks): () => void
  /** 跨微应用跳转（返回 false 表示被当前应用拦截或目标不存在） */
  navigate(targetAppId: string, params?: Record<string, unknown>): Promise<boolean>
  /** 通过宿主统一 Toaster 发送通知 */
  notify(options: RemoteToastOptions): void
  /** 打开宿主全局设置面板 */
  openSettings(section?: string): void
}
```

这里是Symbol.for而不是直接使用Symbol，因为Vue 的 `provide`/`inject` 底层就是一个 `Map`，键是任意值，传字符串进去容易撞名，传递`Symbol()` 每次执行都是新值，所以在同一个模块里写 `Symbol()` 也没问题，因为一个模块只会求值一次。Symbol.for用的是全局符号注册表（`globalThis` 上一张共享的表），同一个字符串在整个JS运行时里永远返回同一个符号，跨chunk、跨副本都是同一个。


```ts
export const REMOTE_HOST_CONTEXT_KEY: InjectionKey<RemoteHostContext> = Symbol.for('...')
```

这里`InjectionKey<T>` 实际上是 `Symbol` 的类型标注，运行时就是个普通的Symbol，作用是把T记下来，让inject(KEY)能够自动推断出返回类型，偷懒的写法是：

```ts
export const KEY = Symbol.for('...')                   // 推断成 symbol
export const ctx = inject(KEY)                        // 返回 unknown
```

provide不是全局的，他把值挂在当前组件实例的providers上，只对后代组件可见，所以如果直接在 `App.vue` 顶层 `provide` 一个 context，那所有远端都会拿到**同一个** `appId`，这显然是不对的。

实际上的做法应该是每处挂载点都包一层：

```vue
<!-- App.vue -->
<RemoteHostProvider :key="`sidebar:${activeApp}`" :context="activeHostContext">
  <component :is="activeSidebarSlotComponent" />
</RemoteHostProvider>

<RemoteHostProvider v-for="w in topLeftWidgets" :key="w.widgetKey" :context="w.hostContext">
  <component :is="w.component" />
</RemoteHostProvider>

<RemoteHostProvider :key="`host:${activeApp}:${remoteRenderKey}`" :context="activeHostContext">
  <RemoteBoundary>...</RemoteBoundary>
</RemoteHostProvider>
```

三种组件的挂载点都有一层，各自展示不同应用的组件，侧栏显示当前激活应用的，Dock里是常驻应用的组件，主内容去只有当前激活的应用的，因此每层得各自对应appid的context：

```ts
const contextCache = new Map<string, RemoteHostContext>()
function getHostContext(appId: string) {
  const cached = contextCache.get(appId)
  if (cached) return cached          // 同一个 appId 永远返回同一个对象引用
  ...
  contextCache.set(appId, context)
}
```
缓存不仅解决了性能方面的优化，还能保证同一个appId的context是同一个对象，如果每次渲染都会新建一个对象，那么远端里`const host = useRemoteHost()` 拿到的引用每次渲染都会变，依赖它的 `watch` 会被反复触发，`onBeforeDeactivate` 里的闭包也可能指向旧的那份。








