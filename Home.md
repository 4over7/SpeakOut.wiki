# Wiki Documentation Draft

> 请将以下内容分别复制到 GitHub Wiki 的对应页面中。

## 1. Home (首页)

**SpeakOut** 是一个基于 Flutter 构建的 macOS 智能语音助手，集成了阿里云百炼和通义千问大模型，为您提供无缝的语音交互、即时听写和智能对话体验。

### ✨ 核心功能

* **全局快捷键**: 随时随地唤醒（默认 `Option + S` 听写，`Option + D` 对话）。
* **智能对话**: 具备上下文记忆的 AI 助手，支持多轮交互。
* **语音输入**: 极低延迟的语音转文字，支持即时插入到当前光标位置。
* **沉浸式 UI**: 极简悬浮窗设计，支持 Dark Mode，完美融入 macOS 原生体验。

---

## 2. Installation & Setup (安装与设置)

### 下载与安装

1. 前往 [Releases页面](../../releases) 下载最新版本的 `SpeakOut.dmg`。
2. 双击打开 DMG 文件，将 `SpeakOut` 拖入 `Applications` 文件夹。
3. 双击启动应用。

### ⚠️ 关键权限设置 (Permissions)

SpeakOut 依赖 macOS 的**辅助功能API**来监听全局快捷键和模拟键盘输入。
首次运行时，系统可能会弹出权限请求，如果未弹出或快捷键不工作，请手动检查：

1. 打开 **系统设置 (System Settings)** -> **隐私与安全性 (Privacy & Security)**。
2. 点击 **辅助功能 (Accessibility)**。
3. 找到 `SpeakOut` 并确保**开关已启用**。
    * *如果已经启用但快捷键无效，请尝试关闭开关后再重新打开（重置权限）。*

---

## 3. Configuration (配置)

SpeakOut 支持双模型配置（阿里云百炼语音 + 通义千问/ChatGPT）。

### 配置文件位置

配置文件位于您的用户数据目录：
`~/Library/Containers/com.example.speakout/Data/Documents/config.json`
*(或者在应用设置界面直接填写)*

### API Key 获取

* **ASR (语音识别)**: 前往 [阿里云百炼控制台](https://bailian.console.aliyun.com/) 获取 AppKey 和 AccessToken。
* **LLM (大模型)**: 支持兼容 OpenAI 格式的接口（如通义千问、DeepSeek、ChatGPT）。
* **AI 智能纠错**: 📖 详见 [[AI纠错-阿里云-API-Key-获取指南]]

---

## 4. Troubleshooting (常见问题)

### Q: 按下快捷键没有反应？

**A:** 这通常是 macOS 权限被系统回收导致的。
请前往“系统设置 -> 隐私与安全性 -> 辅助功能”，**取消勾选** SpeakOut，等待几秒钟，然后**重新勾选**。重启 App 即可恢复。

### Q: 悬浮窗显示在错误的屏幕上？

**A:** 在 v1.1.0 及以上版本中，我们已经修复了此问题。悬浮窗现在会智能跟随您的鼠标光标位置，在您当前工作的屏幕上弹出。

### Q: 听写模式下文字没有上屏？

**A:** 请确保您的光标位于一个可输入的文本框内（如 Notes, Word, 浏览器地址栏）。SpeakOut 模拟的是键盘粘贴/输入操作。
