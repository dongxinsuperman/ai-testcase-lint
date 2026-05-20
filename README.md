# AI 测试用例扫描器 / AI Test Case Lint

一个静态扫描工具：把已经写好的测试用例丢给它，告诉你**哪些字段不符合 AI 执行器可消费的通用约束、为什么、要补什么**。

A static lint tool for test cases: tells you which fields fail the AI-consumable conditions required by AI agents, why, and what to fix.

> **本工具是静态扫描器**：判定 case 写法是否符合 AI 执行器可消费的通用约束，**不调用、不预测任何真实执行器的实际执行结果**。"可执行" = 满足静态可消费条件，不等于在某个具体执行器上一定成功。

## 它做什么

输入一条或一批已经写好的测试用例，输出：

- 哪些字段命中了**29 项扫描信号**（写法 `0.1`、`0.2`、`1`-`23` + 信息完备性 `24`-`27`）以及必要的底层铁律（`A1`-`A10`，如单线瀑布、断言唯一、前置只放约束）
- 每条违规附带 **AI 视角的直接原因**（"AI 执行器无法识别 / 无法定位 / 无法触发 ..."）
- case 标题含 `【人工】` 或步骤涉及真实硬件 / 跨端 / 真实第三方时，**直接判 ✗ 不可执行**
- 每条违规的改写方向（局部字段示例，非完整可粘贴 case）
- 整批的通过率、Top 5 违规、最常见缺口

报告**不输出反问句式**——lint 是静态检查器，只告诉你"AI 跑不了 + 为什么"，不替你拟问题。

报告样例见 [examples/lint-report-output.md](examples/lint-report-output.md)。

## 它不做什么

- 不修改用户的 case 文本（只读 + 报告）
- 不输出完整可粘贴的替换版 case
- 不调用任何执行器，不预测真实执行结果
- 不在报告中加入业务判断（覆盖度、优先级等）

## 30 秒安装

本扫描器以 **AI Skill 包** 形态发布，配合任意支持 Skills 协议的 AI 编程工具（Cursor / Claude Code 等）使用。

skill loader 期望 skill 目录根直接有 `SKILL.md`，因此**挂载的是 `skills/testcase-lint` 子目录而不是整个仓库**：

```bash
# 1. clone 仓库到任意位置
git clone https://github.com/dongxinsuperman/ai-testcase-lint.git

# 2. 软链 skill 子目录到工具的 skills 目录
ln -s "$(pwd)/ai-testcase-lint/skills/testcase-lint" ~/.cursor/skills/testcase-lint
# 或：cp -r ai-testcase-lint/skills/testcase-lint ~/.cursor/skills/
```

> Claude Code 用户把 `~/.cursor/skills/` 换成 `~/.claude/skills/`，其他兼容 skill 协议的工具同理。

完整入门见 [docs/quickstart.md](docs/quickstart.md)。

## 怎么用

在 AI 工具里直接对话：

```text
扫一下这批测试用例，看是否具备 AI 执行条件：

测试标题：【正向】登录成功
前置条件：账号已注册
操作步骤：输入账号密码，点击登录
预期结果：进入首页
```

AI 会调用本 skill，按 29 项扁平信号 + `A1`-`A10` 铁律一次性扫描，输出结构化报告。

## 它检查什么

| 段 | 信号数 | 严重度 | 简要说明 |
|---|---|---|---|
| 写法 `0.1`-`23` | 25 项 | Must 21 / Should 4 | 字段挂载 / 起跑线 / 单线瀑布 / 断言唯一 / UI 有据 / emoji 剥离 / 颜色容差 等 |
| 信息完备性 `24`-`27` | 4 项 | Must 3 / Should 1 | 模糊词典命中 / 预置路径无据 / UI spec 无据 / 异常注入工具未写 |

每条信号命中后直接给 `✗`（Must）或 `⚠`（Should）+ AI 视角的直接原因，**不输出反问话术**。

**关于"AI 跑不了"的 case**：case 标题含 `【人工】`、或步骤中出现真实硬件 / 跨端 / 真实第三方依赖时，直接判 ✗ 不可执行 —— AI 执行器对接不了，没必要再绕一层人工路由判断。

完整规则速查见 [docs/rules-reference.md](docs/rules-reference.md)。规则集打包在 [`skills/testcase-lint/references/`](skills/testcase-lint/references/) 中，**离线即用**，无需访问外部仓库。

## skill 内置 references

`skills/testcase-lint/references/` 内含 4 份本地文件，scanner 完全离线运行：

| 文件 | 用途 |
|---|---|
| `rules.md` | 29 项扁平扫描信号 + `A1`-`A10` 铁律 + 模糊词典 + 「AI 跑不了」触发关键词 |
| `report-format.md` | 报告字段结构 + JSON 输出契约 |
| `examples.md` | 5 个最小反例 → 命中规则 → 局部改法对照（提升 agent 判断准度） |
| `source-map.md` | 29 项扫描信号的上游方法论文件映射 + 当前对齐版本（fork / 审计用） |

## 团队 fork 适配

公开版扫描器只检查通用 29 项信号。团队 fork 后可补充：

- 公司特定模糊词典（内部黑话 / 项目代号）
- 内部异常注入工具关键词
- 公司特定的执行器能力边界关键词

适配方式：在 fork 后的 `skills/testcase-lint/references/` 下新增 `team-rules.md`，SKILL.md 在扫描阶段额外加载。

## 文档导航

| 文档 | 内容 |
|---|---|
| [快速上手](docs/quickstart.md) | 安装 + 第一次扫描 |
| [报告格式说明](docs/report-format.md) | lint 报告的字段结构与 JSON 输出契约 |
| [规则速查](docs/rules-reference.md) | 29 项扁平扫描信号中文速查 |
| [示例：坏 case 输入](examples/bad-case-input.md) | 典型不可执行 case |
| [示例：lint 报告输出](examples/lint-report-output.md) | 完整扫描报告样例 |

## 许可

MIT License。允许自由 fork、改造、分发与商用，请保留原始版权。

## 想了解更多

本扫描器的 29 项扫描信号定义来自 [ai-executable-case-pattern](https://github.com/dongxinsuperman/ai-executable-case-pattern) 方法论仓库（写法门禁的 25 项 + 反问门禁里对 AI 执行真正构成阻断的 4 项）。想深入理解每条规则的设计思路、改造路径、反例触发现象，可去该仓库查阅完整正反例和方法论文档。
