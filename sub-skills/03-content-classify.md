# 步骤3：内容分类与预处理

## 触发条件

读取到聊天内容字段时触发

## 分类逻辑

### 内容类型判定

```python
def classify_content(content):
    if is_media_link(content):  # jpg/aac/m4a
        return "media_link"
    elif is_emoji_only(content):
        return "emoji"
    elif is_greeting(content):
        return "greeting"
    else:
        return "readable_text"
```

### 处理规则

| 类型 | 判定条件 | 处理方式 | 是否判定风险 |
|---|---|---|---|
| 可读明文 | 包含文字内容 | 保留原文，排查风险词 | ✅ 是 |
| 媒体链接 | 含.jpg/.aac/.m4a | 记录链接，不解析 | ❌ 否 |
| 纯表情 | 仅含emoji/表情符号 | 标注"纯表情" | ❌ 否 |
| 日常问候 | 祝福语、寒暄 | 归为无害 | ❌ 否 |

### 语种识别

| 语种 | 关键词示例 | 风险词优先级 |
|---|---|---|
| 中文 | 你好、在吗、转账 | 中 |
| 英文 | hello, hi, pay | 中 |
| 马来语 | agen, gen, wakil | **高** |

---

## 马来语专项处理

**重点检测**：`agen` / `gen`

```python
# 检测逻辑（不区分大小写）
if "agen" in content.lower() or " gen " in content.lower():
    mark_high_risk("身份伪装", "马来语风险词命中")
```

---

## 输出物

- 内容类型标签
- 语种标识
- 进入步骤4：风险检测
