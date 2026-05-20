---
name: testcase-lint
description: >-
  Statically audit a batch of test cases to detect whether they satisfy the
  AI-consumable conditions required by AI executors. Scans against a flat list
  of 29 detection signals plus A1-A10 axioms and outputs a structured lint
  report listing which cases are not AI-executable, why, and the violation
  counts. Each violation is reported as a direct reason (e.g.
  "AI executor cannot identify which account is referred to by 'test account'"),
  NOT as a follow-up question to the case author. Cases that depend on real
  hardware, cross-device flows, or carry an explicit manual tag are reported
  directly as non-executable, with no additional routing advice. Does NOT call
  any executor and does NOT predict real execution results. Use when the user
  wants to check whether existing test cases are statically AI-executable, find
  quality issues in legacy case libraries, validate AI-generated cases before
  sending them to an executor, or says in Chinese: 扫一下测试用例、检查 case
  是否 AI 可消费、看哪些 case AI 跑不了。
---

# AI 测试用例可执行性扫描

## 这个 skill 做什么

输入：一条或一批已经写好的测试用例（任意格式：文本、文件、表格粘贴）

输出：一份结构化 lint 报告，逐条标注：

- 命中了哪些检测信号（**29 项扁平扫描信号**：编号 `0.1`、`0.2`、`1`-`27`）以及必要的底层铁律（`A1`-`A10`）
- 每条违规的**直接原因**（"AI 执行器无法 ... / 无法定位 ... / 无法触发 ..."）
- 每条违规的改写方向（局部字段示例）
- 整批通过率 + Top 5 违规

**本 skill 不生成新 case，不修改输入文本，不输出完整可粘贴的替换版 case，也不输出人工路由或反问作者的话术——只回答"能不能跑 + 为什么不能跑"。**

## 运行时合约（必读）

skill 运行时**只依赖以下本地文件**，不访问外部网络：

| 文件 | 角色 | 必读 |
|---|---|---|
| [`references/rules.md`](references/rules.md) | 29 项扁平检测信号 + `A1`-`A10` 底层铁律 + 模糊词典 + 「AI 跑不了」触发关键词（运行时合约） | 是 |
| [`references/report-format.md`](references/report-format.md) | 报告字段结构、状态模型、JSON 输出契约 | 是 |
| [`references/examples.md`](references/examples.md) | 5 个最小反例 → 命中规则 → 局部改法对照样本 | 推荐加载，提升判断准度 |
| [`references/source-map.md`](references/source-map.md) | 29 项检测信号的上游方法论文件映射 + 当前对齐版本 | 仅追溯时加载 |

`rules.md` + `report-format.md` 是离线运行的完整最小合约；`examples.md` 让 agent 看过实际反例后判断更稳；`source-map.md` 用于审计 / fork / 升级时核对版本。

## 输入约定

| 形式 | 处理方式 |
|---|---|
| 直接粘贴一条 case 文本 | 按单条扫描 |
| 粘贴多条 case（用空行 / 分隔符隔开） | 按批扫描，每条独立报告 + 汇总统计 |
| 给出文件路径（.txt / .md / .csv） | 读取文件后按批扫描 |
| 给出一个目录 | 遍历该目录下所有 case 文件 |
| 只给一段 PRD 描述 | **不在本 skill 范围**，提示用户本 skill 只审计已有 case，不从 PRD 生成 |

**输入容错**：

- 字段前缀缺失（如只写"标题"没写"测试标题："）→ 自动识别，但作为「字段挂载」违规记录
- 字段顺序乱（步骤写在预期后面）→ 自动重排理解，作为「字段顺序」提示
- 中英文字段名混用（"Title" / "Preconditions"）→ 兼容理解
- 完全无结构的自然语言描述 → 提示用户至少分出 4 字段

## 输出约定

每条 case 产出独立子报告，整体包含 3 部分：

```text
═══════════════════════════════════════════════════════
  AI 测试用例可执行性扫描报告
═══════════════════════════════════════════════════════
  [扫描摘要：总数 / 静态可执行 / 有警告 / 不可执行 / 通过率]
═══════════════════════════════════════════════════════

[case #N] <标题>
状态：✓ 静态可执行 / ⚠ 有警告 / ✗ 不可执行

违规清单：
  ✗ 规则 <编号>（<速记名>）：<原文> —— AI 执行器无法 <具体原因>
  ✗ 铁律 <编号>（<铁律名>）：<原文> —— AI 执行器无法 <具体原因>
  ⚠ 规则 <编号>（<速记名>）：<原文> —— <warning 描述>
  ...

改写建议：<局部字段改写示例，非完整替换 case>

═══════════════════════════════════════════════════════
  最常见违规 Top 5
═══════════════════════════════════════════════════════

参考规则：https://github.com/dongxinsuperman/ai-executable-case-pattern
```

报告**只有一个扁平的违规清单**，不再分【写法层】/【信息层】子段，不再使用 `?` 反问标记。每条违规由 `✗` / `⚠` 开头，紧跟规则编号或铁律编号、速记名、原文、AI 视角的直接原因。

特殊情形：case 标题含 `【人工】` 标签、或步骤 / 前置中出现真实硬件（NFC / 蓝牙 / 真实人脸 / 真实 GPS / 实时音视频 / 持续真实弱网）、跨设备协同、第三方 OAuth / 真实支付 / 真实第三方短信、改后台再回 App 验证等 AI 执行器无法直接对接的依赖时——**直接判 ✗ 不可执行**，把原因写到违规清单里（例如「✗ case 含 `【人工】` 标签，主动声明非 AI 可执行」），不输出人工路由或改造方案。

完整字段定义与 JSON 契约见 [`references/report-format.md`](references/report-format.md)。

## 扁平扫描算法

### Phase 1：逐条扫描（29 项信号 + A1-A10 铁律）

对每条 case 的 4 字段（标题 / 前置 / 步骤 / 预期）一次性扫描全部 29 项信号，规则编号、严重度、触发信号、判断细则见 [`references/rules.md`](references/rules.md) "29 项扁平扫描信号" 段。规则编号区间：

- `0.1`、`0.2`：字段挂载、起跑线（每条 case 共用）
- `1`-`4`：标题
- `5`-`9`：前置条件
- `10`-`17`：操作步骤（`15`-`17` 是 Should，其余 Must）
- `18`-`21`：预期结果
- `22`-`23`：全字段（emoji / 颜色容差）
- `24`-`27`：信息完备性（占位词 / 预置路径无据 / UI spec 无据 / 异常注入工具未写）

实现要点：

1. 用关键词集 + 正则 + 结构识别组合判定（不是只靠正则）
2. 区分 Must 违规（✗ 拦截）和 Should 提示（⚠ 警告）
3. 报告中同时引用稳定标识：规则用 `规则 13（步骤合并）`，铁律用 `铁律 A4（断言唯一）`；禁止输出无编号的铁律描述
4. 对登录态归正、非业务弹窗处理等系统级状态恢复给豁免（不视为铁律 A3 命中）
5. 命中 [`references/rules.md`](references/rules.md) "关于'AI 跑不了'的 case" 段（标题含 `【人工】`、真实硬件、跨端、真实第三方依赖等）直接列入违规清单，状态判 `non-executable`
6. 规则 24-27 的报告措辞**必须是"AI 执行器无法 ..."的直接原因**，不是反问句式。规则 26（UI spec 无据）是 Should，因 lint 看不到 spec 上下文，降级为 ⚠

### Phase 2：汇总

输出整体扫描摘要：

```text
扫描总数：N 条
静态可执行：A 条
有警告：B 条
不可执行：C 条
通过率：A / N

最常见违规 Top 5：
  1. <违规名>（出现 X 次）
  ...
```

## 严格不做的事

为了保持本 skill 单一职责，下列行为**禁止**：

- 不修改用户的 case 文本（只读 + 报告）
- **不输出完整可粘贴的替换版 case**
- 不调用任何执行器，不预测真实执行结果
- 不联网下载 PRD / 截图（输入只来自用户当前对话）
- 不在报告中加入业务判断（覆盖度、优先级等不在范围）

### 改写示例的边界

允许：在【改写建议】段给出**局部字段改写示例**（如某一条预期、某一步操作的对照）用于解释违规。

禁止：输出完整四字段（测试标题 / 前置条件 / 操作步骤 / 预期结果）的可粘贴 case。

如果用户要"完整改写后的 case"，统一回复：「本 skill 只负责诊断与局部改写示例，不输出完整可粘贴 case」。

## 边界与限制

- 本 skill 是**静态扫描器**，不能判定一条 case 在某个真实执行器上是否真的能跑（要靠真实执行验证）
- 规则 26（UI 元素 spec 无据）在没有 spec 上下文时只能降级为 ⚠ 警告（lint 看不到 PRD / 截图，无法核验 UI 真实存在性）
- 业务正确性（覆盖度、断言对不对）不在扫描范围
- 公司特定规范（账号策略、工具链）不在扫描范围，需团队 fork 后在 `references/team-rules.md` 中补充

## 团队 fork 适配

公开版扫描器只检查通用 29 项信号。团队 fork 后在 `references/` 下新增 `team-rules.md`，由本 SKILL.md 在扫描阶段额外加载即可。`team-rules.md` 可以补充：

- 公司特定模糊词典（内部黑话 / 项目代号）
- 内部异常注入工具关键词
- 内部账号 / 域名格式约束
- 公司特定的执行器能力边界关键词
