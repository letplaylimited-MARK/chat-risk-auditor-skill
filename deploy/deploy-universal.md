# 跨平台部署指南

## 部署方式总览

| 平台 | 推荐方式 | 难度 |
|---|---|---|
| CodeBuddy | npx全局安装 | ⭐ |
| ChatGPT | 激活卡片粘贴 | ⭐ |
| Claude | Projects/激活卡片 | ⭐ |
| 通义千问 | 激活卡片粘贴 | ⭐ |
| 文心一言 | 激活卡片粘贴 | ⭐ |
| API调用 | 系统提示词注入 | ⭐⭐ |

---

## 方式一：CodeBuddy 全局安装

```bash
npx skills add [github-username]/chat-risk-auditor-skill --global --yes
```

验证安装：
```bash
npx skills list -g
```

---

## 方式二：激活卡片粘贴（通用）

适用于：ChatGPT、Claude、通义千问、文心一言、讯飞星火等

**步骤：**
1. 复制 `core/activation-card.md` 内容
2. 粘贴到对话开头
3. 发送即可激活

---

## 方式三：系统提示词注入（API）

### Python 示例

```python
import openai

# 读取系统提示词
with open("core/system-prompt-full.md", "r") as f:
    system_prompt = f.read()

response = openai.ChatCompletion.create(
    model="gpt-4",
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": "请审核附件中的Excel文件..."}
    ],
    temperature=0  # 必须为0
)
```

### cURL 示例

```bash
curl https://api.openai.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -d '{
    "model": "gpt-4",
    "temperature": 0,
    "messages": [
      {"role": "system", "content": "'$(cat core/system-prompt-full.md)'"},
      {"role": "user", "content": "请审核附件Excel文件"}
    ]
  }'
```

---

## 方式四：Claude Projects

1. 创建新 Project
2. 添加 `core/system-prompt-full.md` 到 Project
3. 在 Custom Instructions 中引用

---

## 注意事项

1. **温度必须为0**：确保零幻觉
2. **文件格式**：仅支持 .xlsx 格式
3. **文件大小**：建议单文件 < 10MB
4. **批量限制**：建议单次 ≤ 10 份文件
