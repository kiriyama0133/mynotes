---
date: 2026-11-23
tags:
  - architecture
  - ai
  - ddd
  - workspace
  - pnpm
---
现在前端发展之迅猛，Ai发展之快速，技术迭代之夸张，为了以后自己能够有口饭吃，我决定现在开坑前端ai应用开发这个坑，现在许多大厂的ai应用需求也比较大，agent时代之下，代码能力的差距被缩小，放大的是架构设计的经验，因此，我们笔记也应当重点讲解架构，而代码为辅。

对于一个AI应用来说，它的核心原则应该是：模块化、关注点分离、可扩展、易于维护、按功能领域组织代码，而非按技术类型。所以说，我们在设计AI应用的时候，workspace应当管理多个应用和可复用的模块，首先应当做到领域分离，解决代码应该如何组织、业务边界如何划分的问题、workspace使用monorepo的方式，解决多个应用、共享模块、依赖和构建任务统一管理的问题。

两者结合，比单纯按照 `components/`、`hooks/`、`utils/`、`services/` 这种技术类型划分更适合中大型 AI 应用。

一个所谓的AI应用具有许多的复杂业务概念，比如说对话、智能体、工作流、工具、知识库、模型、记忆、执行过程、评估等，这些领域存在着业务关系，但是又具有相对独立的生命周期，例如Agent可以使用多个Tool，也可以执行Workflow，workflow也可以调用Agent，也可以调用普通tool。

我们组织文件的时候，倾向于通过领域来组织：

```

ai-platform/
│
├── apps/
│   ├── web/                    # Web 应用
│   ├── desktop/                # Electron 桌面应用
│   ├── api/                    # API 服务
│   └── worker/                 # 后台任务执行器
│
├── packages/
│   ├── domains/
│   │   ├── conversation/       # 对话领域
│   │   ├── agent/               # Agent 领域
│   │   ├── workflow/            # 工作流领域
│   │   ├── knowledge/           # 知识库领域
│   │   ├── model/               # 模型管理领域
│   │   └── execution/           # 任务执行领域
│   │
│   ├── ai-core/
│   │   ├── llm/                 # LLM 抽象
│   │   ├── providers/           # 模型供应商适配
│   │   ├── tools/               # Tool 系统
│   │   ├── memory/              # Memory
│   │   └── orchestration/       # Agent 编排
│   │
│   ├── infrastructure/
│   │   ├── database/
│   │   ├── event-bus/
│   │   ├── observability/
│   │   └── storage/
│   │
│   ├── contracts/               # API DTO、事件契约
│   ├── ui/                      # 共享 UI 组件
│   ├── config/                  # 共享配置
│   └── utils/                   # 通用工具
│
├── tooling/
│   ├── eslint/
│   ├── typescript/
│   └── scripts/
│
├── pnpm-workspace.yaml
├── package.json
└── pnpm-lock.yaml
  
```

让一个业务领域相关的代码尽可能聚集在一起。这里有一个重要的设计原则，apps放可运行的应用，packages方可以被独立依赖的模块。

例如：

- `apps/web` 是 Web 应用。
    
- `apps/desktop` 是 Electron 应用。
    
- `packages/domains/agent` 是 Agent 领域模块。
    
- `packages/ai-core/llm` 是模型调用基础能力。
    
- `packages/contracts` 是前后端共享的数据契约。

现在的有个概念，一个AI平台通常包含我们上面说的产品模块，但是ai应用不是都趋向于微前端，因为**前端是一种前端组织和部署策略，不是 AI 应用架构的必然形态。**

假设我们要构建一个综合型 AI Platform，我会考虑下面的结构：

![](https://pub-dd8e151a60af44cfbe36beaaf0ad54e8.r2.dev/2026/11/1795523777476-dyymbbkl.webp)

微前端的划分尽量以业务领域划分，而不是对应的技术组件划分。
- Agent Studio 是一个完整业务应用。
- Workflow Studio 是一个完整业务应用。
- Button、Input、Modal 则应该是共享 UI 组件，不应该各自成为微前端。

这样才能让每个微前端有独立的业务边界。文件组织应该如下：

```
apps/
└── workflow-studio/
    ├── src/
    │   ├── app/
    │   ├── features/
    │   │   ├── canvas/
    │   │   ├── nodes/
    │   │   ├── execution/
    │   │   └── debugging/
    │   ├── components/
    │   ├── services/
    │   └── main.ts
    │
    ├── package.json
    ├── vite.config.ts
    └── tsconfig.json
```

它应该具备自己的开发服务器、构建配置、路由入口、业务状态管理、API Client、测试体系、CI/CD 管线、部署产物。比如说能够使用下面的应用：

```bash
# 独立启动
pnpm --filter @app/workflow-studio dev

# 独立构建
pnpm --filter @app/workflow-studio build

# 独立测试
pnpm --filter @app/workflow-studio test
```

这才是真正意义上的独立开发和交付。独立构建、独立部署不意味着必须使用独立 Git 仓库。single-spa 的文档也明确介绍了 Monorepo 中多个 SPA 独立构建和部署的方案。由于我个人常用的构建工具链是vite，所以我们可以应该去研究最主流的module federation，通过它我们可以管理前端模块的组合，我们甚至还可以通过microsoft agent framework来管理ai任务执行，两者通过稳定api和事件契约连接，做到非侵入式的实现。

前 Module Federation 已经提供 Vite 集成，官方推荐的 Vite 插件是 `@module-federation/vite`。它支持 Host / Remote、共享依赖和运行时加载。

我们要先理解Host和Remote，Module Federation 的核心。Host是主应用，管理路由和导航，加载Remote，管理着全局认证，提供共享依赖。Remote A 是 Agent Studio，B是 Workflow Studio，他们都可以独立构建和部署，Host 在运行时加载它，而不必重新构建整个平台。

## Federation组织微前端项目

monorepo的结构应当如下：

```
ai-platform/
│
├── apps/
│   ├── shell/                  # Host
│   ├── chat/                   # Remote
│   ├── agent-studio/           # Remote
│   ├── workflow-studio/        # Remote
│   ├── knowledge-studio/       # Remote
│   └── model-center/           # Remote
│
├── packages/
│   ├── design-system/
│   ├── auth-client/
│   ├── api-client/
│   ├── contracts/
│   ├── telemetry/
│   └── shared-config/
│
├── services/
│   ├── platform-api/
│   ├── agent-runtime/
│   └── workflow-runtime/
│
├── pnpm-workspace.yaml
└── package.json
```

这里 `apps/*` 每一个都是可以单独运行和构建的 Vite 项目。一个remote的配置示例如下：

```bash
pnpm add -D @module-federation/vite
```

Agent Studio 的 `vite.config.ts`：

```ts
import { defineConfig } from "vite";
import vue from "@vitejs/plugin-vue";
import { federation } from "@module-federation/vite";

export default defineConfig({
  plugins: [
    vue(),

    federation({
      name: "agent_studio",

      filename: "remoteEntry.js",

      exposes: {
        "./App": "./src/App.vue",
        "./routes": "./src/routes/index.ts",
      },

      shared: {
        vue: {
          singleton: true,
        },
        "vue-router": {
          singleton: true,
        },
        pinia: {
          singleton: true,
        },
      },
    }),
  ],
});
```

Module Federation 的 `shared` 用来协调共享依赖版本。Vue、Vue Router、Pinia 这类具有全局运行时状态的依赖尤其值得考虑单例共享；但不应该把所有依赖都设置成 singleton。

一个优秀的开发者，应当正确学习到这些内容：

|顺序|内容|重要程度|
|---|---|---|
|1|Host / Remote / Exposes / Remotes|必须|
|2|Shared Dependencies / Singleton|必须|
|3|Remote Manifest / Runtime Loading|必须|
|4|Dynamic Remote Registration|必须|
|5|Remote Version Management|必须|
|6|独立部署与回滚|必须|
|7|类型声明与契约管理|必须|
|8|SSR、跨框架集成|后续|

特别是 Remote Manifest 和动态注册。

如果需要，我们甚至还可以用Microsoft Agent Framework，来实现Agent和工作流，官方将其核心能力分成 Agents、Harness Agent、Workflows 和 Integrations。
https://learn.microsoft.com/en-us/agent-framework/overview/?utm_source=chatgpt.com

**Microsoft Agent Framework 的学习模块** ：

**Agent**

模型调用、指令、Tool Calling、会话和上下文管理。

**Tools / MCP**

函数工具、外部服务、MCP Server、工具权限和审批。

**Workflow**

Executor、Edge、Graph、条件分支、Fan-out / Fan-in。

**State / Persistence**

会话状态、工作流状态、Checkpoint、恢复执行。

**Human-in-the-loop**

人工确认、审批、暂停和继续。

**Observability**

执行事件、Tracing、日志、Token 和耗时统计。

我们可以把Agent Framework给集成到微前端平台，我们可以构建一个独立的agent studio微前端，并通过**ASP.NET Core 后端集成 Microsoft Agent Framework，让用户能够创建、配置、运行和调试 Agent。**

### federation容易踩坑和解决思路

写到这里要打个预防针：Module Federation 的坑，几乎没有一个是"配置字段写错了"。**几乎全部来自边界没想清楚**——把运行时当构建期、把清单当源码、把共享当成继承。

这些坑可以分成三类：模块解析（构建期）、运行时单例（运行期）、工程与部署（环境）。下面对应着讲。

#### 一、把联邦模块名当源码路径导入

这是最常见、也最容易让人怀疑"配置是不是写错了"的一个。实际报错长这样：

```
Failed to resolve import "host_app/globalStore" from
"apps/remote-Chat/src/composables/useChatSettings.ts". Does the file exist?
```

想做的事很自然：宿主里有一个 `globalStore`，子应用想复用它，于是顺手写：

```ts
// ❌ 错
import { globalStore } from 'host_app/globalStore'
```

它错在**能解析的时机不同**：

- `host_app/ChatApp` 这类标识符是**运行时**才存在的。它由 remoteEntry 里的容器在浏览器里注册进 shareScope，宿主调用 `loadRemote` 之后才能取到。
- 而 `import 'xxx'` 是**构建期**行为。Rollup / Vite 要在打包时把它解析成一个真实文件路径。构建期根本没有 `host_app/` 这个目录，于是直接失败。

所以联邦模块还有一条隐含约束：**它只应该以 `import()` 的形态出现**，配合 `defineAsyncComponent` 或路由的 `component: () => import(...)`，让解析推迟到运行时。

```ts
// ✅ 对：延迟解析，运行期才向容器要
const RemoteChatApp = defineAsyncComponent({
  loader: () => import('remote_chat/ChatApp'),
})
```

**更重要的认知在下面这句**：

> `shared` 只协调**运行时**依赖的版本与实例，它不解决**构建期**的模块解析。要被共享的代码，必须是一个真实存在、能被 npm/workspace 解析到的包。

也就是说，"expose 一个 store 出来给别的应用 import" 这条思路本身就错位了。expose 的对象是**组件和模块入口**，不是服务注册表。

正确做法是把共享状态抽成 workspace 包，让它在构建期和运行期都成立：

```
packages/app-state/
├── package.json
└── src/
    ├── pinia.ts        # 全应用唯一的 Pinia 实例
    ├── globalStore.ts  # 全局状态定义
    └── index.ts
```

```ts
// packages/app-state/src/pinia.ts
import { createPinia } from 'pinia'

/**
 * 全应用唯一的 Pinia 实例。各应用以单例方式共享本包，
 * 因此宿主与远程拿到的是同一个 runtime，store 实例天然是同一个。
 */
export const pinia = createPinia()
```

```ts
// packages/app-state/src/index.ts
export { pinia } from './pinia'
export { globalStore } from './globalStore'
```

```json
{
  "name": "@agent/app-state",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": { ".": "./src/index.ts" },
  "peerDependencies": {
    "pinia": "^3.0.1",
    "vue": "^3.5.0"
  }
}
```

两端都变成同一句话，而且**两端都要把它登记进 `shared` 的 singleton**：

```ts
import { globalStore } from '@agent/app-state'
```

```ts
shared: {
  '@agent/app-state': { singleton: true },
}
```

还有一个善后动作容易漏：**删掉 expose 之后要清 `@mf-types`**（以及 `node_modules/.federation`）。这类目录是产物，不会随配置回收。残留的类型目录会让 TypeScript 继续"解析成功"，于是你删了代码、改了配置，编译却毫无反应——这种静默失效最消耗时间。

#### 二、singleton 到底在解决什么

先想清楚不共享会怎样。Vue 的运行时状态是**跟着模块实例走**的：

- 两个 Vue 实例 → 两套 `currentInstance` 与 effect scope。跨边界传 `ref` 会**失去响应性**，`provide/inject` 拿不到，`Teleport`、`Suspense`、内置组件注册全部失效。
- 两个 Pinia → `useStore()` 建出两套 store。宿主切了主题，远程读到的还是旧值；更隐蔽的是两边各自持有 SignalR 连接，一条消息被处理两次。

所以 `vue`、`pinia`、`vue-i18n`，以及自己写的全局状态包，都必须 singleton：

```ts
shared: {
  vue: { singleton: true },
  pinia: { singleton: true },
  'vue-i18n': { singleton: true },
  '@agent/locales': { singleton: true },
  '@agent/app-state': { singleton: true },
}
```

但**不要把所有依赖都设成 singleton**。单例的代价是版本被锁死：任何一次升级都要全平台同步验证。工具函数、纯展示组件、日期库这类无状态的依赖，重复一份完全无害，反而让各应用能独立升级。

真正容易出事的是"只在一边配了"。只在 host 写 `singleton`、remote 没写，协商就会退化成各自加载一份——而且**不报错**。所以这条配置项本身也该被当成契约来对待：两端必须逐字一致。

再补一个 `singleton` 不等于 `strictVersion` 的细节：版本不一致时，默认策略是"取已加载的高版本"，不抛错。如果远程调用的是低版本才有的 API，异常会出现在一个看起来完全不相关的位置。想让这类问题暴露出来，可以收紧：

```ts
vue: { singleton: true, strictVersion: true, requiredVersion: '^3.5.0' }
```

`strictVersion` 在 dev 下会直接抛错，很吵但很有用；生产环境要谨慎，它会把"版本漂移"从一个隐性 bug 变成一次白屏。

#### 三、单例 Pinia 不等于引用安全

这个坑严格说有 Vue 的一半，但它只有在跨应用共享 store 时才会暴露得这么彻底，值得单独记。

现象：**点发送没反应，刷新页面后消息才出现。**

根因是 store 内部整体替换了数组：

```ts
// chatStore 里
function setMessages(list: ChatMessage[]) {
  messages.value = list   // 整体替换，换了新数组
}
```

而组件侧解构出了"当时那个数组"：

```ts
// ❌ 错：拿到的永远是 setMessages 之前那个数组
const { messages } = chatStore
```

`messages.value = list` 换掉的是 `messages` 这个 ref 的**目标**，组件手里的旧引用没有任何变化。于是流式事件一直在往新数组里写，界面看着一动不动。

正确写法是 `storeToRefs`：

```ts
import { storeToRefs } from 'pinia'

const storeRefs = storeToRefs(chatStore)
return { ...storeRefs, inputPrompt }
```

它返回的 ref 指向的是**属性位置**，而不是属性当时的值，所以属性被重新赋值时能跟着变。

判断标准只有一句：**凡是有 `xxx.value = 新数组 / 新对象` 的 store 字段，就绝不能裸解构。**

顺带一个同样隐蔽的点：**expose 出去的模块是模块级单例**。写在 remote 模块顶层的东西——一个 `createSignalRConnection()`、一个 `new Map()` 缓存——无论宿主挂载几次，都是同一份。连接类资源必须放进 store，或者在组件 `onUnmounted` 里显式释放，否则"切走再切回来"就变成两条连接。

#### 四、环境变量：每个应用都在读自己那份 .env

monorepo 里每个 Vite 项目默认读**自己根目录**的 `.env`。于是宿主的 `.env.development` 里写着 `VITE_REMOTE_CHAT_URL=http://localhost:3001`，而 remote 项目里根本没有这个 key，读到 `undefined` 后回退到默认值。两边一旦有人改了端口，就是"配置改对了但还是连不上"。

统一 `envDir` 即可。注意它是**相对各 vite root** 的路径：

```ts
// apps/host-app/vite.config.ts
const envDir = '.'

// apps/remote-Chat/vite.config.ts
const envDir = '../host-app'
```

端口与地址则一律从 env 派生，而不是在 `vite.config.ts` 里再写一遍字面量：

```ts
import { defineConfig, loadEnv } from 'vite'
import vue from '@vitejs/plugin-vue'
import { federation } from '@module-federation/vite'

const envDir = '../host-app'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, envDir)
  const remoteChatOrigin = env.VITE_REMOTE_CHAT_URL || 'http://localhost:3001'

  return {
    envDir,
    plugins: [
      vue(),
      federation({
        name: 'remote_chat',
        filename: 'remoteEntry.js',
        exposes: {
          './ChatApp': './src/components/ChatApp.vue',
          './ChatSidebar': './src/components/ChatSidebar.vue',
        },
        shared: { /* 与宿主逐字一致 */ },
      }),
    ],
    server: {
      port: Number(new URL(remoteChatOrigin).port) || 3001,
      strictPort: true,
      origin: remoteChatOrigin,
      cors: true,
    },
    build: { target: 'chrome89' },
  }
})
```

这三个 server 选项都不是可选项：

- **`origin`**：remoteEntry 加载后，模块内部会基于**自身 origin** 去取后续 chunk 和 HMR websocket。不写的话 Vite 会拿请求的 Host 去猜——你从 `127.0.0.1:3000` 访问、配置里写的是 `localhost`，就会出现"宿主起来了、子应用白屏、控制台只有一串 404"。
- **`strictPort`**：端口被占用时宁可直接启动失败，也不要在 `strictPort: false` 下悄悄换到 3002，而宿主的 remoteEntry 还指着 3001。
- **`cors`**：dev 下两个应用 origin 不同，跨 origin 拉 `remoteEntry.js` 必须有 CORS 头，否则报的是 CORS 错误，但看起来很像"远程没起来"。

#### 五、optimizeDeps 会把联邦运行时预打包掉

dev 模式下 Vite 用 esbuild 预打包依赖。如果联邦插件和运行时被提前打成一个 chunk，`shared` 协商拿到的就不是一个可用的容器。典型症状：

```
Cannot read properties of undefined (reading 'init')
```

或者干脆共享依赖被加载了两份（`__federation_shared_vue` 出现两次）。解法是显式排除：

```ts
optimizeDeps: {
  exclude: [
    'vite',
    '@vitejs/plugin-vue',
    '@tailwindcss/vite',
    '@tailwindcss/oxide',
    '@module-federation/vite',
  ],
},
```

另一个和构建相关的是 `build.target`。联邦 runtime 用了 top-level await，target 太低会直接编译失败：

```
Top-level await is not available in the configured target environment
```

```ts
build: { target: 'chrome89' }   // 89 是 Chrome 支持 TLA 的版本
```

#### 六、类型：`@mf-types` 是产物，不是源码

在 tsc 眼里联邦模块不存在，`import('remote_chat/ChatApp')` 必然报 `Cannot find module`。两条路：

**路线 A（自动同步）**：让 remote 执行 `tsc --emitDeclarationOnly` 产出类型包，MF 会把它同步到宿主侧的 `@mf-types`，再用 `paths` 指过去。类型是真实的，但每个 remote 都要维护一个类型构建任务，并且这个任务成了 dev 启动的前置依赖——remote 没起过，宿主就没有类型。

**路线 B（手写声明）**：expose 面很小的时候最划算，也是当前项目的做法：

```ts
// apps/host-app/src/vite-env.d.ts
/// <reference types="vite/client" />

declare module 'remote_chat/ChatApp' {
  import type { DefineComponent } from 'vue'
  const component: DefineComponent<{}, {}, any>
  export default component
}
```

代价必须讲清楚：**这是假类型，props 完全不校验，expose 删了编译器也不会提醒你。** 所以两条纪律：expose 的面越小越好；跨边界传递的数据结构用共享包里的类型（`@agent/contracts`）约束，别指望 MF 类型自动同步来保正确性。

另外 `@mf-types/` 一定要进 `.gitignore`——它是生成目录，不同机器上内容不同，提交进去只会制造无意义的冲突。

#### 七、加载失败必须有兜底

宿主先起来了、remote 没起，或者 remote 部署挂了，`import()` 就是一个 reject。默认表现是**永久白屏**，控制台里只有一行 `net::ERR_CONNECTION_REFUSED`。用 `defineAsyncComponent` 把三态接住：

```ts
const RemoteChatApp = defineAsyncComponent({
  loader: () => import('remote_chat/ChatApp'),
  loadingComponent: RemoteLoadingState,  // 骨架屏
  errorComponent: RemoteErrorState,      // 带重试按钮
  delay: 100,                            // 100ms 内加载完就不闪骨架
})
```

三个细节：

- **`delay` 很重要**。不写的话每次切换都闪一下骨架，比安静等 80ms 更难受。
- **骨架屏要照着真实布局画**：侧栏宽度、气泡圆角、行高都对上，否则加载完还是会先白一下再变，白的那一下比骨架更刺眼。
- **重试要强制重建**。`loader` 失败了不会自己重试，靠换 `key` 重新触发：

```ts
onClick: () => { remoteRenderKey.value += 1 }
```

```vue
<component :is="RemoteChatApp" :key="remoteRenderKey" />
```

#### 八、样式会互相污染

remote 的 CSS 会注入到**同一个 `document`**。两个应用各自 `import 'tailwindcss'`，preflight 就注入了两遍——`box-sizing`、标题字号、列表缩进被反复重置，而且注入顺序取决于加载顺序，不稳定。

规则是：**preflight 只由宿主引入一次**，remote 只引 theme / utilities；或者给 remote 的样式加隔离前缀。验证方法很粗暴——打开 DevTools 看 `<head>` 里有几个 `<style>` 含 `*,::before,::after{box-sizing:border-box`，超过一个就是重复了。

#### 九、部署：remoteEntry 不能长缓存

`remoteEntry.js` 本质是**清单**，几 KB，每次发布内容都会变。它必须是：

```
Cache-Control: no-cache
```

而不是 `max-age=31536000`。缓存成永久的后果很具体：发布了新 remote，老用户浏览器拿到的还是旧清单，于是去请求已经被清掉的 hash chunk → 404 → 白屏，**而且刷新也修不好**，只能清缓存。

反过来，带 hash 的业务 chunk 应该长缓存：

```
Cache-Control: public, max-age=31536000, immutable
```

这一对必须分开配。把清单和产物用同一套缓存策略，是微前端上线后最典型的"我本地是好的"。

#### 一个可复用的排查顺序

按这个顺序走，能省掉大部分时间：

| 顺序 | 症状 | 先查什么 |
|---|---|---|
| 1 | 白屏 + `Failed to resolve import` | 是不是把联邦模块名当源码路径静态导入了 |
| 2 | 白屏 + 几乎无报错 | remote 起了吗？`curl -I http://localhost:3001/remoteEntry.js` 看是不是 200 |
| 3 | `reading 'init' of undefined` / 依赖两份 | `optimizeDeps.exclude` 与两端 `singleton` 是否一致 |
| 4 | 状态不生效、组件不响应 | 是不是裸解构了 store；是不是真的共享了同一个 pinia |
| 5 | 改了 remote 但没效果 | 清 `@mf-types`、`node_modules/.federation`、浏览器缓存 |
| 6 | 线上白屏、本地正常 | `remoteEntry.js` 的缓存头 |

最后回到架构层面收个尾：这些坑表面上都是技术细节，但根源只有一个——**边界没定清楚**。哪些东西必须是运行时协作的（组件、页面），哪些必须构建期共享（类型、store、契约），哪些只是恰好被两个应用用到（工具函数、图标）。第一类走 `exposes/remotes`，第二类走 workspace 包 + `singleton`，第三类**什么都不用做，让它重复**。把这三类分清，上面九条里的前三条基本不会再遇到。

## Web端的Agent文件编辑能力

blob/file是一次性、不可变的二进制/文本块，适合导入导出、上传下载、快照序列化，它不是可随机读写的文件系统，适合**导入导出、上传下载、快照序列化**。它不是"可随机读写的文件系统"，我们改了一个字节就得新生成blob，因此不适合编辑期间的实时存储后端。

如果要做长期的驻留的话，应该使用Uint8Array+一层VFS抽象，文本文件用 string，二进制用 ArrayBuffer。

|方案|适用|注意|
|---|---|---|
|内存 Map|临时会话、纯 AI 沙箱|刷新即丢|
|**OPFS**（Origin Private File System）|推荐，真正的文件语义、大文件、流式读写|需要 Worker（同步句柄 `createSyncAccessHandle`），浏览器支持已较好|
|IndexedDB|中小项目、需要结构化查询|大文件要分块，别整块塞|
|Cache Storage|离线资源缓存|不适合作为项目数据源|

这里重点讲一下OPFS，这个是file system api的一部分，提供了一块仅当当前网页源可见的，对于用户完全不可见的沙盒存储空间，可以通过`navigator.storage.getDirectory()`这个异步方法直接访问这个文件系统的根目录，像操作本地文件一样，在其中创建、读取、写入文件和文件夹。

与LocalStorage和indexedDB相比，具有存储大文件和高性能读写方面的优势，OPFS性能突出的根本原因在于其**私有性**。它绕过了用户可见文件系统所需的一系列安全检查和权限授予流程，实现了低级别的、逐字节的直接访问，并且支持**原地写入（in-place write）**，无需像操作真实文件那样通过临时文件中转，因此速度极快。

安全上来说，对于agent工具的设计也很重要：

它对用户不可见，无需用户授权，性能又高，没有安全检查开销，很适合用于agent的中间工作区、缓存、草稿。

而且呢，社区上已经有了一些专门为了agent场景设计的opfs封装库，例如`opfs-extended`提供了熟悉的类文件系统接口和**跨标签页同步**能力；`@cogineai/mafs-browser`则提供了基于OPFS的持久化存储资源（`OPFSResource`）。这些库可以简化你的集成工作。

`opfs-extended` 把浏览器原生的基于文件句柄的异步api封装成了我们使用nodejs或者日常操作电脑的时候非常熟悉的方法，它的官方说明中就直接点明了，提供的是 “a **familiar IFS interface** with metadata, permissions, watch events, batch operations...”。这里的 “IFS” 指的就是它封装出的 **`IFS`（InterFace for fileSystem）接口**。

原生opfs需要拿到根目录句柄，再逐级获取目录句柄，再获取文件句柄，最后创建`FileSystemWritableFileStream` 才能写入：

```js
// 伪代码示意原生 OPFS 的典型流程
const root = await navigator.storage.getDirectory();
const dirHandle = await root.getDirectoryHandle('my-dir', { create: true });
const fileHandle = await dirHandle.getFileHandle('hello.txt', { create: true });
const writable = await fileHandle.createWritable();
await writable.write('world');
await writable.close();
```

**`opfs-extended`**:

```js
import { createRoot } from 'opfs-extended';

const root = await createRoot('my-app'); // 在 OPFS 中创建一个根目录
const fs = root.mount(); // 挂载，获得熟悉的 fs 接口

// 直接像在 Node.js 里一样操作
await fs.writeFile('/hello.txt', 'world');
const text = await fs.readTextFile('/hello.txt');
await fs.mkdir('/deep/nested/dir', { recursive: true });
```

`@cogineai/mafs-browser` 提供了完整的读写接口，本质上就是一个为了浏览器环境设计的统一虚拟文件系统，为ai agent提供了一套标准化的文件操作api，它通过 `Workspace` 对象来暴露文件系统能力，核心读写方法非常直观：

- **写入文件**：使用 `ws.fs.writeFile(path, content)` 即可，支持写入字符串或二进制数据。[文档](https://www.npmjs.com/package/@cogineai/mafs-browser/v/0.1.0-alpha.0?activeTab=versions#1)
- **读取文本**：使用 `ws.fs.readFileText(path)` 可以直接获取文件的文本内容。[文档](https://www.npmjs.com/package/@cogineai/mafs-browser/v/0.1.0-alpha.0?activeTab=versions#1)
- **读取二进制**：使用 `ws.fs.readFile(path)` 则会返回文件的原始二进制数据（`ArrayBuffer`）。

它在`@cogineai/mafs-core`的基础上，增加了浏览器端的运行时支持。这意味着无论底层存储介质是内存还是opfs，对上层暴露的读写接口都是统一的。

例如，在 OPFS 持久化存储的快速开始示例中，读写方式与内存存储完全一致，但写入的数据可以在页面刷新后依然保留：

```js
import { MountMode, OPFSResource, Workspace } from '@cogineai/mafs-browser'

// 初始化基于 OPFS 的工作区
const ws = new Workspace({ '/': await OPFSResource.create() }, { mode: MountMode.WRITE })

// 写入文件（会持久化到 OPFS）
await ws.fs.writeFile('/state.json', JSON.stringify({ ok: true }))

// 读取文件
const state = await ws.fs.readFileText('/state.json') 

await ws.close()
```

那么如何让这些工具在前端调用呢，我们的agent本身是运行在后端的，为了使用到前端的OPFS能力，我们需要实现一套代收发机制，后端需要去定义一个叫做伪工具的东西。

mafService中，我们需要定义工具，但是不去真正执行文件读写，而是当做信号转发出去，当 LLM 决定调用 `write_file` 时，后端 `MafService` 的 Agent 循环会捕获到这个 `FunctionCallContent`。


---

## 插件契约与动态微前端扩展架构

当 AI 应用从「几个内置页面」演进成「可持续生长的工作台」时，很快会撞上两堵墙：

1. **工具耦合墙**：文件系统、画布操作、截图、数据库查询如果直接写死在某个微应用里，既没法按需启停，也没法跨应用安全复用（比如 Agent 需要读取 Design 的画布，但绝不能拥有修改画布的写权限）。
2. **分发与更新墙**：桌面端 Electron 打包后的代码都在只读的 `app.asar` / `extraResources` 中，如果每次改一行聊天 UI 或画布交互都要重打几百 MB 的安装包，迭代效率会直接崩盘。

解决这两个问题的核心框架思维，是把整个平台收敛为 **「极简不可变基座 + 可插拔扩展」**：

```text
不可变基座（随安装包分发，极少变动）
├── Electron 主进程（IPC 门禁 / SQLite / Overlay 静态服务 / 窗口壳）
├── host-app（纯工作台外壳：导航、侧栏、定高 Dock 栏、设置容器、RemoteBoundary）
└── remote-Tools（统一市场：工具插件 & 微应用的拖入安装、OTA 升级、回滚、README 展示）

双轨动态扩展（落地在可写的 <userData>/ 目录，热插拔 + OTA 空中更新）
├── 轨 1：能力插件（@kiriyama-agent/tool-sdk）   → <userData>/plugins/<id>/
└── 轨 2：微前端应用（@kiriyama-agent/remote-sdk） → <userData>/apps/<id>/<version>/
```

所有具体业务（Chat、Agent、OpenPencil 画布、模型与搜索配置、后端 `serverUrl`、Agent 对话轮数）**全部下放到动态微应用和插件中**，`host-app` 自身保持零业务耦合。

---

### 工具插件契约

工具插件回答的是：**「怎么让第三方或官方包安全地为 LLM 扩展新能力，并且宿主能真正执行、严格分流、校验依赖？」**

#### 单一事实来源

写工具最怕「TS 类型、运行时入参校验、喂给大模型的 JSON Schema」三处各写一份，改一个漏两个。SDK 用 `defineTool` 把三者合一：

```ts
import { definePlugin, defineTool, z } from '@kiriyama-agent/tool-sdk'

export const listDirTool = defineTool({
  name: 'fs_node_list_dir',
  description: 'List direct children of a directory inside the local workspace.',
  // 可选：单工具级平台与微前端分流约束（缺省继承插件级声明）
  platforms: ['desktop'],
  appIds: ['remote-agent'],
  parameters: z.object({
    path: z.string().optional().describe('Absolute workspace path, defaults to "/".'),
  }).strict(),
  async execute(args, context) {
    // args 自动推导出精确类型，且在进入 execute 前已通过 Zod safeParse 校验
    context.logger.info(`list_dir ${args.path ?? '/'}`)
    return '...'
  },
})
```

`defineTool` 在构建和运行时会完成三件事：
- 通过 `z.toJSONSchema(schema)` 自动剥离 `$schema` 元字段，生成干净的 OpenAI/Anthropic 兼容 JSON Schema；
- `invoke(rawArgs, context)` 先执行 `safeParse`，入参不合法直接抛出结构化错误，不让脏数据进入底层逻辑；
- 统一把返回值归一化为 `{ content, images?, change? }`（截图走 `images` 多模态通道，文件 diff 走 `change` 仅给 UI 渲染，绝不把 base64 塞进文本污染上下文）。

#### 二维权限分流：`platforms` × `appIds`

一个常见事故是：**Agent 微应用里突然能调用 Design 画布的写入工具 `pencil_upsert_nodes`**，或者 **Web 浏览器里把只支持 Desktop Node 的本地命令工具发给了大模型**。

因此契约在插件级与单工具级同时约束两个正交维度：

| 维度 | 取值 | 解决什么问题 |
| --- | --- | --- |
| `platforms` | `'desktop' \| 'browser'` 数组 | 隔离平台能力。`runtime: 'node'` 插件强制只能包含 `'desktop'` |
| `appIds` | 目标微前端 ID 数组（如 `['remote-design']`）或 `['*']` | 隔离业务边界，实现**读写分离** |

以 OpenPencil 插件（`tools/openpencil-plugin/index.ts`）为例：
- 插件级默认声明 `appIds: ['remote-design']`；
- **7 个只读交付工具**（`pencil_list_canvases`、`pencil_get_design_bundle`、`pencil_render_preview` 等）在单工具级显式放宽为 `appIds: ['remote-design', 'remote-agent']`，让 Agent 能读取设计稿写代码；
- **11 个画布编辑工具**继承插件级 `['remote-design']`，Agent 永远看不见也调不到。

`@agent/tools` 的 `ToolRegistry.isToolAllowed(tool, { appId, platform })` 与 Electron 主进程的 `plugins.invokeTool` 会做**双重把关**。

#### 确定性 GUID 与前置插件依赖契约

如果插件 A（如 `fs-node`）依赖插件 B（如 `fs`），只靠字符串 `id` 校验有两个隐患：**同名冒名插件**与**大版本不兼容漂移**。

解决方案是引入 **确定性 RFC 4122 UUIDv5（`guid`）**：

```ts
// 基于固定命名空间 + "id@version" 生成纯 JS 确定性 UUIDv5（Browser 与 Node 结果完全一致）
export function generatePluginGuid(id: string, version: string): string {
  // 同一 id@version 每次打包 GUID 完全一致，保证下游引用可复现；
  // 一旦修改 id 或升级 version，GUID 必然变化，自动拦截版本错配。
}
```

下游插件在 `manifest.dependencies` 中显式锁定前置插件的 `id + guid`：

```ts
dependencies: [
  {
    id: 'com.kiriyama.fs',
    guid: generatePluginGuid('com.kiriyama.fs', '1.0.0'), // 36f4af14-0140-5217-a1e8-00274c724e82
    name: 'Workspace Filesystem Core',
    version: '1.0.0',
  },
]
```

由此形成两层保护：
1. **UI 层（`remote-Tools`）**：安装、启用、禁用、卸载时实时校验，缺失或 GUID 不匹配立即弹出 Toast，精准提示前置插件的 `id` 与 `GUID`；
2. **运行时层（`syncInstalledPluginsToRegistry`）**：装载进全局 `toolRegistry` 前二次校验，前置依赖不满足的插件直接拒绝激活。

#### 4. 双运行时与 `kiriyama-pack-plugin` 打包器

- **`runtime: 'node'`**：打包脚本通过 `esbuild` 打成单文件 `tools/index.cjs`；桌面端主进程在 `agent:plugins:invoke-tool` 中校验路径无 `..` 穿越、清 `require.cache`、注入 `ToolContext`（含 `config`、`workspaceDir`、`AbortSignal.timeout(60_000)`、走 `stderr` 的 `logger`——**严禁 `console.log` 污染 stdio/IPC**）并执行。
- **`runtime: 'browser'`**：打成单文件 `index.js`（ESM），渲染进程通过 `readScript` 读取后经 Blob URL 动态 `import()` 装载，并通过 `globalThis[Symbol.for(...)]` 与微应用能力桥（如 `@agent/fs/provider-state` 或 `@agent/openpencil/bridge`）通信。

---

### 动态微前端契约与 Electron 空中更新

微应用扩展回答的是：**「Electron 打包后 `app.asar` 是只读的，如何做到像 VS Code 装扩展一样动态安装微应用、常驻 Dock/设置组件、并支持 OTA 空中更新与秒级回滚？」**

#### 绕过 `app.asar` 只读限制

Electron 永远不应该去修改 `app.asar`。桌面端主进程本来就启了一个本地回环 HTTP 服务（`web-server.ts`，监听 `127.0.0.1:<port>`，解决 `file://` 协议下 ESM 与联邦 CORS 被拒的问题）。我们只需把它升级为 **Overlay 路由**：

```ts
// apps/desktop/src/main/web-server.ts
function resolveOverlayOrBase(baseRoot: string, options: WebServerOptions, rawUrl: string) {
  const pathname = decodeURIComponent(rawUrl.split('?')[0] ?? '/')

  // 1. 优先命中 <userData>/apps/<appId>/<activeVersion>/（可写数据盘，带 Cache-Control: no-cache）
  if (options.resolveRemoteDir && pathname.startsWith('/remotes/')) {
    const rest = pathname.slice('/remotes/'.length)
    const slashIdx = rest.indexOf('/')
    if (slashIdx > 0) {
      const appId = rest.slice(0, slashIdx)
      const subPath = rest.slice(slashIdx + 1)
      const overlayRoot = options.resolveRemoteDir(appId)
      if (overlayRoot) {
        const candidate = resolveInsideRoot(overlayRoot, `/${subPath}`)
        if (candidate) return { file: candidate, isOverlay: true }
      }
    }
  }

  // 2. 未命中则回退到只读基座目录 extraResources/web/
  const fallback = resolveInsideRoot(baseRoot, pathname)
  return fallback ? { file: fallback, isOverlay: false } : null
}
```

Overlay路由技术是一种在网络之上叠加的逻辑路由层，它可以通过隧道技术将原始数据包封装在另一个网络协议比如说IP中进行传输，使得底层物理网络对上层逻辑网络透明。

因此核心在于封装与隧道，原始的完整数据包作为载荷，整体打包进入一个新的外层数据包里，通过特定协议在物理网络两端建立一条点对点的逻辑通道，封装后的数据包通过该通道进行传输。我们可以使用通用隧道GRE、Docker Overlay、专用协议比如VXLAN来实现。在数据中心或者kubernets等场景下，常使用VXLAN协议，它通过将二层以太网帧封装在UDP报文中传输，支持高达1600万个虚拟网络，解决了传统VLAN数量受限的问题。

因此，在叠加的概念上，我们可以实现文件系统、资源层面上的overlay。在底层的只读基础之上，叠加一层动态的、可写的数据，并且优先使用上层数据，这样我们就可以实现一个微前端或者资源的两级解析机制。这里，我们的微前端资源被当成了overlay，可以动态生成的资源，热更新的代码等，之后空中更新也很方便。

配合 SQLite `remote_apps` 表（记录 `active_version` 与 `previous_version`）实现 **原子 OTA 与秒级回滚**：

```text
<userData>/apps/remote-sample/
├── 1.0.0/   # 历史版本（绝不覆盖）
└── 1.1.0/   # 当前激活版本（含 app.manifest.json + remoteEntry.js + assets/ + README.md）
```

- **OTA 升级**：`net.fetch` 下载 `.zip` → 校验 `sha256` → 解压到独立版本目录 `1.1.0/` → 校验 `app.manifest.json`（含 `hostApiVersion` Semver 兼容检查）→ 原子更新 SQLite `active_version = '1.1.0', previous_version = '1.0.0'`；
- **崩溃回滚**：如果新版本在宿主的 `<RemoteBoundary>` 渲染抛错，点击「回滚到 v1.0.0」直接把数据库里的 `active_version` 与 `previous_version` 互换并重新注册联邦入口，**永不把桌面端更新砖掉**。

#### 运行时动态联邦加载的两个关键坑

从构建期写死 `vite.config.ts` 的 `remotes` 切换为 `@module-federation/runtime` 动态加载后，有两个非常隐蔽的实战坑必须记住：

注册与响应式渲染的时序竞态，因为微前端架构里@module-federation/runtime 是一个全局、非响应式单例的注册表，vue则是需要响应式来驱动视图更新的。

如果我们需要触发vue的渲染，dom挂载的时候组件内部去执行`loadRemote()`，此时 MF 的注册表里还是空的，就会直接报错`Remote "xxx" is not registered` 的致命错误，因此需要先注册后赋值的顺序。

必须**先调用 `registerRemotes(...)`，再更新 Vue 响应式列表**：

```ts
// ✅ 正确顺序：先向 MF Runtime 注册，再触发响应式列表更新
if (toRegister.length > 0) {
  registerRemotes(
    toRegister.map((item) => ({
      name: item.federationName,
      entry: item.entryPath, // http://127.0.0.1:<port>/remotes/<id>/remoteEntry.js?v=<ver>
      type: 'module',
    })),
    { force: true }
  )
}
installedApps.value = list
```

然后是`defineAsyncComponent` 对 `{ default: Component }` 的静默白屏，这个不是网络、模块注册、路由的问题，而是defineAsyncComponent的问题。

```ts
// Vue 3 核心源码片段
if (res && (res.__esModule || res[Symbol.toStringTag] === 'Module')) {
  res = res.default
}
```

Vue 3 的 `defineAsyncComponent` 只会对带有 `__esModule: true` 或 `Symbol.toStringTag === 'Module'` 的对象自动解包 `.default`。

当我们使用`@module-federation/runtime` 时，loadRemote返回的往往是一个跨环境包装后的js对象，比如 `{ default: Component, __federation_expose__: ... }`，它**没有** `__esModule` 标记。Vue 不会解包。直接把 `{ default: Component }` 当作一个“组件选项对象”传给了渲染器。因为里面没有 `render` 或 `setup`，Vue 就静默渲染白屏。

因此在 `loader` 里必须直接返回解包后的裸组件：

```ts
defineAsyncComponent({
  loader: async () => (await loadExposedComponent(app, app.manifest.exposes.app)).default,
})
```
#### 宿主扩展位设计

参考 VS Code 工作台布局，宿主向微应用开放 4 类共享扩展位，并且**同时支持「清单静态声明（冷启动生效）」与「运行时动态注册」**：

| 扩展位 | 静态声明（`app.manifest.ts`） | 动态 API（`useRemoteHost()`） | 特点 |
| --- | --- | --- | --- |
| 左侧导航项 | `nav: { label, icon, section, order }` | `setNavBadge` / `setNavMeta` | `label` 支持多语言映射，无需改宿主 `locales`；不加载 JS 即可渲染 |
| 左侧上下文侧栏 | `exposes.sidebar` | `registerSlotComponent('sidebar', Comp)` | 仅当前微应用激活时渲染，自动注入同一个 `RemoteHostContext` |
| 顶部 / 底部固定高度 Dock 栏 | `dockWidgets: [{ id, region, scope, expose }]` | `registerDockWidget(...)` | 顶栏与底栏统一固定高度 `h-7`（28px）；`scope: 'global'` 跨应用常驻（如 Chat「新聊天」、Agent「新建项目」） |
| 全局设置面板页签 | `settingsTab` + `exposes.settings` | `registerSettingsSection(...)` | 业务配置（`serverUrl`、模型、搜索、轮数）彻底下放到微应用，宿主设置只留通用偏好 |

> **框架克制原则**：既然共享容器已经允许微应用直接注册自己的 Vue 组件，就**不要**再抽象一套「传 JSON 描述按钮 + `onTrigger` 回调」的中间层——组件的外观与点击行为完全由微应用组件自治，宿主只管定高容器、上下文注入与卸载回收。

#### 4. 共享状态 vs 隔离状态、按需 UI 与受控 IPC

一个完整的 `remote-sdk` 必须把以下三条边界封装进标准接口，而不是靠开发者口头约定：

1. **状态边界（`@kiriyama-agent/remote-sdk/state`）**：
   - 全局状态（主题、语言、字号）统一走 `useSharedState()`（复用 `@agent/app-state` 单例）；
   - 微应用内部状态统一走 `defineRemoteStore(appId, storeName, setup)`：自动把 Pinia Store ID 命名空间化为 `remote:<appId>:<storeName>` 防止撞名，并登记清理句柄；微应用禁用/卸载/OTA 升级时宿主自动调用 `disposeRemoteStores(appId)` 回收内存。
2. **可选设计系统（`@kiriyama-agent/remote-sdk/ui`）**：
   - 作为独立 subpath export 暴露 `@agent/design-system` 并登记 `singleton: true`；
   - 想保持平台一致视觉的微应用直接引入，想自研 Canvas/WebGL 或自带 UI 库的微应用不引入则**零打包开销**。
3. **受控 IPC / Node.js 桥接（`host.ipc` + `manifest.permissions`）**：
   - **严禁向微应用裸露原始 `ipcRenderer`**；
   - 微应用在 `manifest.permissions` 显式申请白名单能力（`plugin:invoke`、`storage:private`、`dialog:open`、`clipboard`、`shell:open-external`），默认零特权；
   - 重度 Node.js 业务逻辑统一通过 `host.ipc.invokePluginTool(pluginId, toolName, args)` 委托给 `manifest.dependencies` 中声明的 `runtime: 'node'` 工具插件在主进程隔离执行。

---

### 三、这套扩展架构背后的 5 条设计原则

1. **契约先于实现**：先定 Zod Schema（`manifest.json` / `app.manifest.json`）与 `RemoteHostContext` 接口，再写宿主与打包脚本，前后端与第三方全部对齐同一份类型。
2. **冷热分离**：导航图标、多语言标题、README、依赖清单在静态清单层就完备，做到「安装即见信息，点开才载代码」。
3. **跨联邦通信靠 `Symbol.for` 与单例包**：绝对不通过 `host_app/*` 反向导入宿主源码；跨动态 chunk 共享的上下文键（如 `REMOTE_HOST_CONTEXT_KEY`、`@agent/api-client/server-url`、`@agent/fs/provider-state`）一律用 `Symbol.for(...)`。
4. **权限最小化与读写分离**：工具按 `platforms × appIds` 分流，微应用按 `permissions` 白名单授能，能走只读交付的绝不暴露写入能力。
5. **升级必须原子、失败必须可回滚**：所有外部制品落地到独立版本目录、经 `sha256` + `guid` + `hostApiVersion` 三重校验后再切指针，配合 `<RemoteBoundary>` 兜底，让扩展系统在真实生产环境中敢随时空中更新。
