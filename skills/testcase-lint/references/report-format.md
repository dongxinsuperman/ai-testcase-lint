# Report Format / 报告格式

每次 `testcase-lint` 扫描都遵循本输出契约。

报告**只有一个扁平的违规清单**，不分【写法层】/【信息层】子段，不使用 `?` 反问标记。每条违规由 `✗` / `⚠` 开头，紧跟规则编号或铁律编号、速记名、原文、AI 视角的直接原因。

## 人类可读报告

```text
AI 测试用例可执行性扫描报告

扫描摘要
- 扫描总数：N 条
- 静态可执行：A 条
- 有警告：B 条
- 不可执行：C 条
- 通过率：A / N

[case #N] <标题>
状态：✓ 静态可执行 / ⚠ 有警告 / ✗ 不可执行

违规清单：
  ✗ 规则 <编号>（<速记名>）：<原文片段> —— AI 执行器无法 <具体原因>
  ✗ 铁律 <编号>（<铁律名>）：<原文片段> —— AI 执行器无法 <具体原因>
  ⚠ 规则 <编号>（<速记名>）：<原文片段> —— <警告描述>
  ...

改写建议：
  <只给方向或局部字段示例，不输出完整四字段替换 case；可选段>

最常见违规 Top 5
  1. <规则速记名>（规则 <编号>，出现 X 次）

参考规则：https://github.com/dongxinsuperman/ai-executable-case-pattern
```

## 状态规则

| 状态 | 含义 | 判定条件 |
|---|---|---|
| `✓ 静态可执行` | 满足静态可消费规则，可以进入执行器验证 | 0 个 Must 违规 |
| `⚠ 有警告` | 只有 Should 警告，没有阻断项 | 仅 Should 违规 |
| `✗ 不可执行` | 命中任一 Must 违规 | 任一 Must 违规 |

报告必须说明：这些都是静态扫描结论，不能预测真实执行一定成功。

## 违规清单措辞契约

每条违规行的格式：

```text
<标记> 规则 <编号>（<速记名>）：<原文片段> —— <AI 视角的直接原因>
<标记> 铁律 <编号>（<铁律名>）：<原文片段> —— <AI 视角的直接原因>
```

- `<标记>`：Must → `✗`；Should → `⚠`。**禁止使用 `?` 反问标记**。
- `<编号>`：规则用 `0.1`、`0.2`、`1`-`27`；铁律用 `A1`-`A10`。禁止输出无编号的铁律描述。
- `<原文片段>`：尽量短引用 case 原文，便于读者定位。
- `<AI 视角的直接原因>`：
  - 必须是「AI 执行器无法 ... / 无法识别 ... / 无法定位 ... / 无法触发 ...」格式
  - **禁止**反问作者、替读者拟问题、输出待询问清单等生成器话术
  - 规则 24-27 的标准原因模板在 [`rules.md`](./rules.md) 对应条目中。

## 改写建议边界

允许：

- 解释命中的规则，以及为什么影响 AI 消费。
- 给单个字段级别的局部示例，例如某一步操作或某一条预期。

禁止：

- 不输出完整四字段替换 case。
- 不暗示"复制 lint 报告就能得到生产可用 case"。
- 不评价业务覆盖度、优先级或 case 是否值得测。
- 不在末尾堆叠多个 CTA；末尾只保留一行 GitHub 参考链接。
- 不输出反问作者等生成器话术——读者拿到原因清单后自然知道该补什么，lint 不替他想问题。

## JSON 输出

用户要求 JSON 时，按以下结构输出：

```json
{
  "summary": {
    "total": 1,
    "static_executable": 0,
    "warning": 0,
    "non_executable": 1,
    "pass_rate": 0
  },
  "cases": [
    {
      "index": 1,
      "title": "case title",
      "status": "non_executable",
      "violations": [
        {
          "rule": "13",
          "principle": "atomic step",
          "severity": "must",
          "field": "steps",
          "snippet": "输入账号密码，点击登录",
          "reason": "AI 执行器无法把合并的多个动作映射为原子操作"
        },
        {
          "rule": "24",
          "principle": "fuzzy dictionary hit",
          "severity": "must",
          "field": "preconditions",
          "snippet": "账号已注册",
          "reason": "AI 执行器无法识别「账号已注册」指的是哪一个具体账号"
        }
      ],
      "rewrite_advice": [
        "拆分合并步骤，补齐具体输入值。"
      ]
    }
  ],
  "top_violations": [
    {
      "name": "步骤合并",
      "rule": "13",
      "count": 1
    }
  ],
  "reference": "https://github.com/dongxinsuperman/ai-executable-case-pattern"
}
```

JSON 契约要点：

- 旧字段 `writing_violations` 与 `info_gaps` **已弃用**，统一合并为 `violations`，按规则编号区分来源（`0.1`-`23` 写法，`24`-`27` 信息完备性，`A1`-`A10` 底层铁律）。
- 每条 `violation` 必须有 `reason` 字段，承载 AI 视角的直接原因；不再有 `ask`（反问话术）字段。
- `severity` 取 `must` / `should` 两档；`status` 取 `static_executable` / `warning` / `non_executable`。
