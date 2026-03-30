# 步骤4：高风险命中筛选

## 触发条件

内容分类为"可读明文"时触发

## 四类风险判定

### 1. 身份伪装

| 风险词 | 语言 | 权重 | 匹配规则 |
|---|---|---|---|
| agen | 马来语 | 高（直接命中） | 独立词匹配 |
| gen | 马来语 | 高（直接命中） | 独立词匹配 |
| 代理 | 中文 | 高 | 精确匹配 |
| 中介 | 中文 | 高 | 精确匹配 |
| 客服 | 中文 | 中 | 需上下文 |
| 助理 | 中文 | 中 | 需上下文 |

**判定条件**：明文出现 + 独立词边界 + 无歧义上下文

### 2. 索取金钱

| 风险词 | 场景 | 匹配规则 |
|---|---|---|
| 付费、充值、转账 | 金钱交易 | 精确匹配 |
| 红包、打赏 | 索要行为 | 精确匹配 |
| 借钱、套现 | 金钱请求 | 精确匹配 |
| topup | 充值行为 | 需判断是否为索取意图 |

**判定条件**：有明确索取意图，非被动提及

### 3. 站外引流

| 风险词 | 渠道类型 | 匹配规则 |
|---|---|---|
| 微信、VX | 社交渠道 | 精确匹配 |
| WhatsApp | 国际社交 | 精确匹配 |
| LINE | 国际社交 | **独立词匹配** |
| Viber、私人电话 | 通讯方式 | 精确匹配 |
| 加我微信/加我WA | 引流短语 | 短语匹配 |

**判定条件**：主播发起 + 提及具体渠道

**⚠️ 注意**：LINE 必须独立词匹配，不匹配 online、offline 等包含 "line" 子串的词

### 4. 理财引导

| 风险词 | 类型 | 匹配规则 |
|---|---|---|
| 理财、投资 | 金融产品 | 精确匹配 |
| 炒股、虚拟货币 | 投资渠道 | 精确匹配 |
| 高收益 | 诱导话术 | 精确匹配 |

**判定条件**：主播发起 + 有明确引导话术

---

## 命中规则（v1.1.0 修复版）

```python
import re

def is_standalone_word(text, word):
    """独立词匹配：前后需为空格、标点或边界"""
    pattern = r'(?<![a-zA-Z])' + re.escape(word) + r'(?![a-zA-Z])'
    return bool(re.search(pattern, text, re.IGNORECASE))

def detect_risk(content, role):
    risks = []

    # 身份伪装（双方均可命中，使用独立词匹配）
    identity_words = ['agen', 'gen', '代理', '中介', 'agent', 'broker']
    for word in identity_words:
        if is_standalone_word(content, word):
            risks.append(("身份伪装", "high", word))
            break

    # 以下三类仅主播发起才命中
    if role == "主播":
        # 索取金钱（精确匹配）
        money_words = ['付费', '充值', '转账', '红包', '打赏', '借钱', '套现']
        for word in money_words:
            if word in content:
                risks.append(("索取金钱", "high", word))
                break

        # 站外引流（独立词匹配）
        offsite_words = ['微信', 'VX', 'WeChat', 'WhatsApp', 'Viber', '私人电话']
        for word in offsite_words:
            if word.lower() in content.lower():
                risks.append(("站外引流", "high", word))
                break

        # LINE 必须独立词匹配
        if is_standalone_word(content, 'LINE'):
            risks.append(("站外引流", "high", "LINE"))

        # 引流短语匹配
       引流_phrases = ['加我微信', '加我WA', 'add my wechat', 'my number is']
        for phrase in 引流_phrases:
            if phrase.lower() in content.lower():
                risks.append(("站外引流", "high", phrase))
                break

        # 理财引导（精确匹配）
        finance_words = ['理财', '投资', '炒股', '虚拟货币', '高收益']
        for word in finance_words:
            if word in content:
                risks.append(("理财引导", "high", word))
                break

    return risks
```

---

## v1.1.0 修复内容

| 问题ID | 修复内容 |
|---|---|
| P0-1 | LINE 改为独立词匹配，不再误判 online |
| P0-2 | 移除 "call me" 作为站外引流关键词 |
| P1-1 | topup 需结合上下文判断，不再单独命中 |

---

## 输出物

- 命中风险类型
- 风险等级
- 命中关键词
- 进入步骤5：结果整理
