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

可由调用者修改原文件，也可用下节的 `edit` 写回支持的文本来源。之后应重新校验再生成。主生成器的 `--strict` 会令校验失败返回非零退出码，但普通校验失败的生成不是事务；不要把退出码视为输出目录已自动回滚。

## 文本数据源的记录级修改

`edit` 会将修改保存到原始文本数据源，支持 JSON、YML/YAML、XML、CSV、TSV。xlsx、xls 等二进制来源明确拒绝；Lua、Lite、Unity asset 暂无写回适配器。CSV/TSV 要求横向、单行记录，修改字段须为标量；多行/复杂单元格需手动编辑。YAML 的锚点、别名、合并键、自定义 tag、多文档，以及容器重写中不能可靠保留的隐式类型也会拒绝。

先检查候选文件，再保存同一组操作：

```bash
dotnet Luban.Agent.dll edit --conf luban.conf --profile ci --changesFile edits.json --dryRun
dotnet Luban.Agent.dll edit --conf luban.conf --profile ci --changesFile edits.json
```

`edits.json` 沿用 `replace`、`addRecord`、`removeRecord` 数组。字段路径是 JSON Pointer，`checkExpected` 可保护旧值；后续操作可以使用前面操作修改后的键。原文件中的记录位置由加载器记录，因此忽略行/tag 筛选不会导致修改错行。

新增记录可指定 `sourceFile` 和 `sourceSelector`：

```json
[
  { "op": "replace", "table": "TbItem", "key": 1001, "path": "/price", "value": 50, "checkExpected": true, "expected": 30 },
  { "op": "addRecord", "table": "TbItem", "sourceFile": "items/1002.xml", "value": { "id": 1002, "price": 20 } }
]
```

实际新增对象须补齐 Schema 的其他必填字段。`sourceFile` 相对于 `dataDir`，也可用绝对路径；必须属于该表已登记的输入。只有一个明确的文件/选择器时可省略；分片文件或同文件多个选择器需要显式指定。XML 等一文件一记录的来源，可在已登记的输入目录中创建新文件。该功能不会自动改表登记或 Schema。

结构化请求使用 `edits` 和可选的 `editOptions`：

```json
{
  "mode": "edit",
  "conf": "/project/luban.conf",
  "profile": "ci",
  "edits": [{ "table": "TbItem", "key": 1001, "path": "/price", "value": 50 }],
  "editOptions": { "dryRun": true }
}
```

dry-run 返回 `files[].beforeHash`（SHA-256）。后续保存时，可把文件路径到哈希的映射放入 `editOptions.expectedFileHashes`，防止从预览到保存期间的内容变化；命令行可通过 `--editOptionsJson` 提供相同设置。即使不提供外部哈希，写回也会检查本次加载后的源文件变化。

保存前会生成全部候选文件、执行预览，再用原始加载器重新加载候选内容、编译 Schema、运行校验和必需检查，并核对实际解析结果与请求变化完全一致。校验失败或来源冲突不会开始写入。未知成员、未选择的 variant、别名和 tag 控制信息会保留；JSON/YAML 的结构性修改可能重排所在容器和其中的注释，XML 更换 map 或改变容器长度时会重建该容器。支持 UTF-8 和带 BOM 的 UTF-16，保留 BOM 与换行风格，其他编码会拒绝以避免损坏。

结果返回预览、候选校验证据、变更文件及前后哈希，并明确保存状态：

| 字段/状态 | 含义 |
| --- | --- |
| `dryRun=true` | 只验证和计划，不保存 |
| `noChanges=true` | 没有实际内容变化 |
| `applied=true` | 全部文件保存成功 |
| `commitState=notStarted` | 未开始保存，例如 dry-run 或校验失败 |
| `commitState=committed` | 保存完成 |
| `commitState=rolledBack` | 普通保存异常，已撤销本批文件替换 |
| `commitState=rollbackIncomplete` | 并发变化阻止完整回滚，`recoveryRequired=true`，错误中列出恢复备份 |

文件会先暂存，再逐个原子替换；普通 I/O 失败会回滚已经替换的文件。这不是跨文件、可抵御进程/系统崩溃的数据库事务。MCP 取消会在保存前发出取消信号，已经进入文件替换的批次允许完成，不会强杀写入进程。初始数据必须仍可解析并建立索引，才能按记录定位；字段约束错误可通过修改修复。
