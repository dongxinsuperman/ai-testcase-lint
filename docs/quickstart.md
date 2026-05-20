# 快速上手

3 分钟把扫描器跑起来。

## 前置条件

你需要一个支持 AI Skills 协议的工具：

- [Cursor](https://cursor.com)
- [Claude Code](https://claude.com/claude-code)
- 或其他兼容 Skills 协议的 AI 编程环境

## 安装

### 重要前提

skill loader 期望 skill 目录**根**直接有一个 `SKILL.md`。本仓库的 `SKILL.md` 位于 `skills/testcase-lint/`，因此**不能把整个仓库 clone 到 skills 目录**，要挂载的是 `skills/testcase-lint` 子目录。

### 方式 1：软链挂载（推荐）

```bash
cd ~/repos    # 或你习惯的位置
git clone https://github.com/dongxinsuperman/ai-testcase-lint.git

ln -s "$HOME/repos/ai-testcase-lint/skills/testcase-lint" ~/.cursor/skills/testcase-lint
# Claude Code 改成 ~/.claude/skills/testcase-lint
```

软链好处：`git pull` 更新仓库后 skill 自动同步。

### 方式 2：直接复制

```bash
git clone https://github.com/dongxinsuperman/ai-testcase-lint.git
cp -r ai-testcase-lint/skills/testcase-lint ~/.cursor/skills/
```

安装后重启 AI 工具，testcase-lint 即可被识别。

## 第一次扫描

```text
扫一下这条 case：

测试标题：【正向】登录成功
前置条件：账号已注册
操作步骤：输入账号密码，点击登录
预期结果：进入首页
```

返回的报告会逐字段告诉你：命中哪条规则（带编号 + 速记名 + 原文 + AI 视角直接原因）、改写方向是什么。报告不输出反问作者等生成器话术。完整报告样例见 [examples/lint-report-output.md](../examples/lint-report-output.md)。

## 批量扫描

多条 case 用空行隔开一次性丢入，报告会逐条独立分析 + 汇总通过率和 Top 5 违规。

## 扫文件 / 扫目录

```text
扫这个文件下所有 case：./testcases/login.md
扫这个目录下所有 case：./testcases/
```

## 接入 IDE 即时反馈

在项目根目录建 `.cursorrules` 或 `AGENTS.md`，写入：

```text
写测试用例时，每写完一条立即用 testcase-lint skill 自检；
扫描通过的 case 才允许保存。
```

之后每条新 case 都会自动 lint。

## 规则速查

人类阅读：

| 文档 | 用途 |
|---|---|
| [报告格式说明](report-format.md) | 报告字段结构、状态符号、JSON 输出契约 |
| [规则速查](rules-reference.md) | 29 项扁平扫描信号中文速查（25 项写法 `0.1`-`23` + 4 项信息完备性 `24`-`27`） |

skill 运行时合约（agent 加载）：

| 文件 | 用途 |
|---|---|
| [`references/rules.md`](../skills/testcase-lint/references/rules.md) | 完整规则定义 + 判断细则（必读） |
| [`references/report-format.md`](../skills/testcase-lint/references/report-format.md) | 输出契约（必读） |
| [`references/examples.md`](../skills/testcase-lint/references/examples.md) | 5 个最小反例对照（推荐加载） |
| [`references/source-map.md`](../skills/testcase-lint/references/source-map.md) | 上游来源映射（追溯时加载） |
