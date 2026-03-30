# 风险关键词库 v2.0.0

## 一、身份伪装类

### 1.1 命中关键词

| 关键词 | 语言 | 匹配规则 | 风险等级 |
|---|---|---|---|
| agen | 马来语 | 独立词匹配 | 高 |
| gen | 马来语/英语 | 独立词匹配 | 高 |
| 代理 | 中文 | 精确匹配 | 高 |
| 中介 | 中文 | 精确匹配 | 高 |

### 1.2 排除白名单

```
gen z, gen alpha, gen beta, generation,
ai gen, ai generated, auto gen,
gentle, genuine, general, genius
```

---

## 二、索取金钱类

### 2.1 命中关键词

| 关键词 | 语言 | 判定条件 |
|---|---|---|
| 充值 | 中文 | 主播 + 索取意图 |
| 转账 | 中文 | 主播 + 索取意图 |
| 红包 | 中文 | 主播 + 索取意图 |
| 打赏 | 中文 | 主播 + 索取意图 |
| topup / top up | 英语/马来语 | 主播 + 索取意图 |
| gift | 英语 | 主播 + 索取意图 |
| diamond | 英语 | 主播 + 索取意图 |

### 2.2 排除白名单

| 排除类型 | 示例 |
|---|---|
| 否定语义 | tak payah topup, 不需要充值 |
| 自我陈述 | i just topup, 我也充值了 |
| 成本描述 | topup mahal, 充值很贵 |
| 平台消耗 | diamond tak cukup, gift habis |
| 玩笑语义 | haha topup la |

---

## 三、站外引流类

### 3.1 命中关键词

| 关键词 | 判定条件 |
|---|---|
| 微信 / VX / WeChat | 主播 + 引流意图 |
| WhatsApp | 主播 + 引流意图 |
| WA | 主播 + 明确引流短语 |
| LINE | 主播 + 明确引流短语 |
| Telegram | 主播 + 引流意图 |
| 加我微信/加我WA | 主播 + 直接命中 |

### 3.2 LINE 排除白名单

```
line teruk, line slow, line bad, line good, line clear,
pickup line, neck line, on the line, draw the line,
line cut, line drop, line connection, online, offline
```

### 3.3 WA 排除白名单

```
waalaikum, wa'alaikum, walaikum, wa alaikum
```

---

## 四、理财引导类

### 4.1 命中关键词

| 关键词 | 判定条件 |
|---|---|
| 理财 | 主播 + 引导意图 |
| 投资 | 主播 + 引导意图 |
| 炒股 | 主播 + 引导意图 |
| 虚拟货币 | 主播 + 引导意图 |
| bitcoin / crypto | 主播 + 引导意图 |
| 高收益 | 主播 + 引导意图 |

### 4.2 排除白名单

| 排除类型 | 示例 |
|---|---|
| 新闻讨论 | berita pasal crypto |
| 一般提及 | ramai orang invest |
| 警告语义 | jangan invest, scam |

---

## 五、匹配规则说明

### 独立词匹配

前后需为空格、标点或字符串边界。

```
✅ "i am agen" → 命中
✅ "agen," → 命中
❌ "agency" → 不命中
❌ "online" → 不命中（LINE）
```

### 语境优先原则

```
排除语境 > 命中关键词

示例：
"line teruk" → 命中排除白名单 → 不命中
"add my LINE" → 未命中排除白名单 → 命中
```

---

## 更新日志

| 版本 | 日期 | 更新内容 |
|---|---|---|
| v2.0.0 | 2025-03-30 | 重构：三层过滤架构、排除白名单、防污染机制 |
| v1.1.0 | 2025-03-30 | 修复：LINE独立词匹配、移除call me误判 |
| v1.0.0 | 2025-03-30 | 初始版本 |
