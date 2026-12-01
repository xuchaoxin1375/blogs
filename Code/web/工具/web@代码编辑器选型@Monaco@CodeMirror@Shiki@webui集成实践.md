[toc]

# Web 端代码编辑/阅读组件选型：Monaco、CodeMirror、Shiki 对比与 webui 集成实践

> 结论先行：**给 webui 加"能看代码 + 能改代码"，首选 CodeMirror 6 做编辑器 + Shiki 做只读渲染**；只有当目标真的是"网页版 IDE"（多文件、TS 智能提示、断点调试）时，才值得上 Monaco，或者干脆嵌 code-server。**要"跑起来"是另一件事，交给 playground（LiveCodes 一类），但配置文件管理页不需要它。** Ace 不建议新起项目用。
>
> 本文所有体积数字均为本机实测（2026-12-01），不是文档抄来的估值，测量方法见文末。

------

## 一、先把需求分层：读、写、跑 是三件不同的事

很多"体验差"的 webui，问题不在选错编辑器，而在于把三件事混成一个组件：

| 层 | 典型场景 | 真实需求 | 最优解 |
|---|---|---|---|
| **读** | 看日志、看配置、看提交 diff、教学示例、文档代码块 | 高亮准确、首屏快、能选中复制、能锚定行号 | **静态高亮**（Shiki / Prism），不需要编辑器 |
| **写** | 改配置、写 SQL、调正则、填模板、临时脚本 | 缩进、括号、搜索替换、撤销、语法校验 | **轻量编辑器**（CodeMirror 6） |
| **跑** | 在线试跑、预览效果、跑 Node 脚本 | 沙箱执行、依赖安装、终端 | **LiveCodes / Sandpack / WebContainers**，与编辑器解耦 |

一句话判断标准：**页面上 90% 的时间是在"读"，只有点了"编辑"才进入"写"**。这个比例决定了架构——读路径必须零编辑器成本，写路径才允许加载几百 KB。

把只读展示也做成 Monaco，是 webui 里最常见的性能事故：为了看 20 行配置，用户要多下 1.2MB gzip + 一个 1.5MB 的 worker。

------

## 二、候选方案盘点（2026 年现状）

| 方案 | 当前版本 | 协议 | 定位 | 一句话评价 |
|---|---|---|---|---|
| **CodeMirror 6** | codemirror 6.0.2 / @codemirror/view 6.44 | MIT | 模块化编辑器内核 | 体积可控、移动端原生可用、扩展性最好，是"产品内嵌编辑器"的默认答案 |
| **Monaco Editor** | 0.58.0 | MIT | VS Code 的编辑器内核 | 开箱即用的 IDE 级能力，代价是体积、worker、移动端不支持 |
| **Ace** | ace-builds 1.45.2 | BSD-3 | 老牌浏览器编辑器 | 仍能跑、语言最多，但生态与架构已落后一代，新项目不推荐 |
| **Shiki** | 4.6.0 | MIT | TextMate 语法静态高亮 | 高亮结果与 VS Code 逐字一致，适合构建期/SSR 生成，零运行时 |
| **Prism / highlight.js** | 1.30.0 / 11.12.0 | MIT | 正则式高亮 | 极轻（核心 10KB 级），复杂嵌套语法会飘，够用就好 |
| **react-simple-code-editor** | 最新 | MIT | textarea + 高亮层叠 | 11KB 级"能改的高亮块"，不做 IDE 幻想时非常好用 |

三个必须知道的现状（会影响选型，不是八卦）：

1. **Monaco 官方明确不支持移动端浏览器**。README 的 FAQ 原文是 "Is the editor supported in mobile browsers? **No.**" 触摸选择、软键盘、滚动都会出问题。你的 webui 只要有人用手机打开，这条就是硬约束。
2. **Monaco 的 AMD 分发已废弃，只剩 ESM**；同时官方在 2025-10 起往仓库里塞了自己的 `monaco-lsp-client`。也就是说 Monaco 正在向"现代打包 + 自带 LSP 客户端"收敛，但历史包袱（worker、CSS、字体）还在。
3. **CodeMirror 6 在 2025-08 发布了官方 `@codemirror/lsp-client`**。以前"要 LSP 就得上 Monaco"的理由已经不成立了，CM6 现在可以接真正的语言服务器。

------

## 三、体积实测：这是选型的硬分水岭

测量方法：esbuild `--bundle --minify --format=esm --target=es2022` 单入口打包，gzip level 9 / brotli 默认。**未做 vendor 拆分和共享 chunk**，所以是"最坏情况"的单包体积；实际线上首屏通常更小，但相对差距是可信的。

| 方案（单入口） | raw | gzip | brotli | 备注 |
|---|---|---|---|---|
| Prism core + JS | 24 KB | **8 KB** | 7 KB | 只读高亮，最轻 |
| highlight.js core + JS | 27 KB | **11 KB** | 10 KB | 只读高亮，自动语言检测方便 |
| react-simple-code-editor + Prism | 33 KB | **11 KB** | — | 可编辑，但无行号/无折叠 |
| Shiki 精细包（1 语言 + 1 主题 + JS 引擎） | 345 KB | **72 KB** | 61 KB | 只读，可再降（构建期生成则 0） |
| CodeMirror 6 极简（行号 + JS 语言） | 365 KB | **125 KB** | 106 KB | 能编辑的最小可用集 |
| CodeMirror 6 `basicSetup` + JS | 495 KB | **166 KB** | 140 KB | 搜索/折叠/括号/多选全带 |
| CodeMirror 6 `@codemirror/merge`（diff） | 386 KB | **132 KB** | 112 KB | 双栏合并视图 |
| Ace + JS mode + theme | 495 KB | **139 KB** | 116 KB | 与 CM6 全量相当，但能力更弱 |
| Monaco 核心（`editor.api`，无语言包） | 2744 KB | **708 KB** | 562 KB | 另加 CSS 91 KB |
| Monaco 全量（含 basic-languages） | 4550 KB | **1184 KB** | 916 KB | 另加 CSS 176 KB、字体 154 KB |
| Monaco TS worker（IntelliSense） | 6750 KB | **1490 KB** | — | **独立线程加载，另算** |
| Shiki 全量 bundle | 9510 KB | **1595 KB** | 1090 KB | 千万别这么引 |

换算成用户能感知的量：

- **CodeMirror 6 全功能 ≈ Monaco 核心的 1/4**，≈ Monaco 全量 + TS worker 的 **1/15**。
- Monaco 想要"像 VS Code 那样补全"，真实代价是 **1.18MB + 1.49MB ≈ 2.7MB gzip**。这个量级在弱网/移动网络下是 3~8 秒的空白。
- npm 包层面：`monaco-editor@0.58.0` 解压后 **80 MB / 1913 个文件**，`codemirror@6.0.2` 只有 21 KB（真正的功能在 `@codemirror/*` 子包里，按需装）。前者对 CI 缓存、镜像构建、离线部署都不友好。

------

## 四、能力矩阵

| 维度 | CodeMirror 6 | Monaco | Ace |
|---|---|---|---|
| 移动端 / 触摸 | ✅ 用平台原生选择与编辑 | ❌ 官方不支持 | ⚠️ 勉强 |
| 无障碍 / 屏幕阅读器 | ✅ 官方作为一等目标 | ⚠️ 有指南但体验一般 | ❌ |
| 超大文档（十万行级） | ✅ 视口渲染，官方有百万行 demo | ✅ 很强 | ✅ 强 |
| 语言覆盖 | 20+ 官方 lang 包 + CM5 遗留 mode 复用 | 30+ 主流语言 | 120+ |
| TS/JS 智能提示 | 需自己接 tsserver / LSP | ✅ 内置 ts worker，开箱即用 | ❌ |
| Diff 视图 | `@codemirror/merge`（合并视图/统一视图） | `DiffEditor` 双栏，成熟 | ❌ |
| LSP | ✅ 官方 `@codemirror/lsp-client` | ✅ 官方 `monaco-lsp-client` / 社区 `monaco-languageclient` | ❌ |
| 协作编辑 | ✅ 与 Yjs 生态结合最成熟 | ⚠️ y-monaco 可用但重 | ❌ |
| 主题体系 | 需自己写主题（官方提供 one-dark 等） | ✅ VS Code 主题可直接用 | 主题多但老 |
| 打包友好度 | ✅ 纯 ESM、tree-shakable、无 worker 强依赖 | ⚠️ 需 worker + CSS + 字体配置 | ⚠️ 需按需 require |
| 上手成本 | 中（要理解 extension 组合） | 低（照抄 VS Code） | 低 |

------

## 五、按应用场景做对比（这才是决策依据）

| 场景 | 关键约束 | 推荐组合 | 不推荐 |
|---|---|---|---|
| **A. 文档/博客/教学里的代码块** | 首屏、SEO、高亮准确 | Shiki 构建期生成静态 HTML | 任何编辑器 |
| **B. 日志/配置/审计记录查看** | 大文件、按行锚点、搜索 | Shiki SSR + 前端搜索；超大文件降级纯文本 | Monaco |
| **C. 小片段编辑（SQL、正则、JSON、模板、nginx 配置）** | 轻、快、移动端能用 | CodeMirror 6 + 单语言包 | Monaco、Ace |
| **D. 单文件编辑 + 改动审阅（改完看 diff 再提交）** | diff 体验 | CodeMirror 6 + `@codemirror/merge` | 自己拼 diff 文本 |
| **E. 多文件项目工作台（文件树、跳转、终端）** | 工程级导航 | Monaco + LSP，或直接嵌 code-server / VS Code Server | 用 CM6 手搓文件树 |
| **F. TS/JS 深度补全、类型报错** | 语言服务 | Monaco（内置 ts worker） | CM6（要自己跑 tsserver） |
| **G. AI 补全 / 幽灵文本 / inline diff** | 流式插入、接受/拒绝交互 | 两者都行：CM6 用 Decoration widget + autocomplete，Monaco 有 inline completions API | — |
| **H. 在线试跑 / 实时预览** | 沙箱执行 | LiveCodes（多语言，见第八节）、Sandpack（React 轻量）或 WebContainers（Node 全栈），编辑器用 CM6 即可 | 把运行能力塞进 Monaco |
| **I. 移动端 / 嵌第三方页面 / 低带宽** | 体积与触摸 | CodeMirror 6 | Monaco（官方不支持） |
| **J. 多人实时协作** | CRDT | CM6 + Yjs（`y-codemirror.next`） | 自研 OT |

一个具体的推荐配置（大多数"带代码能力的 webui"都适用）：

```
读：Shiki（构建期或 SSR 输出静态 HTML，0 运行时）
写：CodeMirror 6（按语言动态 import lang 包）
diff：@codemirror/merge（审阅用统一视图，详情用双栏）
补全：@codemirror/autocomplete 起步 → 需要真语义时接 @codemirror/lsp-client
跑：Sandpack / WebContainers（独立 iframe 沙箱）
```

首屏 JS 预算：**页面基础 < 150KB gzip，编辑器 chunk 按需 < 200KB gzip**。这套组合能稳稳达标，Monaco 组合做不到。

------

## 六、集成实践要点（踩过的坑按这个顺序排）

### 1. 编辑器必须懒加载，且与"读"路径完全分离

```js
// 读：服务端/构建期已生成高亮 HTML，前端零依赖
// <div class="shiki" dangerouslySetInnerHTML={{ __html: html }} />

// 写：点了"编辑"才加载
const [{ EditorView, basicSetup }, { javascript }] = await Promise.all([
  import("codemirror"),
  import("@codemirror/lang-javascript"),
]);
new EditorView({ doc, extensions: [basicSetup, javascript()], parent: el });
```

语言包按需 import 是关键：`@codemirror/lang-python`、`lang-sql`、`lang-json` 每个都是独立 chunk（50~100KB 级），一次只加载当前文件需要的那个。

### 2. Monaco 的 worker 是最大的集成成本

- `file://` 打开必定报 "Could not create web worker"，必须走 http(s)。
- Vite 下用 `monaco-editor/esm/vs/editor/editor.worker?worker` 显式注册 `self.MonacoEnvironment.getWorker`；CDN 部署要给 `getWorkerUrl` 指到同源路径。
- 只有真需要 TS 补全时才加载 `ts.worker`（1.49MB gzip），别在首屏引。
- CSS 和 `codicon.ttf` 要单独处理，否则图标全变方块。

### 3. Shiki 只引精细包，别引全量

```js
import { createHighlighterCore } from "shiki/core";
import { createJavaScriptRegexEngine } from "shiki/engine/javascript";

const h = await createHighlighterCore({
  themes: [import("shiki/themes/github-light.mjs")],
  langs: [import("shiki/langs/javascript.mjs")],
  engine: createJavaScriptRegexEngine(),
});
const html = h.codeToHtml(code, { lang: "javascript", theme: "github-light" });
```

全量 `import { codeToHtml } from "shiki"` 会打出 **1.6MB gzip**。更好的做法是构建期跑一遍，把 HTML 直接存进数据库/静态文件——运行时 0 JS。

### 4. LSP 不要在浏览器直连语言服务器

浏览器不能起 TCP，架构必须是：编辑器 ↔ WebSocket ↔ 你的后端 ↔ LSP server（stdio）。鉴权、限流、按文件白名单都放在这一层，否则等于把任意文件读能力开放给前端。

### 5. 安全边界（webui 开放编辑功能最容易被忽略的部分）

- 前端编辑内容**永远不可信**：服务端必须重新校验（语法、路径穿越、注入）。
- 路径参数只接受白名单内的相对路径，禁止 `..`、绝对路径、符号链接逃逸。
- 执行代码一律放 `<iframe sandbox="allow-scripts">`（**不要**同时给 `allow-same-origin`，否则沙箱失效）。
- CSP 里放行 `worker-src blob:` 给编辑器 worker，但不要 `unsafe-eval`（Monaco 某些语言服务需要 eval，需单独评估）。

### 6. 大文件与体验细节

- **阈值策略**：> 1MB 进只读 + 折叠/分页；> 5MB 直接降级纯文本 + 提供下载，别渲染。
- **保存冲突**：带 `etag`/`version` 提交，冲突时给三栏 diff 让用户选，而不是直接覆盖。
- **防丢失**：编辑中定期写 localStorage，刷新可恢复。
- **快捷键冲突**：CM6 的 keymap 要设 `Prec.high`，否则 Ctrl+F / Ctrl+S 被页面抢走。
- **主题**：把设计 token 映射成 CM6 `EditorView.theme`，跟随站点 light/dark，别硬编码 VS Code 配色。
- **中文输入法**：两者对 IME 都处理得不错，但自定义 widget/装饰要避让 composition 事件，否则拼音上屏会跳位。
- **移动端**：CM6 依赖原生选择，记得 `EditorView.lineWrapping` + 软键盘弹出时滚动可视区。

------

## 七、决策清单（30 秒版）

按顺序回答，命中即停：

1. **只需要"看"，不需要改？** → Shiki（构建期）；追求极致小 → Prism/hljs。**不要引入编辑器。**
2. **要在手机上用，或者嵌在别人的页面/小程序 WebView 里？** → CodeMirror 6，排除 Monaco。
3. **需要 TS/JS 类型级补全、多文件跳转、断点调试？** → Monaco + LSP，或者直接嵌 code-server（省下自研文件树/终端的几个月）。
4. **只是单文件改一改，要 diff 审阅？** → CodeMirror 6 + `@codemirror/merge`。
5. **要在线跑起来？** → 编辑器用 CM6，运行交给 LiveCodes（多语言）或 WebContainers（真 Node），两者解耦。
6. **还在用 Ace？** → 新功能别加在 Ace 上，迁移成本比想象低（CM6 的 API 更干净），但存量代码不急着重写。

------

## 八、要"跑起来"：LiveCodes / Sandpack / WebContainers

选型讨论里最容易混淆的，是把"编辑器"和"playground"当成同一类东西。它们解决不同问题：编辑器给你一个可编辑的文本框，playground 给你"编辑器 + 编译器 + 沙箱结果页"的整套应用，通常以 iframe 嵌入。

| | LiveCodes | Sandpack | WebContainers |
|---|---|---|---|
| 定位 | 多语言 playground | React 系沙箱组件（CodeSandbox 打包器） | 浏览器内 Node 运行时 |
| 语言 | 90+，含 Python/Go/PHP/Ruby（WASM 编译） | JS/TS 与前端框架 | 任意 Node 生态，可真 `npm install` |
| 宿主页要求 | 无特殊响应头 | 无 | 必须跨源隔离（`COEP: require-corp` + `COOP: same-origin`）+ HTTPS，全局单实例 |
| 嵌入形态 | iframe + postMessage；有 React/Vue/Svelte/Solid/Web Components SDK | React 组件 | JS API，UI 自建 |
| 协议 | MIT | 见上游 | 见上游，商用条款需自行核对 |
| 自托管 | 静态文件即可，发布包约 60 MB（含全部编译器与编辑器资源） | CDN 拉依赖 | 无服务端 |

LiveCodes 值得单独说，因为它和本文的分层意外地吻合：

- 三种模式对应三层：`readonly`（只读，但仍编译并显示结果）、`mode: "lite"`（CodeJar 轻编辑）、默认（桌面 Monaco / 移动端 CodeMirror 6）
- 它自己也承认 Monaco 不支持移动端，所以移动端自动换 CodeMirror 6，与本文第二节的判断一致
- SDK 加载器只有 5 KB gzip 量级（实测 `livecodes@0.14.1` 的 `livecodes.js` 为 13 KB raw / 5 KB gzip），重的是 iframe 里的应用
- 版本是两条独立的线：SDK（0.14.x）与应用（v49），`appUrl` 与包版本都得 pin，否则上游更新会直接改变行为

WebContainers 的坑要单独标出来：它要求 `COEP: require-corp`，一旦上了这个头，页面里所有第三方资源（CDN 字体、外部图片、分析脚本）都得带 CORP 头，否则直接被拦；而且全局只能有一个实例。这是"能跑 Node"的代价，不是配置能绕过的。

判据：

- 要"改完立刻看到效果"、语言多到自研不划算 → LiveCodes
- 只要 React 预览、UI 要长在自己页面里 → Sandpack
- 要真 `npm install`、构建工具、终端 → WebContainers，先接受跨源隔离

------

## 九、配置文件与脚本文件：这里不该用 playground

这是最容易选错的场景。你给的是"查看/编辑 nginx.conf、docker-compose.yml、.env、部署脚本"，它和 playground 的假设几乎相反：

| 维度 | playground 的假设 | 配置文件场景的真实需求 |
|---|---|---|
| 代码可信度 | 不可信，必须隔离执行 | 可信，是资产本身 |
| 价值来源 | 编译 + 运行结果 | 保存、校验、审计、diff |
| 数据归属 | 留在浏览器 | 必须存回自己的后端 |
| 失败代价 | 沙箱崩了无所谓 | 改错一行可能停服 |

所以判断很干脆：**配置文件与脚本文件的管理页，一个 playground 都不要引入。**

具体理由：

1. **没有"结果面板"可看。** nginx.conf 不能跑，yaml 跑不了，playground 的核心价值直接归零，只剩体积与 iframe 隔离的代价。
2. **存不回你的后端。** LiveCodes 嵌入模式下浏览器存储类功能被禁用，代码要靠 SDK 自己桥出来，再走你自己的保存接口——那还不如直接用 CodeMirror 6 接你的接口。
3. **UI 不归你控制。** iframe 里的东西碰不到，主题能调、布局不能改，和你的设计系统对不上。
4. **安全模型是反的。** playground 花力气把代码关进沙箱；你要的恰恰相反——让可信用户改文件，然后服务端严格校验（语法、路径穿越、注入）、带版本号保存、留审计。这套东西 playground 一样都不提供。

那"脚本文件"要不要能跑？要分两种语义：

- **演示/教学**（给读者看这段 Python 干了什么）→ LiveCodes 合适，在 WASM 里跑，不碰你的服务器。
- **运维/生产**（真要执行部署脚本）→ 浏览器沙箱完全不合适：WASM 环境没有真文件系统、真网络、真权限，跑通不代表能上线。真要跑，得在服务端起一次性容器（只读挂载 + 网络白名单 + 超时回收），那是另一个工程问题，和编辑器选型无关。

正确的组合：

```
查看配置/脚本   →  Shiki（构建期或 SSR）
编辑配置/脚本   →  CodeMirror 6 + 语言包 + 服务端校验 + 版本号保存
看改动          →  @codemirror/merge
真要执行脚本    →  服务端一次性容器（不在浏览器里做）
演示代码效果    →  LiveCodes 嵌入（仅限这类页面）
```

一句话：**playground 解决"跑"，配置文件场景解决"存"。用错工具，两边都做不好。**

------

## 十、验证方式与数据来源

- 体积数据：本机 `node v22.22.2` + `esbuild 0.28.2`，2026-12-01 实测，脚本为单入口 ESM 打包 + gzip/brotli 统计；Monaco worker 单独打包测量。**未含** CDN 缓存收益、gzip 传输开销、vendor 拆分优化，因此绝对值偏保守、相对值可信。
- 版本号：取自 npm registry 实际安装版本（`monaco-editor@0.58.0`、`codemirror@6.0.2`、`shiki@4.6.0`、`ace-builds@1.45.2`、`prismjs@1.30.0`、`highlight.js@11.12.0`）。
- 官方事实来源：
  - CodeMirror 官网特性页（移动端、无障碍、超大文档、MIT）https://codemirror.net/
  - Monaco README（移动端不支持、ESM/AMD、worker、providers）https://github.com/microsoft/monaco-editor
  - `@codemirror/lsp-client` 发布公告 https://discuss.codemirror.net/c/announce/5
  - Shiki 文档与包结构 https://shiki.style/
  - LiveCodes 文档：只读模式 https://livecodes.io/docs/features/read-only、lite 模式 https://livecodes.io/docs/features/lite、编辑器设置 https://livecodes.io/docs/features/editor-settings、嵌入 https://livecodes.io/docs/features/embeds
  - WebContainers 跨源隔离要求 https://webcontainers.io/guides/quickstart
- playground 数据：`livecodes@0.14.1` npm 包实测（`livecodes.js` 13 KB raw / 5 KB gzip，整包 422 KB / 38 文件）；应用版本 v49 与发布包体积取自 GitHub Releases API（2026-05-08，tar.gz 61 MB）。
- 未验证项（写清楚避免误用）：文中未做真实浏览器帧率/输入延迟基准，超大文档表现依据官方声明与社区反馈；协作编辑只做了生态调研，未实测 Yjs 接入；**LiveCodes 嵌入后的首屏实际加载量、移动端交互、Python 等 WASM 语言首次编译耗时均未实测**，Sandpack 与 WebContainers 的体积也未测。

------

## 十一、一句话总结

**"看代码"用 Shiki，"改代码"用 CodeMirror 6，"造 IDE"才用 Monaco，"跑代码"才用 playground。** 先把读和写拆成两条路径，再谈选型——这一步做对了，剩下的体积和体验问题基本自动消失。
