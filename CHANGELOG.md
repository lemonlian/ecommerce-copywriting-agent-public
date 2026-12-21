# Changelog

格式遵循 [Keep a Changelog 1.1.0](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [SemVer](https://semver.org/)：`版本 — 日期 · 变更摘要`，最新在最上面。

---

## [1.0.0] — 2026-12-21 · 通用版首发

### Added

- 新增配置驱动架构：`config/product-profile.template.json` + `references/onboarding.md`（11 问答生成配置）。
- 新增通用内核 `SKILL.md`、身份卡 `IDENTITY.md`、`README.md`、`LICENSE`、`.gitignore`。
- 新增通用方法论：文案作业手册、事实分级、案例审查、售前售中售后流程、指标价值映射、能力嫁接、来源登记模板。

### Changed

- 从晓莲专属版抽离通用内核：公司架构、机器人能力、版本 4.8-5.1、套餐积分、弹药库飞书 token、指标白皮书、竞品名（晓多/探域）、术语映射、迭代日志版式等**福客专属事实全部移出本仓**，改为配置层字段或留在私有仓。
- 与晓莲专属版 `ecommerce-copywriting-agent-xiaolian` 共用方法论骨架，专属事实由各自 config 提供。
