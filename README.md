# 批量聊天风控审核员 · Chat Risk Auditor

> 针对男用户-女主播聊天记录的批量风控审核工具

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](./docs/changelog.md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Models](https://img.shields.io/badge/models-GPT%20%7C%20Claude%20%7C%20Qwen%20%7C%20文心-orange.svg)](#兼容模型)

---

## 这是什么？

一个将AI激活为**批量聊天风控审核员**的Skill，核心能力：

| 能力 | 说明 |
|---|---|
| 📊 批量Excel处理 | 多文件一次性投喂，全Sheet遍历 |
| 🔍 高风险聚焦 | 仅输出命中记录，减少噪音 |
| 🌏 马来语识别 | agen/gen专项检测 |
| 📋 结构化输出 | Markdown表格 + 评估表 |
| ✅ 零幻觉约束 | 温度=0，原文照搬 |

---

## 快速开始

### 方式一：CodeBuddy安装（推荐）

```bash
npx skills add [github-username]/chat-risk-auditor-skill --global --yes
```

### 方式二：激活卡片（通用）

复制 `core/activation-card.md` 内容粘贴到任意AI对话开头即可。

---

## 支持检测的风险类型

| 类型 | 触发词 |
|---|---|
| 身份伪装 | agen、gen、代理、中介 |
| 索取金钱 | 充值、转账、红包、打赏 |
| 站外引流 | 微信、WhatsApp、LINE |
| 理财引导 | 理财、投资、虚拟货币 |

---

## 输出示例

```markdown
| 主播id | 主播昵称 | 男用户id | 男用户昵称 | 日期 | 备注 | 关键聊天记录 | 时间 |
|--------|----------|----------|------------|------|------|--------------|------|
| 12345 | 小美 | 67890 | 张三 | 03-15 | [chat_xxx-Sheet1]+身份伪装+agen | "我是agen"（主播） | 2025-03-15 14:30:00 |
```

---

## 兼容模型

| 模型 | 兼容性 |
|---|---|
| GPT-4o / GPT-4 | ✅ 完整支持 |
| Claude 3.5 / 3 | ✅ 完整支持 |
| Qwen / 通义千问 | ✅ 完整支持 |
| 文心一言 | ✅ 完整支持 |
| 讯飞星火 | ✅ 完整支持 |

---

## 文件结构

```
chat-risk-auditor-skill/
├── SKILL.md                    ← CodeBuddy入口
├── core/
│   ├── system-prompt-full.md   ← 完整版系统提示词
│   ├── system-prompt-lite.md   ← 精简版
│   └── activation-card.md      ← 激活卡片
├── sub-skills/                 ← 6个执行步骤
├── deploy/
│   └── deploy-universal.md     ← 跨平台部署指南
├── docs/
│   ├── user-guide.md           ← 用户指南
│   └── design-principles.md    ← 设计原则
└── references/
    └── risk-keywords.md        ← 风险关键词库
```

---

## License

MIT License
