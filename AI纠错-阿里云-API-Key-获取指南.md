# 阿里云 API Key 获取指南

本文档介绍如何获取阿里云百炼 (DashScope) 的 API Key，用于启用 SpeakOut 的 AI 智能纠错功能。

## 快速开始

### 1. 注册/登录阿里云

访问 [阿里云官网](https://www.aliyun.com/) 并注册或登录账号。

### 2. 开通百炼服务

1. 访问 [百炼大模型服务平台](https://bailian.console.aliyun.com/)
2. 如果是首次使用，按提示开通服务（免费开通）

### 3. 获取 API Key

1. 进入百炼控制台后，点击右上角头像
2. 选择 **API-KEY 管理**
3. 点击 **创建 API-KEY**
4. 复制生成的 API Key

> ⚠️ **安全提示**：API Key 只会显示一次，请妥善保存。如果丢失需要重新创建。

### 4. 在 SpeakOut 中配置

1. 打开 SpeakOut → **设置** → **General**
2. 找到 **AI Smart Correction (Beta)** 区域
3. 打开 **Enabled** 开关
4. 在 **API Key** 字段粘贴你的 API Key
5. **Base URL** 和 **Model Name** 已预填为阿里云默认值，无需修改

## 默认配置

SpeakOut 已预填以下阿里云配置：

| 配置项 | 默认值 | 说明 |
|-------|--------|------|
| Base URL | `https://dashscope.aliyuncs.com/compatible-mode/v1` | 阿里云百炼 OpenAI 兼容端点 |
| Model Name | `qwen-turbo` | 通义千问 Turbo 版本，性价比最高 |

## 可用模型

可根据需求更换为其他模型：

| 模型名称 | 特点 | 适用场景 |
|---------|------|----------|
| `qwen-turbo` | 速度快，成本低 | 日常纠错（推荐） |
| `qwen-plus` | 更智能，效果更好 | 复杂文本纠错 |
| `qwen-max` | 最强能力 | 专业场景 |

## 费用说明

- 阿里云百炼提供**免费额度**，足够个人日常使用
- 超出免费额度后按量计费，`qwen-turbo` 价格约为 ¥0.0008/千tokens
- 详情参考 [阿里云百炼定价](https://www.aliyun.com/price/detail/dashscope)

## 常见问题

### Q: 提示 API Key 无效？

A: 检查以下几点：

1. API Key 是否完整复制（无多余空格）
2. API Key 是否已过期或被禁用
3. 是否选择了正确的 Base URL

### Q: 可以使用其他 LLM 服务吗？

A: 可以！只要是 OpenAI API 兼容的服务都可以使用，例如：

- OpenAI 官方
- Azure OpenAI
- 其他兼容服务

只需修改 Base URL 和 Model Name 为对应服务的值即可。

---

📖 更多帮助请访问 [阿里云百炼官方文档](https://help.aliyun.com/zh/model-studio/getting-started/first-api-call-to-qwen)
