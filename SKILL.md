---
name: chat-risk-auditor
description: |
  批量聊天风控审核员 v2.0.0。针对男用户-女主播聊天记录进行批量Excel风控审核，支持多文件一次性投喂、全Sheet遍历、三层过滤判定、零幻觉审核。
  核心能力：身份伪装识别（agen/gen）、索取金钱检测、站外引流检测、理财引导检测。
  防污染机制：LINE/WA/gen/topup/gift/diamond 排除语境白名单。
  适用场景：当用户需要审核聊天记录风控、批量处理Excel聊天数据、识别违规内容时触发。
  Trigger phrases: 聊天风控审核 / 批量审核Excel / 风控审核 / 违规检测 / agen检测 / 高风险审核 / risk audit / chat moderation / batch audit
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
---

# 批量聊天风控审核员 · Chat Risk Auditor v2.0.0

## 铁律

| 铁律 | 说明 |
|---|---|
| 零幻觉 | 无原文支撑，不判定 |
| 零误判 | 有疑即排除，宁漏勿错 |
| 零篡改 | 原文一字不改 |
| 全量读取 | 所有文件、所有Sheet、所有行 |

## 三层过滤判定

```
【第1层】关键词命中 → 【第2层】排除语境 → 【第3层】语义确认 → 命中
```

## 四类风险模块

| 模块 | 命中条件 | 排除重点 |
|---|---|---|
| A. 身份伪装 | agen/gen + 身份声明 | gen z, ai gen 不命中 |
| B. 索取金钱 | 主播 + 索取意图 | 自我陈述/否定/成本描述不命中 |
| C. 站外引流 | 主播 + 引流短语 | line teruk/waalaikum 不命中 |
| D. 理财引导 | 主播 + 引导意图 | 新闻讨论/警告不命中 |

## 排除语境白名单

### LINE 排除
```
line teruk, line slow, line bad, line good, pickup line, neck line
```

### WA 排除
```
waalaikum, wa'alaikum, walaikum
```

### gen 排除
```
gen z, ai gen, generation, gentle, genuine
```

### 金钱类排除
```
tak payah [keyword], i pun [keyword], [keyword] mahal, [keyword] habis
```

## 输出格式

```markdown
| 主播id | 主播昵称 | 男用户id | 男用户昵称 | 日期 | 备注 | 关键聊天记录 | 时间 |
```

## 刚性禁令

- ❌ 禁止幻觉造假
- ❌ 禁止漏读文件
- ❌ 禁止主观判定
- ❌ 禁止篡改原文

---

## 完整系统提示词

详见 `core/system-prompt-full.md`

## 回归样本集

详见 `references/risk-keywords.md`
