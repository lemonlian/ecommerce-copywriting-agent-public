# 电商运营文案 AI 员工（通用版）

> 30 秒讲清楚：这是一个**配置驱动**的电商运营文案技能。装上后你回答 11 个问题，它生成一份产品配置，从此按你的产品背景、指标、竞品和禁说项，产出客户案例、行业方案、卖点、销售话术、迭代日志、培训稿——每个数字都讲证据。不含任何具体产品的专属事实，任何电商团队都能用。

## 它和晓莲专属版是什么关系

同一个能力内核，两种交付形态：

| | 晓莲专属版（Private） | 本通用版（Public） |
|---|---|---|
| 产品背景/能力 | 预设福客产品 | 问答生成配置 |
| 指标数据 | 内置福客指标白皮书 | 你提供资料或标「无」 |
| 竞品/术语/禁说项 | 预设福客口径 | 从你的配置读取 |
| 换产品 | 需改代码 | 重新问答即可 |

专属版 = 通用内核 + 填好的福客配置 + 福客专属资料；通用版 = 通用内核 + 空白配置表 + 问答引导。

## 装好第一步：回答 11 个问题

唤醒「电商文案AI员工」，它分 4 批问你产品身份、背景能力、知识指标、文案边界，生成 `config/product-profile.json`。之后不用再交代背景。

## 安装（macOS / Linux）

```bash
git clone https://github.com/lemonlian/ecommerce-copywriting-agent-public.git
cd ecommerce-copywriting-agent-public
mkdir -p ~/.codex/skills
cp -R . ~/.codex/skills/ecommerce-copywriting-agent
# 重启 Codex，说一句「电商文案AI员工，帮我设置一下」
```

## 日常使用

- 首次设置：「电商文案AI员工，帮我设置一下」
- 写卖点：「电商文案AI员工，把这个功能写成商家能看懂的卖点……」
- 写迭代日志：直接说「写 X 版本迭代日志」（具体版本映射由你的配置决定）
- 换产品：「电商文案AI员工，我要换产品，重新设置」

## 目录说明

| 路径 | 作用 |
|---|---|
| `SKILL.md` | 通用能力内核 + 启动检查 |
| `IDENTITY.md` | 身份卡 |
| `config/product-profile.template.json` | 配置表模板（复制到 `product-profile.json` 填写） |
| `config/product-profile.json` | 你的专属配置（onboarding 生成，含业务口径，默认不入库） |
| `references/onboarding.md` | 首次问答的 11 个问题 |
| `references/copywriting-playbook.md` | 文案作业手册（通用） |
| `references/fact-grading.md` | 事实分级与核验规则 |
| `references/case-review.md` | 案例审查复盘 |
| `references/service-workflow.md` | 售前售中售后流程 |
| `references/metric-mapping.md` | 指标价值映射方法（不含具体指标数据） |
| `references/capability-transfer.md` | 能力嫁接规范 |
| `references/source-register-template.md` | 来源登记模板 |

## 安全与边界

- 配置表只放产品背景、口径、禁说项，**不放任何 API Key / 密码 / 飞书凭证**；知识库访问由使用者用本人有权限的账号自行登录。
- 本通用版不含任何具体产品的内部资料；专属产品的白皮书、弹药库、客户数据请留在私有仓。
- 不虚构客户、数据、ROI、证言；不把规划写成已上线。

## 版本与回退

- 变更见 [CHANGELOG.md](CHANGELOG.md)；`git tag` 看版本，`git checkout <tag>` 回看，`git revert` 撤销提交。
- 本仓以 MIT 协议开源（见 LICENSE）。
