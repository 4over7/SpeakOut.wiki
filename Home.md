# 子曰 SpeakOut

macOS 离线优先 AI 语音输入系统。

## 功能概览

- **语音输入** — 按住说话或单击切换，支持 8 款离线 ASR 模型
- **闪念笔记** — 独立热键，语音直接保存为 Markdown 笔记
- **Toggle 模式** — 单击开始录音，再次单击结束，适合走动场景
- **AI 润色** — 可选 LLM 后处理（云端 API 或 Ollama 本地）+ 专业词汇注入
- **AI 梳理** — 选中任意文字按快捷键，AI 深度重组逻辑结构、专业化表达
- **[AI 一键调试](AI-Debug)** — 截屏+语音描述 bug，一键发送到 Claude Code / Cursor
- **多语言口译** — 支持 11 种语言输入/输出，智能模式自动翻译
- **云端识别** — 可选阿里云智能语音
- **[LLM 性能对比](LLM-Performance)** — 各服务商延迟实测

## 技术栈

| 组件 | 技术 |
|------|------|
| 框架 | Flutter/Dart |
| 原生层 | Objective-C (CGEventTap + AudioQueue) |
| 离线 ASR | Sherpa-ONNX |
| 云端 ASR | Aliyun NLS |
| LLM | OpenAI 兼容 API / Ollama |
| 后端 | Cloudflare Workers (Hono) |

## Wiki 目录

- [[Architecture|Architecture]] — 架构与数据流
- [[Toggle Mode|Toggle-Mode]] — Toggle 录音模式
- [[Settings Reorganization|Settings-Reorganization]] — 设置页分类重组
- [[Model Import|Model-Import]] — 模型手动导入
- [[ASR Model Comparison|ASR-Model-Comparison]] — 离线 ASR 模型对比与推荐
- [[AI 一键调试|AI-Debug]] — 截屏+语音→AI 编程工具
- [[Version History|Version-History]] — 版本历史
