# 提案审核 V0.4
蒸馏算法见 ../../00-runtime/DISTILL.md；人工批准及安全应用见 ../../00-runtime/APPROVE.md。本文件是提案字段与状态的权威定义。
## 文件与模板
每个提案独立文件 P-YYYY-MM-DD-唯一编号.md；同ID的实质内容变更必须增加revision，保留旧版本（Git历史或独立修订文件）。不得覆盖其他提案。
- ID / revision / 创建日期 / 来源IDs与证据 / 根因分类及置信限制
- 适用范围 / 目标文件 / 基线commit / 目标blob SHA
- 现有原文 / 拟修改文本（精确差异） / 理由 / 已有规则比对
- 冲突及反证 / 影响范围 / 风险 / 验收条件 / 撤回方案
- 状态 / 用户批准依据、日期与获批revision / 应用commit / 回读结果
- 旧提案ID（如重开） / 拒绝或延期原因（如适用）
## 状态
pending：待明确审批；approved：指定revision与具体改动已获用户批准；rejected：明确拒绝，保留理由；deferred：延期，待用户或新证据触发；applied：实际改动、审计及回读均完成。要求修改或目标版本变化，回到pending并增加revision。应用阻塞或部分成功保留approved并记录执行状态 blocked/partial，不冒充applied。已应用的修订不可静默覆盖。
批准权限及应用过程统一遵守APPROVE，不另设捷径。
