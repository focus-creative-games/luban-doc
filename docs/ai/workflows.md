---
sidebar_position: 6
---

# Agent 变更工作流

先用 [解析后的 Schema](./schema-json) 了解定义，再查询有效数据和来源；提出修改后，先预览差异及校验结果，再决定是否修改原文件并生成。所有查询和预览都使用本次 target、variant、tag 等设置，报告会返回实际范围。

## 快照与语义 Diff

```bash
dotnet Luban.Agent.dll snapshot --conf luban.conf -t all > baseline.json
# 修改配置数据后，比较当前解析结果
dotnet Luban.Agent.dll diff --conf luban.conf -t all --baseline baseline.json --limit 1000
```

快照版本为 1，包含解析后的 Schema、记录、来源、执行范围和引用边。`--baseline` 接受原始快照 JSON，也接受 `snapshot` 命令完整的 AgentResult；不直接读取 Git 分支或提交。

Diff 返回 `scope`、`schema`、`added`、`removed`、`modified`、`tags` 变化。每项包含表、键、JSON Pointer、前后值/存在标记和可用来源；`scopeChanged` 明确披露运行范围变化。`totalChanges` 为完整计数，`omittedChanges`、`truncated` 披露明细上限，limit 为 1～10000。

配对规则：map 按主键，联合索引 list 按完整索引元组，多独立索引 list 按第一个索引，单例按固定身份；无索引 list 按位置。修改键视为删除并新增；修改索引定义后不强行配对新旧记录。带键记录顺序、对象属性顺序、无序 map 和 set 顺序不产生数据差异；list 与有序 map 保留顺序语义。Schema 比较有效类型、校验器、索引和导出决策，忽略注释和来源路径。

## 引用反查

```bash
dotnet Luban.Agent.dll references --conf luban.conf -t all --table TbItem --key 1001
```

结果中的引用边包含来源表、来源记录键、字段路径、值、原始位置、目标表及索引。`resolved` 表示当前目标存在；`selected` 表示校验器多个候选表中第一个匹配项。`targetKeys` 列出匹配的目标记录；联合索引子项可能匹配多条记录，此时 `targetAmbiguous=true`，不会伪装成唯一目标。可通过结构化 `reference.includeAlternatives: false` 只返回选中的候选表。

支持嵌套 bean、容器成员和 map 键上的显式 `ref`，可分页并披露总数。忽略默认值的可选引用不生成边。它不推断游戏代码、资源加载或任意自定义校验器中的隐式依赖。

## 内存中的变更预览

将以下数组保存为 `changes.json`：

```json
[
  {
    "op": "replace",
    "table": "TbItem",
    "key": 1001,
    "path": "/price",
    "value": 50,
    "checkExpected": true,
    "expected": 30
  },
  { "op": "addRecord", "table": "TbItem", "value": { "id": 1002, "price": 20 } },
  { "op": "removeRecord", "table": "TbItem", "key": 1003 }
]
```

```bash
dotnet Luban.Agent.dll preview --conf luban.conf -t all --changesFile changes.json
```

示例新增记录须按实际 Schema 补齐其他必填字段。操作按顺序执行，最多 1000 项。

| 操作 | 要求 |
| --- | --- |
| `replace` | key/recordIndex 必须恰好选中一条记录；path 必须存在，空 path 替换整条对象 |
| `addRecord` | 提供完整 value，不指定 key、recordIndex 或字段 path |
| `removeRecord` | 恰好选中一条记录，不指定字段 path 或替换值 |

`checkExpected=true` 会在应用该操作前比较当前值与 `expected`，包括显式 null；不匹配时报告 `error.data.preview_conflict`。未知字段和未知操作会报错。候选数据沿用查询表示：数值枚举、map 键值对数组、set 规范顺序和多态 `$type`。

预览复制有效数据，只在内存中应用修改，然后重新解析所有候选记录、重建索引并运行各项校验。不会写回 Excel/JSON，也不会执行代码/数据输出目标。结果包含：

- `applied=false`：没有应用到原始文件。
- `baselineValidation` 和外层 `validation`：原数据与候选数据的校验证据。
- `candidateParsed`、`candidateIndexed`、`impactAnalysisCompleted`：实际完成的阶段。
- `diff`：语义变化；未解析成功时只表示提出的候选值。重复身份导致无法可靠配对时，返回 `diffUnavailableReason` 并保留原始索引错误。
- `impacts`、`totalImpacts`、`impactsTruncated`：指向变化或删除记录的直接显式引用，包括候选引用，不承诺覆盖传递代码/资源影响。
- `source.proposed=true`：本次拟修改的值，可同时保留应修改的原始文件位置。

修改原文件仍由调用者完成；之后应重新校验再生成。主生成器的 `--strict` 会令校验失败返回非零退出码，但普通校验失败的生成不是事务；不要把退出码视为输出目录已自动回滚。
