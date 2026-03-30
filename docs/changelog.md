# Changelog

All notable changes to this skill will be documented in this file.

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
