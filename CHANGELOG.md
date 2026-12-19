# Changelog

All notable changes to **Fluffy AI Pet (可自定义 AI 桌面宠物)** are documented in this file.
Versioning follows [Semantic Versioning](https://semver.org/).

## [v1.3.0] - 2026-12-20
### Fixed
- **修复切换至 DeepSeek / 非 Gemini 服务商后语音识别 404 失效问题**：谷歌已对新用户下线旧版 `gemini-2.5-flash` 模型。升级 `runGeminiStt` 与 `streamGeminiNative` 默认/兼容模型至 `gemini-3.5-flash-lite`（同步更新 Gemini 预设含 `gemini-3.8-flash`），新增 Gemini Flash 候选级联回退（`gemini-3.5-flash-lite` → `gemini-3.5-flash` → `gemini-3.8-flash` → `gemini-3-flash-preview`）及跨服务商语音识别自动回退（Gemini → OpenAI → 硅基流动 → 自定义兼容 API），并清洗 JSON 报错正文与 `Error invoking remote method` 提示前缀。
- **彻底解决 Windows CLI 启动注入、乱码与进程死锁问题**：重构 `src/agents/utils.js` `.cmd` shim 解包（兼容无后缀 npm 可执行入口、`nodeArgs` 优化参数、`%~dp0` / quoted PATH 与非 Node 脚本隔离）、强化 `discovery.js` 仅限 PATH 检索与异步探测、`installer.js` PowerShell UTF-8 输出与分片 CLIXML 清理及 `-WorkingDirectory` 支持。
- **完善 Agent 并发互斥与取消稳定性**：重构 `manager.js` `runToken` 隔离机制与跨窗口会话互斥，修复快速停止并重发导致新任务被误杀、UI 卡死及取消竞态；修复 `acpAdapter.js` 在 `session/load` 崩溃时永久挂起、并发权限请求自动允许未同步以及取消缓冲期提前终止进程问题；修复 `cliAdapter.js` `stream-json` `is_error` 静默挂起、同步启动双报错与 `--resume` 误清有效会话 ID 问题；修复 `httpAdapter.js` 大体积 JSON 错误吞吐与数组模板 `cwd` 转义。
- **修复桌面端与 Studio 核心对话体验及渲染细节**：修复 Studio 提交瞬间异步广播导致双助手气泡、A→B→A 切回实时流丢失、跨模式点击停止无效、快速重发报错 `"This operation was aborted"`、后台会话错误丢失、删除会话污染历史记忆与智能滚动卡顿等问题；增强 `render-message.js` 嵌套 Token 展开、带空格点号目录识别、`./C#` 与 `[tag]` 路径解析、`data-src` 属性隔离及完整块级 Markdown（表格/引用/分割线/多级标题/点击链接）。
- **增强系统托盘、语音识别与窗口安全加固**：修复 `mainWindow` 销毁托盘报错与重建、托盘「自定义模型」覆写、开发态开机自启同步、WebP/GIF 皮肤托盘回退、STT 按当前选中服务商优先路由、HTTP 200 JSON 错误拦截、Gemini `/openai` 兼容路由与 `thought` 思考块过滤、`get-app-paths` 打包内置资源/工作目录分离及 `will-navigate` 白名单防护。

## [v1.2.1] - 2026-12-19
### Fixed
- **修复 Windows 下点击 CLI 登录向导弹出「找不到文件 'AI'」报错**：重构 `src/agents/installer.js` Windows 登录启动器，改用隐藏 PowerShell 调用 `Start-Process -FilePath 'powershell.exe'` 并通过 `$Host.UI.RawUI.WindowTitle` 设置窗口标题，彻底消除 `cmd.exe /c start` 引号二次转义导致的参数拆裂问题。
- **强化 `file://` 本地图片安全校验**：`![alt](file:///...)` 语法统一要求匹配常见图片扩展名（拦截 `.exe` 等非图片文件渲染为 `<img>`）。
- **统一桌面气泡跳转参数与 ACP 客户端版本号**：修正悬浮气泡点击图片调用 `openStudio({ tab: 'chat' })` 传参格式，ACP `clientInfo.version` 自动同步 `package.json` 版本。

## [v1.2.0] - 2026-12-19
### Added
- **万能 Agent 中枢（Universal Agent Hub）**：新增模块化 `src/agents/` 架构，内置 `antigravity`、`antigravity-cli`（`agy acp`）、`dsh`、`workbuddy`、`workbuddy-acp`、`claude-code`、`codex`、`gemini-cli`、`custom-acp`、`custom-cli`、`custom-http` 预设；支持本机自动扫描探测、一键安装 CLI 与可见终端登录启动器。
- **连续对话管理**：默认开启连续对话（按会话绑定 `agentSessionIds`），在 Studio 顶部和设置中支持随时关闭（关闭时提示会开启新会话且不保留此前记忆）。
- **全局聊天图片显示与全屏灯箱预览**：新增共享渲染器 `src/shared/render-message.js`，桌面气泡与 Studio 完整对话窗同步支持 Markdown 图片、带扩展名的图片 URL、`data:image/...`、本地 Windows/UNC/POSIX 图片路径、反引号包裹的本地图片路径/链接（如 WorkBuddy 搜索图）、`[描述](图片)`、安全清洗后的 `<img>` 标签与工作区相对路径；CLI/ACP 适配器同步保留原生 `image` / `image_url` 消息块；Studio 支持点击全屏灯箱预览、复制地址与 `Esc` 关闭。

### Fixed
- **修复 Antigravity (`agy acp`) 连续对话重复输出历史答案**：在 `acpAdapter.js` 中增加 `acceptingPromptOutput` 状态门控，`session/load` 恢复历史上下文期间屏蔽回放的 `session/update` 通知，完整保留上下文记忆且每轮仅输出当前新回答。

## [v1.1.2] - 2026-12-19
### Fixed
- **彻底根治 Windows 11 透明窗口失焦顶部白条 Bug**：将 Electron 内核从 `35.7.5` 升级至最新稳定版 **`45.8.2`**，并新增 `page-title-updated` 拦截、`backgroundColor: '#00000000'`、`roundedCorners: false` 与移除 `WS_MINIMIZEBOX / WS_MAXIMIZEBOX`，彻底杜绝切换窗口或失焦时顶部出现半透明蓝白条。
- **修复高分屏（125%/150% DPI）下拖动漂移与卡死问题**：重写拖动机制为 Pointer Events + `setPointerCapture` 指针捕获 + 左键状态防卡死校验 + 主进程 `screen.getCursorScreenPoint()` 绝对坐标 `setBounds` 锚定，快速拖拽或划出窗口边缘均精准跟手、零漂移。

## [v1.1.1] - 2026-12-18
### Added
- **DeepSeek Harness (`dsh`) 会话调用模式**：
  - 在右键菜单、主窗口顶部模式切换胶囊及设置面板新增第三种模式「🐋 DeepSeek Harness 模式」（与普通 AI、Antigravity 三模式一键切换）。
  - 自动注入本机已保存的 `DEEPSEEK_API_KEY`，优先调用全局 `dsh --profile headless`，未全局安装时自动回退 `npx -y @deepseek-ai/dsh --profile headless`，实时展示推理进度并流式输出最终结果。
  - 在主窗口设置面板新增「🐋 DeepSeek Harness (dsh) 会话配置」，支持选择工作目录、自定义命令路径及填写 `--resume` 会话 ID 续接历史会话。

## [v1.1.0] - 2026-12-18
### Added
- **去商标化与品牌重构**：项目更名为 `Fluffy AI Pet`，全面清理第三方品牌标识，支持自动无缝迁移旧版 `duo-gpt-pet` 的本地配置与聊天记录。
- **自定义宠物名称与一键人设模板**：在主窗口设置面板支持随时修改宠物名称（气泡、托盘、右键菜单、主窗口标题实时同步），内置「温柔贴心」「硬核编程」「毒舌搞怪」三套一键人设模板。
- **自定义宠物皮肤引擎**：支持导入 PNG / WebP / GIF / JPG 作为宠物皮肤，支持 7 状态独立换肤、单张待机图全局换肤与一键导入皮肤文件夹，托盘图标和主窗口头像同步更新。
- **博查 AI 搜索（Bocha）等正规搜索 API 集成**：在设置面板新增「🔍 联网搜索引擎」配置，默认支持国内直连的博查 Web Search API（同时兼容 Tavily / Serper / 免费 Bing 兜底），彻底解决免费网页抓取不稳定问题。

## [v1.0.2] - 2026-12-18
### Added
- **多仔主窗口（Duo Studio）**：小气泡右上角新增 `⛶` 完整查看按钮，打开独立主窗口查看完整对话、Markdown 排版与一键复制代码块。
- **ChatGPT 风格历史会话侧边栏**：支持新建、切换、删除历史对话，会话持久化保存在本机用户目录并与桌面浮窗实时同步。
- **集成设置中心**：在主窗口整合服务商/API Key、模型选择、多仔人设、联网搜索、久坐/熬夜关怀提醒、开机自启与默认对话模式。
- **丰富互动动作与粒子特效**：新增拎起惯性摇摆与弹性落地、摸头杀爱心粒子、双击 360° 翻跟头、连戳 5 次暴躁多儿彩蛋、打字偷看、空闲自主微动作、右键「投喂多仔」与「动作表演」菜单、定时关怀提醒。
- **DeepSeek-V4.1 模型预设**：新增 `deepseek-flash`（DeepSeek-V4.1-Flash）与 `deepseek-v4-pro`（DeepSeek-V4-Pro）。
- **Bug 追踪文档**：新增 `BUGS.md` 记录已知问题与优化计划。

### Fixed
- 优化联网搜索逻辑：跳过闲聊/自我能力询问类问题，自动清洗口语前缀后再检索，并约束模型忽略无关结果（详见 `BUGS.md` #BUG-001）。

## [v1.0.1] - 2026-12-18
### Added
- **Windows 独立安装包与双端构建配置**：接入 `electron-builder`（Windows x64 NSIS `.exe` 与 macOS Apple Silicon `arm64` `.dmg`/`.zip`）、应用图标及 GitHub Actions 自动构建工作流。
- **智能网络分流**：国内模型（DeepSeek / Qwen / Kimi / GLM / SiliconFlow）直连不走代理，海外模型（Gemini / OpenAI / Claude / OpenRouter）与语音转写通过 Electron `net.fetch` 自动适配 Windows 系统代理。
- **开机自动启动**：右键菜单与系统托盘新增「开机自动启动」开关。

### Fixed
- 修复 Windows 无边框透明窗口动态缩放时出现原生 `Duo GPT Pet` 白色标题栏的问题。
- 修复 Windows 系统托盘左键单击唤醒/聚焦行为，统一配置文件路径以确保开发版与安装版共享本地配置。

## [v1.0.0] - 2026-12-17
### Added
- 初始版本：基于 Electron 的 3D 毛绒多仔桌面宠物，支持 7 种透明精灵状态、流式多模型对话、语音输入转写、联网搜索与 Antigravity 任务模式。
