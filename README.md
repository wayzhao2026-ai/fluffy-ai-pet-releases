# Fluffy AI Pet（3D 毛绒 AI 桌面宠物）

> 跨平台（**Windows / macOS**）可自定义 3D 毛绒 AI 桌面宠物 —— 支持**万能 Agent 中枢**（Antigravity / `agy acp` / WorkBuddy / DeepSeek Harness / Claude Code / Codex / Gemini CLI）、**全局聊天图片显示与全屏灯箱预览**、**自定义皮肤、名称与人设**、**ChatGPT 风格独立主窗口**、**多大模型流式对话**、**语音输入**与**联网搜索**。

---

## 📦 最新版本下载

请前往本仓库 [**Releases 页面**](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/tag/v1.3.0) 或直接点击下方对应平台链接下载：

| 平台 | 最新版本 | 安装包 | 适用系统 |
| :--- | :--- | :--- | :--- |
| **Windows** | **v1.3.0** | [Fluffy.AI.Pet.Setup.1.3.0.exe](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.3.0/Fluffy.AI.Pet.Setup.1.3.0.exe) | Windows 10 / 11 (x64) |
| **macOS (安装包)** | **v1.3.0** | [Fluffy.AI.Pet-1.3.0-arm64.dmg](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.3.0/Fluffy.AI.Pet-1.3.0-arm64.dmg) | macOS Apple Silicon (M1/M2/M3/M4) |
| **macOS (绿色包)** | **v1.3.0** | [Fluffy.AI.Pet-1.3.0-arm64-mac.zip](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.3.0/Fluffy.AI.Pet-1.3.0-arm64-mac.zip) | macOS Apple Silicon (M1/M2/M3/M4) |

> - **Windows v1.3.0 SHA-256**：`2a698d72afbe83bfce324c7089440b5f45e63064f365fd83784ff43749cadc46`（约 113.2 MB）
> - **macOS DMG v1.3.0 SHA-256**：`e3d8ed99bb90822e30b9875c41e8fa8354749297592ddeae7ac3743ec712a272`（约 122 MB）
> - **macOS ZIP v1.3.0 SHA-256**：`a8289dd6f28f299c3990da8c09c9b2caa71435b1008c9a495b168c577826d2e8`（约 117 MB）
> - **macOS 首次打开必看**：由于未购买 Apple Developer 商业公证证书，从浏览器下载后系统会附加隔离属性（`com.apple.quarantine`），可能提示“无法验证开发者”或“已损坏”。将 `Fluffy AI Pet.app` 拖入「应用程序」后，在终端执行下面这句即可正常打开：
>   ```bash
>   xattr -cr "/Applications/Fluffy AI Pet.app"
>   ```

---

## 🆕 v1.3.0 重磅更新亮点（三轮稳定性大修 + 语音识别重构）

- **语音识别（STT）全面升级与自动回退**：修复切换至 DeepSeek（如 `deepseek-coder`）/ DeepSeek Harness 等非 Gemini 模型后因旧版 `gemini-2.5-flash` 下线导致的 `404` 语音失效问题，默认迁移至 `gemini-3.5-flash-lite`（预设同步支持 `gemini-3.8-flash`），支持 Gemini Flash 候选级联重试及「Gemini → OpenAI → 硅基流动 → 自定义接口」跨服务商自动回退。
- **Windows CLI / Agent 中枢底层深度加固**：重构 `.cmd` 垫片解包（兼容无后缀 `codebuddy` / `dsh` / `agy` 及 `@"%~dp0\node.exe"` 包装脚本）、隔离非 Node 脚本、修复 PowerShell 中文乱码与分片 CLIXML 日志，并解决 `manager.js` / `acpAdapter` / `cliAdapter` / `httpAdapter` 的并发死锁、快速「停止→重发」误杀及并发权限弹窗卡死问题。
- **桌面浮窗与 Studio 对话流零错乱**：同步构建占位气泡彻底消除双助手气泡；支持 `A → B → A` 切回实时流续接与后台报错恢复；强化 `render-message.js` 嵌套图片链接、表格/引用/多级标题块级 Markdown、特殊本地路径与 `file://` 安全校验。
- **历史重磅特性（v1.1.2 – v1.2.1）**：内置万能 Agent 中枢、按会话连续对话记忆与 `agy acp` 历史去重、全局图片显示与全屏灯箱预览，以及 Electron `45.8.2` 彻底根治 Win11 顶部白条与高分屏拖动漂移。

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
- **语音输入**：输入框左侧点击 `🎤` 即可录音并自动转写为文字（支持 Gemini 3.5 / 3.8 多模态、OpenAI Whisper、硅基流动 SenseVoice 等多引擎自动回退）。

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
