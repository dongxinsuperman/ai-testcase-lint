# 贡献指南

欢迎提交 issue 与 PR 改进本扫描器。

## 适合贡献的内容

- **误报修正**：扫描器把合规 case 错判为违规
- **漏报修正**：明显不可执行的 case 被放行
- **新 lint 信号**：基于真实执行失败提炼出的新违规模式
- **报告格式改进**：让 lint 输出更结构化、更可读
- **示例库扩展**：补充更多行业、更多场景的坏 case 示例
- **接入指南**：把扫描器接入 Cursor / Claude Code / CI 流水线的实操文档
- **规则速查 / SKILL.md 表达改进**：让 AI agent 更准确理解扫描行为

## 不适合直接提交的内容

- 公司内部专项规则（请在内部 fork 维护，本仓库只接受通用规则）
- 未脱敏的真实 case 文本（账号、域名、用户数据）

## 规则改动的提议路径

新增或调整 lint 规则时，请带上：

- **反例**：哪条 case 写法应被新规则拦截
- **正例**：合规写法长什么样
- **归因**：属于写法（`0.1`-`23`）还是信息完备性（`24`-`27`），并给出建议的规则编号
- **证据**：来自哪类真实执行失败现象

规则相关改动同步更新 [`skills/testcase-lint/references/rules.md`](skills/testcase-lint/references/rules.md)（运行时合约）与 [`docs/rules-reference.md`](docs/rules-reference.md)（中文速查）两处。

## 本地验证

提 PR 前请用本 skill 自扫一遍 `examples/bad-case-input.md`，确认报告产出符合预期。
