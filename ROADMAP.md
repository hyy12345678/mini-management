# Mini Workspace Roadmap

**Authoritative location:** `mini-management/ROADMAP.md`

**最后更新**: 2026-08-05（以两个仓库已提交代码与自动化验证为准；设备手工验收待统一执行）

## 当前结论

- 两个项目已连通为一条可运行的 WebView 渲染链路：WXML/WXSS/页面 JS 经 `mini-compiler` 打包并同步到 Android assets，V8 执行业务逻辑，WebView 负责 HTML、CSS 与增量 patch 渲染。
- 当前实现仍是原型阶段。Phase 1 已基本完成；Phase 2 已具备 VNode、keyed diff、App、runtime-only Component 与最小 WXML 组件标签，slots/template/custom events 仍未实现；Phase 3 已覆盖常用 WXML/WXSS 编译链路，仍待设备 DevTools 验收；Phase 4 未开始；Phase 5 已具备事务化路由、TabBar 路由缓存、storage/request/UI/device/network API。
- `npm run build` 已验证成功：生成 `app-service.js`、`app.css`、`app.json` 和 3 个页面脚本，并同步到 `MiniFramework/app/src/main/assets/app/`。demo 将 index/second 配置为 tab，并以 detail 验证 transient stack。
- `npm test` 目前有 61 项 Node 内置测试，覆盖 WXML/WXSS、bundle、JS runtime，以及基于 jsdom 执行真实 `renderer.html` 的 DOM 回归（HTML、CSS、keyed move、事件与 longtap 取消）；其中 WXML 组件标签还会与真实 framework runtime 一起执行。手工设备验证仍待统一执行。PostCSS WXSS 流水线、受限 `@import` 和 SourceMap 产物已实现，DevTools 映射仍待手工确认。

## 已实现能力

### Phase 1：通信层与 V8 逻辑线程 - 基本完成

- ✅ `V8Engine` 使用 Javet，并在独立 `HandlerThread` 执行 V8 操作。
- ✅ `BridgeMessage` / `MessageBus` 提供 JSON 格式的 request、response、event 分发。
- ✅ Native 侧回调等待表及 10 秒超时处理。
- ✅ JS 侧通过 `__bridgePostMessage__` 发送消息，Native 通过 `__onMessage__` 投递消息。
- ✅ 已注册 `render`、`navigation`、`storage`、`request` 与 `ui` Native handler。

**实际约束**:

- `IJSEngine.callFunction()` 采用异步 post，始终返回 `null`，不能作为同步返回值使用。
- V8 的 `evaluate()` 与 `callFunction()` 仅记录异常，不会向调用方传播失败结果。

### Phase 2：虚拟 DOM 与 WebView 渲染 - 部分完成

- ✅ JS runtime 提供 `h()`、文本 VNode、数组 children 扁平化和 self-closing 标签处理。
- ✅ 已实现 text / props / replace / insert / remove / keyed move 六类 patch。
- ✅ `Page()` 支持 `data`、`setData()`、`getData()` 和 `onLoad` → `onShow` → `onReady` 生命周期；首次渲染为 HTML，后续通过 patch 更新。
- ✅ `WebViewRenderer`、`renderer.html` 和 pull-based 队列已实现，`app.css` 能被注入 renderer 文档。
- ✅ WebView 事件委托支持 `bindtap` / `catchtap` 冒泡与截断，以及 500ms `bindlongtap` / `catchlongtap`；长按后的 click 不会重复派发。
- ✅ VM 回归测试覆盖首次 HTML 渲染、六类 patch、`onLoad` / `onReady` 与 `bindtap` 回传后的 `setData` 更新。
- ✅ `navigateTo` / `navigateBack` 使用 Native 脚本栈与 JS 页面状态栈协作；页面切换执行 `onHide`，返回执行当前页 `onUnload` 并恢复前页数据与 `onShow`。

**尚未完成或需修正**:

- ◐ App 与 runtime-only Component、properties、observers 和组件生命周期已实现；WXML 已支持引用同页 `Component()` token 的最小组件标签、props 和 `wx:key`。slots/template 与自定义事件仍待设计。
- ✅ `getCurrentPages()` 返回当前可见 route/options 栈快照；路由参数、`reLaunch`、缓存式 `switchTab` 与 WebView TabBar shell 已实现。转场动画仍未实现。
- ◐ Diff 在新旧 sibling key 均唯一时使用 keyed move；重复或缺失 key 保持 index diff。
- ✅ `framework.js` 已移除 `render()` 返回 HTML 字符串的 Phase 1 fallback。

### Phase 3：DSL 编译器与工具链 - 最小闭环完成，待收口

- ✅ 页面目录按 `pages/<page>/` 收集，兼容 `<page>.*` 与 `index.*` 两种文件名。
- ✅ 源 `app.json` 支持 `pages` 与 `entryPage`；bundler 使用它决定入口脚本并按配置排序页面。
- ✅ WXML 编译器将单个根节点编译为 `render(data)`，支持简单 `wx:if`、`wx:for`、`wx:key`、单变量/点路径插值和 `bind*` 属性字符串；空/多根模板、未知 `wx:*` 指令和复杂表达式会输出带错误码的诊断。
- ✅ WXSS 编译器完成固定基准的 `rpx -> px` 转换及简单 selector scope 前缀。
- ✅ 每页 WXML render tree 自动包裹 `.page-<name>` scope 节点，保证 WXSS 的后代选择器能命中页面根节点及内部节点。
- ✅ bundler 生成应用级 JS/CSS/JSON 和 `dist/pages/<page>.js`，并把 `render` 注入 `Page({...})`。
- ✅ `app-service.js` 是入口页的唯一业务 bundle，包含 render 与页面逻辑；不再生成、同步或加载未消费的 `app-view.js`。
- ✅ `build`、`sync`、`preview`、`dev` npm scripts 已提供；`build` 已实测可构建和同步。
- ✅ `dev` 基于 `__dirname` 监听 `pages/` 与源 `app.json`，变更后重新构建并同步。
- ✅ `dist/app.json` 写入实际选定的 `entryPage`。
- ✅ render 注入使用 Acorn AST 定位顶层 `Page({ ... })`，保留调用前后的语句，并拒绝语法错误、多个 Page 注册或非对象配置。
- ✅ `npm test` 通过 Node 内置 runner 覆盖 WXML 条件/循环/错误边界/自动 scope wrapper/事件属性、同页 Component token 的 props/key/children 诊断及 runtime 集成、WXSS rpx/scope、bundle manifest/render 注入，以及真实 renderer DOM 的 patch/事件回归。

**P0 - 正确性与可用性**:


**P1 - 工具链完善**:

- ✅ **WXSS 处理链路**：已使用 PostCSS、selector/value AST、autoprefixer、受限 `@import` 和 SourceMap；仍待 Android WebView DevTools 手工确认映射。
- ◐ **扩展自动化测试**：WXML 非法输入/多根节点、复杂 WXSS、runtime patch/事件回传和 WXML Component token 到 runtime 展开已有覆盖；Android 集成覆盖仍待补充。
- ⬜ **端到端热更新验证**：修复 watcher 后，验证源码修改 -> 编译 -> assets 同步 -> Android WebView 刷新的完整路径及延迟。

**P2 - 语言能力**:

- ◐ WXML 已支持 `wx:elif` / `wx:else` 与 AST 白名单内的表达式；template/is/use 与多根节点仍未实现。
- ◐ WXSS 已支持 `@import`、可靠 scope 与 SourceMap；Android WebView 调试映射仍待手工确认。
- ⬜ 编译错误的源文件、行列号及 Android 日志关联。

### Phase 4：Native 渲染引擎 - 未开始

- ⬜ `IRenderer` 仍只定义 `renderHTML`、`applyPatches`、`applyCSS`，没有 `createNode` / `updateNode` / `removeNode` 等 Native View 抽象。
- ⬜ `MiniFramework.init()` 固定创建 `WebViewRenderer`；未发现 `NativeRenderer`、Yoga 或 Native 组件映射。
- ⬜ 仍需实现 Native 事件标准化、冒泡/catch 语义、页面级 renderer 选择与批量 UI 更新。

### Phase 5：API 与稳定性 - 基础模块已实现

- ✅ `mini.callAPI('navigation', 'navigateTo', { page })` 与 `navigateBack` 可由 `NavigationHandler` 处理；Native 最多维护 10 个已推入页面并在返回时恢复前页状态。
- ✅ `reLaunch`、参数传递与 `switchTab` 已实现；`switchTab` 按 TabBar 配置校验、缓存已访问 tab、丢弃 detail 栈，并在同 tab 选择时保持无副作用。
- ✅ 已建立统一 Promise API module 契约；已实现 storage、request、Toast 与 loading UI API。
- ✅ 已实现 `mini.device.getSystemInfo()` / `getScreenInfo()`、`mini.network.getStatus()` / 状态订阅，以及 `mini.router.getTabBar()`、`isTabPage()`、`switchTab()`；WebView TabBar shell 根据 manifest 渲染，Native TabBar 仍未实现。
- ⬜ 尚无 V8 API 权限白名单或对 `eval` / `Function` / `Proxy` 的沙箱限制。
- ⬜ 尚无启动、内存、FPS、长列表或 Monkey 稳定性验证。

## Codex 交接计划（按依赖顺序执行）

### 工作规则与基线

- 两个独立 Git 仓库：`mini-compiler/` 与 `MiniFramework/`。不要在工作区根目录执行 Git 命令；每项跨仓库工作应产生两个清晰、可独立回滚的提交。
- 先在 `mini-compiler/` 执行 `npm test`，再执行 `npm run build`。后者会同步 assets 到 `MiniFramework/app/src/main/assets/app/`。
- Android 代码改动至少执行 `cd MiniFramework && ./gradlew :app:compileDebugJavaWithJavac`；改 renderer/assets 或准备模拟器验证时执行 `./gradlew :app:assembleDebug`。
- 当前 `npm test` 从 `mini-compiler/package.json` 显式运行 compiler tests、`test/renderer-dom.test.js`、`MiniFramework/framework/test/runtime.test.js` 和 `renderer-contract.test.js`。新增测试应继续保持这一入口可用。
- 页面首页含 `Event check` 手工验证区，用于验证 `bindtap` / `catchtap` / `bindlongtap`。在事件协议稳定前不要删除；稳定后可以移至专门的 demo 页面。

### Milestone 0：回归与可观测性收口（先做，P0）

**目标**：让失败能明确定位到 compiler、V8 runtime、renderer shell 或 Android bridge，而不是只表现为白屏。

- ✅ 已将 renderer 静态契约测试升级为可执行 DOM 测试。
	- `mini-compiler/test/renderer-dom.test.js` 通过 jsdom 加载真实 `renderer.html` 并 mock `__rendererBridge__`。
	- 已断言：初始 HTML、CSS 注入、props 更新、insert/remove/replace/text/keyed move 六类 patch、dataset、`bindtap` 冒泡、`catchtap` / `catchlongtap` 截断，以及长按后 click 抑制。
	- 原有 `renderer-contract.test.js` 仍保留为内联脚本解析与关键 shell 约束的轻量冒烟检查。

- ✅ 已为 V8 evaluate 与 renderer JS 错误建立最小诊断面。
	- `V8Engine.evaluate()` 记录 source、字符数、异常类型及 Javet 可提供的行列；不再打印业务 bundle 内容。
	- `WebViewRenderer` 已通过 `WebChromeClient.onConsoleMessage` 将 renderer console 的级别、source、行号输出到 Logcat。
	- 已验证：Node 21/21、`npm run build` 与 `:app:compileDebugJavaWithJavac`。仍待模拟器故意注入错误，手工确认 Logcat 定位信息。

- ⬜ 完成模拟器回归清单并记录结果。
	- 首页：首屏、列表点击、Add Item、样式 scope。
	- 路由：index -> second -> back，确认首页 data 保留与生命周期顺序。
	- 事件：Event check 中 child -> parent、catch child、longtap 且无复制菜单/重复 tap。
	- 产物：debug APK、设备型号/API level、结果和已知问题记录在本文件或 `MiniFramework/README.md`。

### Milestone 1：WXSS 编译器现代化（P0，Phase 3 收口）

**目标**：替换 `scripts/wxss-compiler.js` 的正则 scope 实现，可靠支持复杂 CSS，并建立可调试的产物链路。

1. ✅ 已建立 PostCSS 基础流水线。
	 - 依赖：`postcss`、`postcss-selector-parser`、`postcss-value-parser`、`autoprefixer`；压缩插件 `cssnano` 仅用于生产模式，不应破坏开发调试。
	 - 保持 `compileWxss(wxssContent, scope)` 同步调用契约，已移除正则实现，不存在并行 compiler。
	 - `rpx` 已通过 value AST 仅转换数值 dimension；负数和小数已覆盖，字符串和 URL 不会被修改。

2. ✅ 已用 selector AST 实现页面 scope。
	 - 普通 selector 前置 `.page-<name>`；逗号列表中的每一个 selector 独立处理，覆盖组合器、属性选择器、伪类/伪元素与 `:is()`。
	 - `html`、`body` 和 `:root` 直接替换为页面 scope；`@keyframes` 内的 `from` / `to` selector 不会被前缀化，`@font-face` 不含 selector 不会被改写。
	 - CSS nesting 尚未引入对应 PostCSS plugin，因此 `&` 不是当前支持的 WXSS 语法。

3. ✅ 已支持受限 `@import`。
	 - 仅允许当前 page 目录及其子目录中的相对 `.wxss`；已拒绝越界、绝对路径、远程 URL、缺失文件和非 `.wxss` 导入。
	 - 已检测循环依赖，并在 `WXSS003` 中输出完整导入链。
	 - bundler 已传递当前 WXSS 文件路径；dev watcher 监听整个 `pages/` 目录，修改被导入文件会触发重建。

4. ◐ 已添加 SourceMap 与同步规则，待 WebView DevTools 手工确认。
	 - `app.css` 已输出 `app.css.map`，并使用 `file:///android_asset/app/app.css.map` 注释，规避内联 style 相对 `renderer.html` 解析 sourceMappingURL 的问题；sync 会将 map 同步到 Android assets。
	 - map 的 `file` 为 `app.css`，`sources` 已回指 `../pages/<page>/index.wxss` 等相对路径，且包含 `sourcesContent` 与 mappings。仍需在 Android WebView DevTools 中确认实际断点映射。

5. ◐ 已扩展 WXSS 测试，待 DevTools 与模拟器手工验证。
	 - 已覆盖：rpx、负数/小数、复合/逗号 selector、`:is()`、`@media`、`@keyframes`、字符串、URL、页内 import、越界与循环 import、app CSS map 产物、sourceMappingURL 与 source content。
	 - 已验收：`npm test` 23/23、`npm run build` 与 `:app:assembleDebug` 通过；模拟器样式回归与 WebView DevTools SourceMap 映射仍待本轮手工确认。

### Milestone 2：路由契约完整化（P0，Phase 2/5）

**目标**：将当前“Native 脚本栈 + JS 保存页面对象”的原型收敛为可预测的页面栈 API。

1. ✅ 已修正栈模型、上限语义、root route 与 evaluate 失败原子性。
	 - 总页面数上限定义为 10 且包含入口页；纯 Java `NavigationStack` 统一处理 push 上限、delta 原子 pop 与 reLaunch reset，空栈不能 `navigateBack`。
	 - `navigateTo` / `reLaunch` 使用 prepare → evaluate + Page 注册断言 → commit/abort：目标脚本成功且恰好注册一个 `Page` 后才改变 Native/JS 栈；页面脚本顶层语法/运行错误或缺失 `Page` 会保留旧页与生命周期。导航事务执行中拒绝重叠请求。
	 - 入口通过 `loadAppFromAsset(app.json, app-service.js)` 按 manifest `entryPage` 事务加载，`getCurrentPages()` 从首次渲染起即可返回非空 root route，并继续只暴露 route/options 快照。

2. ✅ 已增加 route/options 生命周期参数与统一 JS API。
	 - Native push lifecycle 已携带由 asset path 规范化的 route 与复制后的 options；JS 目标页 `onLoad(options)` 会收到独立 options 副本，页面栈恢复后仍保留 data。
	- ✅ JS 侧已提供 `mini.router.navigateTo({ url })`、`navigateBack({ delta })` 与 `reLaunch({ url })`。`url` 仅接受相对页面路由，query 会 decode 为字符串 options，并映射到已同步的页面 asset；旧 `mini.callAPI('navigation', ...)` 仍保留作底层 bridge 兼容。
	 - `navigateBack({ delta })` 已支持正整数 delta：Native 在栈深不足时不改变状态，JS 对中间页逐层执行 `onUnload`，仅对最终恢复页执行 `onShow` 与重绘。
	 - `onShow` 不重复 `onLoad`、`onUnload` 一次性调用、三层栈返回两层和 evaluate abort 已有 VM 回归。

3. ✅ 已增加 `reLaunch`、缓存式 `switchTab` 与 WebView TabBar shell。
	 - `reLaunch({ page, options })` 在目标 script 可读取后才清空 Native 栈；JS 依次对当前页和旧栈执行 `onUnload`，再初始化目标页并将 options 传给 `onLoad`。
	 - VM 回归已覆盖旧栈清空、unload 顺序、replacement route/options 与最终单页 stack。
	 - 编译器会校验并透传可选 `app.json.tabBar`：`list` 必须引用唯一的已声明页面，生成 manifest 保留标准颜色、位置与图标字段；Android 在 entry 事务前投递配置，runtime 可通过 `mini.router.getTabBar()` 读取不可变快照。
	 - ✅ `MiniFramework/docs/tabbar-router-contract.md` 定义并已落实 tab 页面缓存、detail 栈清理、生命周期、`getCurrentPages()` 可见性和事务失败回滚。`mini.router.switchTab({ url })` 拒绝 query 和非 tab 路由；首次目标使用导航事务，缓存目标恢复已有 Page/Component/data，同 tab 为成功 no-op。
	 - Android 同时维护私有 tab 路由表与已激活 tab 集合，桥接层对畸形 query-free 路由返回 `-400`、非 tab 返回 `-404`。runtime 会将选中 tab 页包裹为 WebView TabBar shell，并消费 manifest 的 `text`、`color`、`selectedColor`、`backgroundColor` 与 `position`；Native TabBar 仍待后续独立实现。

4. ◐ 自动化已覆盖栈规则、Tab 缓存、入口 route 与 evaluate abort，仍待设备验收。
	 - VM 测试已覆盖事务 commit/abort、脚本未注册 `Page`、push/pop delta、reLaunch、`switchTab` 首次/缓存/no-op、TabBar shell 渲染与点击、参数、生命周期顺序与 `getCurrentPages` 快照；资源缺失由 Native 读取失败路径拒绝。
	 - Java 层已抽出纯 `NavigationStack` 与 `TabRouteRegistry`，覆盖入口页计数、10 页上限、非法 delta 不部分变更、reLaunch reset 和 Tab 路径规范化。
	 - 模拟器验证三层页面、返回两次、reLaunch 后返回失败，以及参数展示。

### Milestone 3：WXML 语义扩展（P1，Phase 3）

**目标**：扩展开发常用能力，但不通过 `eval` 或不受控字符串拼接引入执行风险。

- ✅ 已实现 `wx:elif` / `wx:else`。
	- 按同级节点链处理，空白文本不会中断链；孤立、顺序错误或根节点 `elif/else` 会报 `WXML003`。
	- 输出单个 if/else-if/else 表达式树；已验证 elif/else 实际 render 分支。事件与循环组合仍需在后续 WXML 扩展中增加专门回归。

- ✅ 已实现 `wx:for-item`、`wx:for-index` 与 `wx:key` keyed reconciliation。
	- 支持自定义 item/index 标识符，非法标识符报 `WXML003`；默认 `item` / `idx` 行为保持兼容。
	- `wx:key` 会进入 VNode 并在旧/新 sibling key 唯一时触发 keyed reorder；复杂 key 表达式仍由受限简单路径规则拒绝，无 key 或重复 key 会降级到 index diff。

- ✅ 已实现受限表达式语法。
	- 使用 Acorn 解析并基于白名单 AST 重新生成表达式，不会将 `{{ expression }}` 原样写入 V8。
	- 已支持路径、字面量、`!`/正负号、算术/比较/逻辑运算及三元表达式；函数调用、赋值、计算属性和 `__proto__` / `constructor` / `prototype` 会以 `WXML004` 拒绝。
	- 已有正向 render 与拒绝用例测试；bundler 会将 WXML001-WXML005 诊断标为相对 `.wxml` 路径和精确行列。

- ◐ WXML 组件标签已支持 `component:<kebab-name>` 到同页 PascalCase token 的映射、props 与 `wx:key`；children 会以 `WXML005` 拒绝，避免静默丢弃。
- ⬜ slots、template/is/use 与自定义事件需在组件作用域/事件契约明确后实现；不要在没有这些模型时实现模板复用。

### Milestone 4：Renderer/Runtime 稳定性（P1，Phase 2）

- ✅ 已移除 HTML string fallback。
	- 正式 compiler/app bundle 均生成 VNode；runtime 对缺失 render 或非 VNode 返回值记录错误且不更新 renderer，不再以临时 HTML 掩盖业务错误。
	- 旧 `assets/pages` demo 文件未由当前 MainActivity 的 `app/` bundle 链路加载，因此不影响正式运行路径。

- ✅ 已支持 `setData` 点路径更新与同 turn render 批处理。
	- 支持嵌套对象和已有数组元素的点路径更新；缺失/null 中间对象会创建普通对象，不兼容标量、非法数组路径与 `__proto__` / `constructor` / `prototype` 路径会被忽略并记录 warning。
	- 同一次 `setData` 的多个 key 及同一 JavaScript turn 内的多次 `setData` 都合并为一次 render/bridge patch；页面切换前排队的旧页 render 会安全丢弃。

- ✅ keyed diff 已作为独立重构完成。
	- 新增 `PATCH_MOVE`；当旧/新同级 children 都具有唯一 `key` 时，runtime 按 key 生成 insert/move/remove，并在结构变更后对复用节点递归 diff。无 key、重复 key 或混合 key 列表保持原有 index diff。
	- Node/jsdom 回归覆盖列表头插、重排、删除、正反方向 move，以及 move 后事件 handler 与 `data-v-*` 对应正确；无需整树 replace。

- ◐ 事件对象与可访问性。
	- renderer event payload 已提供 `target` 与 `currentTarget`（各自含 `id`、`tagName`、`dataset`）；为兼容现有 handler，顶层 `dataset` 仍表示 `currentTarget.dataset`。`detail` 暂为空对象，`timeStamp` 为毫秒 epoch。
	- pointer 移动任一轴达到 10px 会取消 pending longtap，Node/jsdom 已覆盖；仍需评估 pointer/touch 与 click 的重复、button 默认行为，并补真实 WebView 测试。

### Milestone 5：Component/App 模型与平台 API（P2，Phase 2/5）

- ✅ 已完成 App/Component 模型设计文档：`MiniFramework/docs/component-app-model.md`。
	- 明确 App 单例、组件实例边界、properties/data/methods/observers、生命周期、事件传播、slot/template 延后条件，以及从 runtime-only Component 到 WXML 组件标签的五步实现顺序。
- ✅ 已实现最小 App 与 runtime-only Component。
	- `App()` 仅可注册一次，`getApp()` 暴露 `globalData`；首次 entry Page 依次触发 `App.onLaunch`、Page 生命周期、首屏 render、`App.onShow`，页面 reLaunch 不会重复触发 App show。
	- `Component()` 返回供 `h(Token, props)` 使用的 token；实例支持只读 typed properties、property/multi-property observers、隔离 data、内部 setData、created/attached/ready/detached、keyed reorder 复用，以及绑定到 component methods 的 delegated event。组件展开为标准 VNode，不改变 renderer patch/event 协议。
	- WXML 已可将 `component:<kebab-name>` 编译为同页 `Component()` token，并传递 props/`wx:key`；children、slots/template 与自定义 `triggerEvent` 仍待专门的事件契约设计。
	- Android `Activity.onResume/onPause` 现会转发为 App host show/hide 生命周期；entry 的初始 show 与重复宿主回调会去重。
- ◐ 已建立 API 模块契约与 storage v1。
	- `MiniFramework/docs/api-module-contract.md` 定义 request/response Promise 规则、错误码与 JSON 边界；`mini.storage` 支持 `get/set/remove/clear`，Android 端使用私有 SharedPreferences，VM 覆盖 resolve/reject bridge contract。
	- `mini.request(options)` 已支持 http/https、10s 默认/60s 上限 timeout、JSON body/response、`abort()` 取消与 `-499` 错误；连接/读取超时稳定返回 `-408`，Android handler 使用后台 executor，framework destroy 会取消未完成任务。
	- `mini.ui.showToast({ title, duration })`、`hideToast()`、`showLoading({ title })` 与 `hideLoading()` 已实现；Toast 在 Android 主线程显示，重复显示会替换当前 Toast，duration 采用 Android short/long 映射。Loading 使用 framework 容器上的单一覆盖层，重复调用会更新文案。
	- `mini.device.getSystemInfo()` 与 `getScreenInfo()` 已实现，无需权限，分别返回 Android/应用版本及屏幕尺寸、density、字体缩放等公开信息；不包含标识符、位置、已安装应用或网络状态。
	- `mini.network.getStatus()` 与状态变化订阅已实现，使用普通 `ACCESS_NETWORK_STATE` 权限；联网状态表示 Android 的 Internet capability，不保证远端可达。
	- 后续优先顺序：完整 router -> 更细的 device/network 能力。每个 API 先有 bridge contract 测试，再接 Android 实现。

### Milestone 6：Native Renderer 前置设计（后置，不要提前实现）

- ⬜ 只有 Milestone 1-4 稳定后才扩展 `IRenderer`。
- ⬜ 先写 renderer-neutral patch/IR 协议：节点 identity、create/update/insert/move/remove、style、事件、批处理边界、错误回退。
- ⬜ 做一个静态 NativeRenderer spike：仅 `view` / `text`、无 Yoga、无列表，和 WebView 对比同一 VNode 的树与事件 payload。
- ⬜ Yoga、图片加载、scroll-view 虚拟化、混合渲染在 IR 协议与 Android 性能基准确定后分项实施；不要把 WebView HTML API 直接搬到 Native View。

### 建议执行批次

1. **批次 A（可靠性）**：Milestone 0 全部 + Milestone 1 的 PostCSS/rpx/scope 基础与测试。
2. **批次 B（工具链可用）**：Milestone 1 的 import/SourceMap + WXML `elif/else` 与 `for-item/index`。
3. **批次 C（业务闭环）**：Milestone 2 路由契约、参数、reLaunch、栈/生命周期测试。
4. **批次 D（运行时质量）**：Milestone 4 的 setData、renderer DOM 回归、keyed diff 设计/实现。
5. **批次 E（扩展能力）**：Component/App 模型与最小 storage/request API；Native Renderer 仅做设计与 spike。

每个批次结束时必须：更新 README/TodoList、通过 `npm test` / `npm run build`、执行相应 Gradle 编译，并在模拟器完成该批次手工验收后再提交和推送。

## 当前验收基线

- 可重复运行：在 `mini-compiler/` 下执行 `npm run build`。
- 已验证产物：3 个应用级文件 + 3 个页面脚本同步至 Android assets。
- 已验证测试：`npm test` 61/61 通过（编译器 + framework runtime + renderer 静态契约 + jsdom DOM 回归，覆盖 HTML/CSS、六类 patch、keyed move、冒泡/catch、dataset、longtap click 抑制、复杂 WXSS scope 与受限 import、WXML 组件标签 token/props/key/children 诊断及其 runtime 集成、storage/request/UI/device/network/router bridge、tabBar manifest/runtime config、TabBar shell 渲染/点击、`switchTab` 缓存/无副作用切换、App host lifecycle）。
- 已验证 Android 构建：使用 Zulu 17 执行 `./gradlew :framework:testDebugUnitTest :app:assembleDebug` 通过。
- 尚未验证：debug APK 安装、设备或模拟器的错误日志定位、热更新、性能指标和多页面返回流程。