# Fluffy AI Pet（3D 毛绒 AI 桌面宠物）

> 跨平台（**Windows / macOS**）可自定义 3D 毛绒 AI 桌面宠物 —— 支持**自定义皮肤、名称与人设**、**ChatGPT 风格独立主窗口**、**多大模型流式对话**、**语音输入**、**联网搜索**与 **Antigravity / DeepSeek Harness 智能体会话**。

---

## 📦 最新版本下载（v1.1.1）

请前往本仓库 [**Releases 页面**](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/tag/v1.1.1) 或直接点击下方对应平台链接下载：

| 平台 | 安装包 | 适用系统 |
| :--- | :--- | :--- |
| **Windows** | [Fluffy.AI.Pet.Setup.1.1.1.exe](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.1.1/Fluffy.AI.Pet.Setup.1.1.1.exe) | Windows 10 / 11 (x64) |
| **macOS (安装包)** | [Fluffy.AI.Pet-1.1.1-arm64.dmg](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.1.1/Fluffy.AI.Pet-1.1.1-arm64.dmg) | macOS Apple Silicon (M1/M2/M3/M4) |
| **macOS (绿色包)** | [Fluffy.AI.Pet-1.1.1-arm64-mac.zip](https://github.com/wayzhao2026-ai/fluffy-ai-pet-releases/releases/download/v1.1.1/Fluffy.AI.Pet-1.1.1-arm64-mac.zip) | macOS Apple Silicon (M1/M2/M3/M4) |

> **macOS 首次打开提示**：由于未配置 Apple Developer 商业签名证书，首次打开若系统提示“无法验证开发者”，请右键点击应用图标选择 **「打开」**，或前往 **「系统设置 → 隐私与安全性」** 点击 **「仍要打开」** 即可。

---

## ✨ 核心功能介绍

### 1. 桌面浮窗 + 独立主窗口双形态
- **置顶透明桌面小宠**：无边框透明悬浮在桌面，空白透明区域自动鼠标穿透，不遮挡日常办公操作。
- **独立主窗口（Studio）**：点击对话气泡右上角 `⛶` 按钮可打开 ChatGPT 风格主窗口，支持左侧历史会话管理、完整 Markdown 排版、代码块一键复制与一站式设置中心，与桌面浮窗实时同步。

### 2. 丰富互动动作与自主状态
- **7 种基础表情状态**：`idle`（呼吸待机）、`thinking`（思考中）、`happy`（开心庆祝）、`sleep`（无互动 60 秒自动打盹）、`wink`（歪头眨眼）、`silly`（鬼脸吐舌）、`butt`（撅屁股搞怪）。
- **趣味物理与彩蛋**：支持拎起惯性摇摆与弹性落地、摸头爱心粒子特效、双击 360° 翻跟头、连戳 5 次暴躁彩蛋、打字偷看、右键投喂零食与定时久坐/熬夜关怀提醒。

### 3. 自定义皮肤、名称与人设
- **换肤引擎**：支持导入任意 `PNG / WebP / GIF / JPG` 图片作为宠物皮肤（可仅替换 1 张待机图全局生效，或一键导入包含 7 种状态的皮肤文件夹）。
- **个性化配置**：可自由修改宠物名称，并内置「温柔贴心」「硬核编程」「毒舌搞怪」三套一键人设模板（也支持完全自定义 System Prompt）。

### 4. 主流大模型支持 + 联网搜索 + 语音输入
- **多模型接入**：内置 **DeepSeek（含 DeepSeek-V4.1-Flash / V4-Pro）**、**Google Gemini**、**OpenAI**、**Anthropic Claude**、**通义千问 Qwen**、**Moonshot Kimi**、**智谱 GLM**、**OpenRouter**、**硅基流动** 及自定义 OpenAI 兼容接口。
- **联网搜索**：支持配置博查（Bocha）/ Tavily / Serper 搜索 API，并内置免费搜索兜底；自动识别闲聊与需要联网的实时问题。
- **语音输入**：输入框左侧点击 `🎤` 即可录音并自动转写为文字（支持 Gemini 多模态 / OpenAI Whisper）。

### 5. 三模式右键菜单（含智能体会话）
右键点击桌面宠物即可呼出功能菜单：
- **💬 普通 AI 对话模式**：日常问答、写作、翻译、编程助手。
- **🚀 Antigravity 任务模式**：在本地运行 Antigravity 时，可直接通过桌宠派发后台任务并跟踪执行摘要。
- **🐋 DeepSeek Harness (`dsh`) 模式**：在桌面直接调用本地 `dsh`（或 `npx @deepseek-ai/dsh`）运行无头智能体会话，支持指定工作目录与 `--resume` 续接会话。

---

## 🚀 快速上手

1. 安装并启动应用后，**右键点击桌面宠物** → 选择 **「打开主窗口 / 设置」**。
2. 在设置面板中选择你的大模型服务商并填入 **API Key**，点击保存。
3. 直接在宠物下方输入框输入文字，或点击 `🎤` 语音输入即可开始对话！

> 所有 API Key、历史对话与自定义皮肤均保存在你本机的系统用户目录中，安全离线存储。

---

## 特别声明
- **🎨 因本人为多邻国duo仔颜粉，故默认皮肤为duo仔，如不喜欢可在设置中自主更换皮肤和宠物名称，若侵害到您的权益请联系我，我将对其中内容进行删除。**
