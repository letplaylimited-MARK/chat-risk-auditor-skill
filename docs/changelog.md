# Changelog

All notable changes to this skill will be documented in this file.

## [2.0.0] - 2025-03-30

### Major Refactor

**架构升级**：
- 引入三层过滤判定流程：关键词命中 → 排除语境 → 语义确认
- 风险模块独立定义，支持单独维护
- 新增排除语境白名单机制

**防污染机制**：
- LINE 排除白名单：line teruk/slow/bad/good/pickup line/neck line
- WA 排除白名单：waalaikum/wa'alaikum
- gen 排除白名单：gen z/ai gen/generation
- 金钱类排除规则：自我陈述/否定语义/成本描述

**判定原则**：
- 有疑即排除：任何存疑的记录，一律不命中
- 宁漏勿错：宁可漏掉可疑记录，绝不误判正常内容
- 语境优先：排除语境 > 命中关键词

**新增内容**：
- 回归样本集定义
- 防污染机制文档
- 后续维护建议

## [1.1.0] - 2025-03-30

### Fixed

- **P0-1**: LINE 关键词改为独立词匹配，不再误判 "online" 等包含 "line" 子串的词
- **P0-2**: 移除 "call me" 作为站外引流关键词，避免误判正常对话
- **P1-1**: topup 关键词需结合上下文判断，不再单独命中索取金钱

### Changed

- 优化风险关键词匹配规则，增加独立词匹配逻辑
- 更新 references/risk-keywords.md 词库说明
- 更新 sub-skills/04-risk-detect.md 检测逻辑

## [1.0.0] - 2025-03-30

### Added

- 初始版本发布
- 批量Excel文件处理能力
- 全Sheet遍历读取
- 四类高风险检测：身份伪装、索取金钱、站外引流、理财引导
- 马来语风险词专项识别（agen/gen）
- Markdown表格输出格式
- 审核评估表自动生成
- 跨平台部署支持
