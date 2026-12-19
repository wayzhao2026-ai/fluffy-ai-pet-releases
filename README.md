# Fluffy AI Pet（3D 毛绒 AI 桌面宠物）

> 跨平台（**Windows / macOS**）可自定义 3D 毛绒 AI 桌面宠物 —— 支持**万能 Agent 中枢**（Antigravity / `agy acp` / WorkBuddy / DeepSeek Harness / Claude Code / Codex / Gemini CLI）、**全局聊天图片显示与全屏灯箱预览**、**自定义皮肤、名称与人设**、**ChatGPT 风格独立主窗口**、**多大模型流式对话**、**语音输入**与**联网搜索**。

---

## 📦 最新版本下载

请前往本仓库 [**Releases 页面**](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/tag/v1.2.1) 或直接点击下方对应平台链接下载：

| 平台 | 最新版本 | 安装包 | 适用系统 |
| :--- | :--- | :--- | :--- |
| **Windows** | **v1.2.1** | [Fluffy.AI.Pet.Setup.1.2.1.exe](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.2.1/Fluffy.AI.Pet.Setup.1.2.1.exe) | Windows 10 / 11 (x64) |
| **macOS (安装包)** | v1.1.1 | [Fluffy.AI.Pet-1.1.1-arm64.dmg](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.1.1/Fluffy.AI.Pet-1.1.1-arm64.dmg) | macOS Apple Silicon (M1/M2/M3/M4) |
| **macOS (绿色包)** | v1.1.1 | [Fluffy.AI.Pet-1.1.1-arm64-mac.zip](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.1.1/Fluffy.AI.Pet-1.1.1-arm64-mac.zip) | macOS Apple Silicon (M1/M2/M3/M4) |

> - **Windows v1.2.1 SHA-256**：`9b894b3fe5de38304f818e9c489a60f0bb864d55e2229e2d2725b276f88d4d7f`（约 113 MB）
> - **macOS 首次打开提示**：由于未配置 Apple Developer 商业签名证书，首次打开若系统提示“无法验证开发者”，请右键点击应用图标选择 **「打开」**，或前往 **「系统设置 → 隐私与安全性」** 点击 **「仍要打开」** 即可。

---

## 🆕 v1.2.1 近期更新亮点（含 v1.1.2 & v1.2.0）

- **万能 Agent 中枢**：支持直接连接 Antigravity CLI（`agy acp`）、WorkBuddy / CodeBuddy、DeepSeek Harness（`dsh`）、Claude Code、Codex、Gemini CLI 及自定义 ACP / CLI / HTTP 接口，内置本机扫描、一键安装与一键弹出登录向导（已修复 Windows 下启动登录提示找不到 `'AI'` 的问题）。
- **连续对话与去重**：默认按会话独立绑定记忆，关闭连续对话时自动开启新会话；修复 `agy acp` 恢复历史上下文时重复输出旧回答的问题。
- **全局聊天图片显示与灯箱预览**：桌面气泡与 Studio 对话窗同步支持 Markdown 图片、图片链接、本地图片路径（含反引号包裹的路径如 WorkBuddy 搜索图）、`data:image/` 及原生 `image` 消息块，点击图片可全屏放大预览与复制地址。
- **Windows 11 桌面体验修复**：Electron 升级至 `45.8.2`，彻底消除透明窗口失焦顶部白条与高分屏（125%/150% DPI）拖动漂移。

---

## ✨ 核心功能介绍

### 1. 桌面浮窗 + 独立主窗口双形态
- **置顶透明桌面小宠**：无边框透明悬浮在桌面，空白透明区域自动鼠标穿透，支持高分屏精准跟手拖拽。
- **独立主窗口（Studio）**：点击对话气泡右上角 `⛶` 按钮或图片缩略图可打开 ChatGPT 风格主窗口，支持左侧历史会话管理、完整 Markdown 排版、代码块一键复制、**图片全屏灯箱预览**与一站式设置中心，与桌面浮窗实时同步。

### 2. 丰富互动动作与自主状态
- **7 种基础表情状态**：`idle`（呼吸待机）、`thinking`（思考中）、`happy`（开心庆祝）、`sleep`（无互动 60 秒自动打盹）、`wink`（歪头眨眼）、`silly`（鬼脸吐舌）、`butt`（撅屁股搞怪）。
- **趣味物理与彩蛋**：支持拎起惯性摇摆与弹性落地、摸头爱心粒子特效、双击 360° 翻跟头、连戳 5 次暴躁彩蛋、打字偷看、右键投喂零食与定时久坐/熬夜关怀提醒。

### 3. 自定义皮肤、名称与人设
- **换肤引擎**：支持导入任意 `PNG / WebP / GIF / JPG` 图片作为宠物皮肤（可仅替换 1 张待机图全局生效，或一键导入包含 7 种状态的皮肤文件夹）。
- **个性化配置**：可自由修改宠物名称，并内置「温柔贴心」「硬核编程」「毒舌搞怪」三套一键人设模板（也支持完全自定义 System Prompt）。

### 4. 主流大模型支持 + 联网搜索 + 语音输入
- **多模型接入**：内置 **DeepSeek（含 DeepSeek-V4.1-Flash / V4-Pro）**、**Google Gemini**、**OpenAI**、**Anthropic Claude**、**通义千问 Qwen**、**Moonshot Kimi**、**智谱 GLM**、**OpenRouter**、**硅基流动** 及自定义 OpenAI 兼容接口（国内模型直连，海外接口自动适配系统代理）。
- **联网搜索**：支持配置博查（Bocha）/ Tavily / Serper 搜索 API，并内置免费搜索兜底；自动识别闲聊与需要联网的实时问题。
- **语音输入**：输入框左侧点击 `🎤` 即可录音并自动转写为文字（支持 Gemini 多模态 / OpenAI Whisper）。

### 5. 万能 Agent 中枢（Universal Agent Hub）
在桌面或主窗口顶部胶囊即可一键切换对话目标：
- **💬 普通 AI 对话模式**：日常问答、写作、翻译、多模态交流。
- **🚀 Antigravity CLI (`agy acp`) / IDE**：随时调度本地 Antigravity 执行编码与研发任务，自动恢复历史上下文且仅展示每轮新回复。
- **🤖 WorkBuddy / CodeBuddy**：支持独立 CLI 与 ACP 模式，自动扫描本机安装并原生渲染生成的本地图片。
- **🐋 DeepSeek Harness (`dsh`) / Claude Code / Codex / Gemini CLI**：内置一键安装与登录向导，也支持接入任意自定义 **ACP / CLI / HTTP(SSE)** 智能体。

---

## 🚀 快速上手

1. 安装并启动应用后，**右键点击桌面宠物** → 选择 **「打开主窗口 / 设置」**。
2. 在「设置」面板选择大模型服务商并填入 **API Key**，或前往 **「智能体中枢」** 一键扫描/安装并切换至本机已安装的系统 Agent。
3. 直接在宠物下方或主窗口输入框输入文字，或点击 `🎤` 语音输入即可开始对话！

> 所有 API Key、历史对话与自定义皮肤均保存在你本机的系统用户目录中，安全离线存储。

---

## 特别声明
- **🎨 因本人为多邻国duo仔颜粉，故默认皮肤为duo仔，如不喜欢可在设置中自主更换皮肤和宠物名称，若侵害到您的权益请联系我，我将对其中内容进行删除。**
