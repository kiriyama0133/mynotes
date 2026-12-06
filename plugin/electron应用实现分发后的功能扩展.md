---
date: 2026-12-06
tags:
  - plugin
  - electron
  - micro-frontend
---

Electron 应用打包分发之后，代码就在用户机器上了。要加功能只能发新版，用户重装一次。

但有一类功能其实不需要动主程序：**界面**。多一个「Agent 工作区」、多一个「设计画布」，本质上是多一棵 Vue 组件树，加上它对宿主能力的声明。这类东西可以像插件一样装进去。

本文讲我们怎么做的：微应用以 Module Federation 产物分发，装完立刻可用，还能回滚。

## 整体链路

```
微应用开发端                用户机器
vite build --mode desktop   ┌─────────────────────────┐
  → .dist/*.zip  ──install→ │ userData/apps/<id>/<ver>│
                            │          ↓              │
                            │ 本地回环静态服务 /remotes │
                            │          ↓              │
                            │ registerRemotes(entryPath)│
                            │          ↓              │
                            │ loadRemote('<fed>/App')  │
                            └─────────────────────────┘
```

关键决策有三个，后面逐个讲：

1. 微应用是**独立的 Vite 构建产物**，不参与宿主打包
2. 宿主通过**可动态注册的 remotes** 加载它，而不是构建期写死
3. 版本目录并存，切换版本 = 改数据库一行

## 微应用产物长什么样

微应用自己不打包成一个 app，只打包成「能被别人 import 的模块」。用一份配置生成器统一收口：

```ts
export function defineRemoteViteConfig(options: DefineRemoteViteConfigOptions): UserConfigFn {
  return defineConfig(({ mode }) => {
    const isPortableBuild = mode === 'desktop' || mode === 'remote-pack'

    return {
      base: isPortableBuild ? './' : '/',
      plugins: [
        vue(),
        tailwindcss(),
        federation({
          name: options.manifest.federationName,
          filename: 'remoteEntry.js',
          exposes,
          shared: { ...resolveInstalledShared(DEFAULT_REMOTE_SHARED), ...options.shared },
        }),
      ],
      optimizeDeps: {
        exclude: ['vite', '@vitejs/plugin-vue', 'tailwindcss', '@module-federation/vite'],
        esbuildOptions: { target: 'esnext' },
      },
      build: { target: 'chrome89', cssCodeSplit: false },
    }
  })
})
```

四个必须这么写的地方：

**`base: './'`**。产物要挂在 `/remotes/<id>/<version>/` 下，路径在打包时还不知道，必须用相对路径。

**`exclude` 里必须有联邦插件本身**。它改写 import 的时机和 Vite 的依赖预构建冲突，排除掉才能正常工作。

**`esnext`**。我们依赖链里有顶层 `await`（mermaid 之类的库），esbuild 默认的 `chrome87` 无法表达这种语法，整次预构建会直接失败，最后表现为面板白屏、控制台只有一行莫名其妙的报错。

**`cssCodeSplit: false`**。微应用的样式会以 `<style>` 注入宿主页面，拆成多个 chunk 后加载顺序不可控，容易出现「闪一下没样式」。

产物目录结构：

```
.dist/
├── app.manifest.json
├── remoteEntry.js
├── assets/
│   ├── __federation_expose_AgentApp-xxxx.js
│   └── style-xxxx.css
└── README.md
```

## 清单：微应用告诉宿主自己能干什么

`remoteEntry.js` 只能说明「我能被 load 到」，宿主还要知道「允许它做什么」。这份约定放在 `app.manifest.json`，由 zod 严格校验：

```ts
export const manifest = defineRemoteApp({
  id: 'remote-agent',
  federationName: 'remote_agent',
  name: 'Agent 工作区',
  version: '1.0.0',
  platforms: ['desktop', 'browser'],
  hostApiVersion: '^1.0.0',
  nav: { label: { 'zh-CN': 'Agent', en: 'Agent' }, icon: 'lucide:bot', order: 20 },
  exposes: { app: './AgentApp', sidebar: './AgentSidebar', settings: './AgentSettings' },
  dockWidgets: [
    { id: 'agent-new-project', region: 'top-right', scope: 'global', expose: './AgentTopDock' },
  ],
  permissions: ['storage:private', 'dialog:open'],
})
```

`permissions` 是这份清单的核心。它声明的是「我需要宿主开放哪些原生能力」，装的时候存进数据库，每次调用原生能力时按它判定：

```ts
function requirePermission(appId: string, permission: RemoteAppPermission): RemoteAppRow {
  const row = findRow(appId)
  if (!row || !row.enabled) throw new Error(`微应用 "${appId}" 未安装或已禁用`)

  const manifest = JSON.parse(row.manifestJson) as RemoteAppManifestDto
  if (!manifest.permissions?.includes(permission)) {
    throw new Error(`微应用 "${appId}" 未声明所需权限 "${permission}"，已拒绝调用`)
  }
  return row
}
```

`hostApiVersion` 是 ABI 检查，防止老微应用被新宿主用坏：

```ts
if (!isHostApiCompatible(manifest.hostApiVersion, HOST_API_VERSION)) {
  return { ok: false, error: `宿主 ABI 不兼容：微应用要求 ${manifest.hostApiVersion}，当前 ${HOST_API_VERSION}` }
}
```

`isHostApiCompatible` 只支持 `*`、`^x.y.z`、`>=x.y.z`、`x.y.z` 四种写法。`^` 按主版本号锁定：`^1.0.0` 在宿主 `2.x` 上会被判为不兼容。宿主接口一旦破坏性变更就必须升主版本，这条规则比任何文档都可靠。

## 安装：一次事务写文件 + 写数据库

装包是唯一需要精确控制顺序的地方。我们在 `installFromPath` 里做了严格的分段：

```ts
const parsed = parseRemoteAppManifest(rawJson)
if (!parsed.success) return { ok: false, error: `manifest 校验失败：${...}` }

const entryInfo = await stat(join(sourceDir, entryFile)).catch(() => null)
if (!entryInfo?.isFile()) return { ok: false, error: `微应用包缺少联邦入口文件：${entryFile}` }

const safeAppFolder = sanitizeSegment(manifest.id)
const safeVersionFolder = sanitizeSegment(manifest.version)
const versionDir = join(installRoot, safeVersionFolder)

await rm(versionDir, { recursive: true, force: true })
await cp(sourceDir, versionDir, { recursive: true })

// 文件落地成功之后才写库
db.update(remoteApps).set({ activeVersion: manifest.version, previousVersion, ... }).run()
```

三个要点：

**先校验，后落盘**。zod、平台声明、ABI、入口文件存在性，全部通过才 `cp`。任何一步失败都返回 `{ ok: false }`，磁盘上一个字节都没写。

**先 `rm` 再 `cp`**。同版本重装意味着上一个包可能损坏了，直接覆盖会把旧文件残留下来。整个目录删掉重来才是干净状态。

**文件成功后才写库**。反过来的话，数据库指向了一个不存在（或只拷了一半）的目录，启动时就 `loadRemote` 失败，而用户看到的状态是「已安装」。这类 bug 只能靠用户卸载重装，代价很大。

`sanitizeSegment` 拦住了 `id` 和 `version` 里的路径字符，防止 manifest 里写 `../..` 把文件写到 `userData` 外面：

```ts
function sanitizeSegment(raw: string): string {
  return raw.replace(/[^a-zA-Z0-9._-]+/g, '-')
}
```

## 目录结构：多版本并存

```
userData/apps/
└── remote-agent/
    ├── 1.0.0/          ← previousVersion
    ├── 1.1.0/          ← activeVersion
    └── 1.2.0/
```

版本是目录，不是覆盖。这样「回滚」只是把数据库里两列换一下：

```ts
db.update(remoteApps)
  .set({
    activeVersion: existing.previousVersion,
    previousVersion: existing.activeVersion,
    manifestJson: JSON.stringify(storedManifest),
  })
  .where(eq(remoteApps.id, appId))
  .run()
```

回滚前先确认目标版本的 `app.manifest.json` 还在：

```ts
const prevManifestPath = join(existing.installRoot, sanitizeSegment(existing.previousVersion))
const prevInfo = await stat(prevManifestPath).catch(() => null)
if (!prevInfo?.isFile()) return { ok: false, error: `历史版本 ${existing.previousVersion} 文件已缺失，无法回滚。` }
```

不检查的话，回滚后微应用加载失败，比不回滚还难处理。

## 宿主怎么加载它

这里是整个方案最关键的一步：**remotes 不能在构建期写死**。写死了加一个微应用就要重新打包宿主，等于没解决问题。

所以用运行时注册：

```ts
const { installedApps: dynamicApps, loadExposedComponent } = useDynamicRemotes()

async function loadExposedComponent(app, exposePath) {
  const request = `${app.federationName}/${exposePath.replace(/^\.\//, '')}`
  const loaded = await loadRemote(request)
  return { default: loaded?.default ?? loaded }
}
```

`useDynamicRemotes` 的内部做了三件容易漏掉的事：

```ts
const list = await bridge.list()
const enabled = list.filter((i) => i.enabled && i.manifest.platforms.includes('desktop'))

// 版本变了或入口变了，说明是升级/回滚，先通知宿主清理旧实例
const toRegister = enabled.filter((item) => {
  const sig = `${item.activeVersion}:${item.entryPath}`
  if (registeredSignatures.get(item.id) === sig) return false
  if (registeredSignatures.has(item.id)) onAppDisposed?.(item.id)
  registeredSignatures.set(item.id, sig)
  return true
})

// 先注册远端，再更新响应式列表
if (toRegister.length > 0) {
  registerRemotes(toRegister.map((i) => ({ name: i.federationName, entry: i.entryPath, type: 'module' })), {
    force: true,
  })
}
installedApps.value = list
```

**第一，用 `version:entryPath` 当签名**。它同时覆盖了升级和回滚：版本号变了入口 URL 也变了（URL 里带 `?v=<version>` 防缓存），签名必然不同。

**第二，`onAppDisposed` 必须在 `registerRemotes` 之前调**。旧的 Vue 组件树、Pinia store、提供的 context 都要先销毁，否则新版本加载时旧状态还在，会出现「改了代码但界面没变」。

**第三，`registerRemotes` 要在更新 `installedApps` 之前**。反顺序的话，响应式列表先变了，宿主立刻开始渲染 Dock 组件，发现远端还没注册，`loadRemote` 直接失败。

注册的入口地址由主进程生成，带版本前缀：

```ts
const basePath = `/remotes/${encodeURIComponent(row.id)}/${entryFile}?v=${encodeURIComponent(row.activeVersion)}`
const entryPath = origin ? `${origin}${basePath}` : basePath
```

那个 `?v=` 是必要的：升级后 `remoteEntry.js` 的 URL 如果不变，浏览器会拿缓存里的旧版本，用户看到的还是老界面。

## 六、本地静态服务

生产环境的微应用文件在 `userData` 里，不在 `resources` 里，需要一个能同时服务两边的静态服务：

```ts
function resolveOverlayOrBase(baseRoot, options, rawUrl) {
  const pathname = decodeURIComponent(rawUrl.split('?')[0] ?? '/')

  if (options.resolveRemoteDir && pathname.startsWith('/remotes/')) {
    const appId = rest.slice(0, slashIdx)
    const overlayRoot = options.resolveRemoteDir(appId) // 读到数据库里的 activeVersion
    if (overlayRoot) {
      const candidate = resolveInsideRoot(overlayRoot, `/${subPath}`)
      if (candidate) return { file: candidate, isOverlay: true }
    }
  }

  return { file: resolveInsideRoot(baseRoot, pathname), isOverlay: false }
}
```

`/remotes/` 前缀命中就查数据库拿当前版本目录，否则落到打包产物。这样两套文件共用一个 origin，微应用里的相对路径、`import()` 都能正常解析。

`isOverlay` 为真时加 `Cache-Control: no-cache`，因为升级后目录内容变了但 URL 可能没变（同版本重装）。

`resolveInsideRoot` 必须做越界检查，否则 `/remotes/x/../../../etc/passwd` 就能读到系统文件：

```ts
const full = join(root, target)
const prefix = root.endsWith(sep) ? root : `${root}${sep}`
if (!full.startsWith(prefix)) return null
```

## 七、宿主上下文的注入

微应用不是独立的 Vue app，它挂载在宿主页面里，没有自己的 `createApp()`。所以宿主的能力传递不能靠模块 import，必须走 `provide/inject`：

```ts
export const REMOTE_HOST_CONTEXT_KEY: InjectionKey<RemoteHostContext> = Symbol.for(
  '@kiriyama-agent/remote-sdk/host-context'
)

export function provideRemoteHost(context: RemoteHostContext): void {
  provide(REMOTE_HOST_CONTEXT_KEY, context)
}

export function useRemoteHost(): RemoteHostContext | null {
  return inject(REMOTE_HOST_CONTEXT_KEY, null)
}
```

为什么是 `Symbol.for` 而不是 `Symbol()`：`Symbol()` 在每份模块副本里都是新值，宿主 provide 的 key 和微应用 inject 的 key 不是同一个，`inject` 返回 `null` 且不报错。`Symbol.for` 走全局符号表，跨 chunk 拿到同一个符号。

`RemoteHostProvider` 就是一行 `provideRemoteHost(props.context)` 包了个 `<slot>`。它必须**每个挂载点各包一层**，因为 `provide` 只对后代可见，而且每个微应用的 `appId` 不同：

```vue
<RemoteHostProvider :key="`sidebar:${activeApp}`" :context="activeHostContext">
  <component :is="activeSidebarSlotComponent" />
</RemoteHostProvider>

<RemoteHostProvider v-for="w in topLeftWidgets" :key="w.widgetKey" :context="w.hostContext">
  <component :is="w.component" />
</RemoteHostProvider>
```

`key` 不是多余的。不写的话，切应用时 Vue 会复用组件实例，新侧栏拿到的还是旧应用的 `appId`。

## 八、原生能力的受控通道

`RemoteHostContext.ipc` 是微应用唯一能用原生能力的入口，实现里所有的权限判定都基于**闭包里的 `appId`**：

```ts
function buildIpcBridge(appId: string): RemoteIpcBridge {
  const checkPermission = (permission: RemoteAppPermission) =>
    options.getInstalledApp(appId)?.manifest.permissions.includes(permission) ?? false

  return {
    readPrivateFile: withPermission('storage:private', (relativePath) => {
      const sandbox = join(privateDataRoot, sanitizeSegment(appId))
      const target = resolve(sandbox, relativePath)
      if (!isPathInside(sandbox, target)) throw new Error(`私有存储路径越界：${relativePath}`)
      return readFile(target, 'utf-8')
    }),
    openExternal: withPermission('shell:open-external', async (url) => {
      const parsed = new URL(url)
      if (parsed.protocol !== 'http:' && parsed.protocol !== 'https:') {
        throw new Error('仅允许打开 http/https 外链')
      }
      await shell.openExternal(url)
    }),
  }
}
```

三条约束：

**身份不接受参数**。签名里没有 `appId`，微应用无法伪造别人的身份。

**路径先 `resolve` 再比前缀**。先检查字符串里有没有 `..` 是不可靠的，`a/../../b`、URL 编码、Windows 的反斜杠都能绕过。`resolve()` 规约成绝对路径后再比。

**`openExternal` 必须卡协议**。它能由操作系统执行任意协议，`file://` 打开本地文件，某些自定义协议甚至能拉起远程执行。

主进程侧再判一次，因为宿主 JS 和微应用在同一进程里，第一层不可信：

```ts
ipcMain.handle('agent:remote-apps:read-private', (_event, appId, relativePath) =>
  remoteApps.readPrivateFile(appId, relativePath)
)
```

`remoteApps.readPrivateFile` 内部第一行就是 `requirePermission(appId, 'storage:private')`。

## 九、OTA 与完整性

远程安装多一层 SHA-256：

```ts
const response = await net.fetch(downloadUrl, { signal: AbortSignal.timeout(60_000) })
const buffer = Buffer.from(await response.arrayBuffer())

if (expectedSha256) {
  const actual = createHash('sha256').update(buffer).digest('hex')
  if (actual.toLowerCase() !== expectedSha256.trim().toLowerCase()) {
    return { ok: false, error: `OTA 包 SHA-256 校验失败（期望 ${expectedSha256}，实际 ${actual}）` }
  }
}
```

微应用包是会在宿主里执行的 JS。https 只能保证传输没被改，防不住源站被投毒，**校验和才是唯一能证明「这个包就是作者发布的那版」的手段**。

registry 清单只取四个字段，其余一律丢弃，不让远端数据影响安装逻辑：

```ts
return items.filter(
  (item): item is RemoteAppRegistryItemDto =>
    typeof item?.id === 'string' &&
    typeof item.version === 'string' &&
    typeof item.downloadUrl === 'string'
)
```

## 十、禁用与卸载的边界

```ts
async uninstall(appId: string): Promise<boolean> {
  const existing = findRow(appId)
  if (!existing) return false

  db.delete(remoteApps).where(eq(remoteApps.id, appId)).run()
  await rm(existing.installRoot, { recursive: true, force: true }).catch(() => undefined)
  return true
}
```

先删库记录，再删文件。反过来的话，删文件时如果失败，库里还有一条指向空目录的记录，应用列表里会一直显示一个点开就白屏的图标。

数据库记录删掉后，宿主的 `refresh()` 发现 `nextIds` 里没有它，就会调 `onAppDisposed` 清理注册的远端、插槽、store。这条链路是自动的，因为 `refresh` 每次都是全量对比。

`<userData>/app-data/<appId>/` 这个私有数据目录**不删**。用户卸载再重装，配置和数据应该还在，这是「卸载」和「清除数据」的区别。

## 取舍

这套方案换来的东西很明确：**发布后还能加界面级功能，并且能回滚**。

代价也有几条，得提前认：

**样式要靠宿主生成**。微应用的标记在宿主页面里渲染，它不会把自己的 CSS 带过来，所以每个微应用都要在宿主的 `style.css` 里加一行：

```css
@source "../../remote-Agent/src/**/*.vue";
```

漏了是静默失效：宿主里也有的类还能用，其余的等于没写，界面「半边没样式」，但任何地方都不报错。这是这套方案里最容易踩的坑。

**依赖必须两端对齐**。`vue`、`pinia`、`vue-i18n` 这些要给 `singleton: true`。一旦版本不满足，联邦会静默降级成两份 `vue`，`provide/inject` 整条失效，全局状态改不动但界面不报错。所以不要在 `shared` 里写 `requiredVersion`。

**共享包要审慎**。`@agent/fs` 我们故意**没有**放进 `shared`。它持有 OPFS 单例，一旦宿主也开始用它，必须两端同时登记 `singleton`，否则会各建一个实例、看到两份目录缓存。

**本地服务是个开放面**。它提供 `userData` 下的文件，`Access-Control-Allow-Origin: *` 意味着任何网页都能 `fetch` 走已安装微应用的源码。加一个启动时生成的 token 拼进 `entryPath` 就能堵上，成本很低。

一句话收束：**微应用的产物是模块不是应用，清单是契约不是配置文件，安装是一次事务，加载是运行时注册，能力是闭包里认身份**。这五条立住了，后面加多少微应用都不会走样。
