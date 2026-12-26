---
sidebar_position: 4
---

# schema-json 与可解析报错

## 导出 schema JSON

`schema-json` 是 codeTarget：只编译 schema，不加载表数据。

```bash
dotnet Luban.dll --conf luban.conf -t all -c schema-json \
  -x outputCodeDir=./schema-out
```

默认输出 `schema-out/schema.json`。可用 `-x schema-json.outputFile=my-schema.json` 改文件名。

### 文档结构（摘要）

```json
{
  "version": 3,
  "target": "all",
  "topModule": "cfg",
  "tables": [{ "fullName": "TbItem", "valueType": "Item", "mode": "map", "index": "id" }],
  "beans": [{ "fullName": "Item", "fields": [{ "name": "id", "type": "int", "resolvedType": { "kind": "int", "nullable": false, "validators": [] } }] }],
  "enums": [{ "fullName": "Quality", "items": [{ "name": "A", "value": 1 }] }]
}
```

适合：Agent 理解当前工程结构、做影响分析、生成填表说明。

版本 3 保留原始 `type`，并增加 `resolvedType`：实际类型、可空性、bean/enum 的完整定义名、有效 tags、容器的 `key`/`element` 类型、编译后的 `validators`。引用校验器提供解析后的目标表、索引和忽略默认值标记。字段还包含选择的 variant、导出状态与定义来源；表包含 `resolvedValueType`、`indexes` 和联合索引标记。

Agent `schema`/`describe` 包含未导出定义并标记导出状态；`schema-json` codeTarget 继续使用当前导出范围。定义来源通常精确到文件或工作表，未提供的信息不会伪造为字段行号。

## `--errorFormat json`

向 **stderr** 打印一份 DiagnosticReport，成功时也包含检查清单和实际执行范围。`Luban.Agent` 的同类信息放在 stdout 的 AgentResult 中。

```bash
dotnet Luban.dll --conf luban.conf -t all -f --strict --errorFormat json -x outputSaver=null
```

### 报错字段

| 字段 | 含义 |
|------|------|
| `ok` | 是否成功 |
| `exitCode` | 进程退出码语义 |
| `errors[].category` | `schema` / `data` / `validation` / `codegen` / `cli` / … |
| `errors[].code` | 稳定 message key（若有） |
| `errors[].message` | 可读消息 |
| `errors[].file` / `location` / `fieldPath` | 数据解析定位 |
| `errors[].severity` / `rule` | 严重级别与规则名 |
| `errors[].table` / `recordKey` / `recordIndex` | 表、带类型的索引键、有效数据中的记录序号 |
| `errors[].actualValue` / `expected` | 实际值和期望约束 |
| `errors[].source` / `relatedLocations` | 原始来源和重复键等问题的相关位置 |

Agent 应优先根据 `code` + `file`/`location`/`fieldPath` 修数据或 schema，而不是猜测。

内置校验失败直接进入结构化报告，不再只返回通用的 `validation_fail`。例如 range 错误包含稳定的 `error.validator.range.out_of_range`、具体字段、实际值和范围。普通诊断 `fieldPath` 沿用 Luban 字段路径表示；查询、Diff 和预览请求使用 JSON Pointer。

## 执行过的校验清单

`validation.checks` 包含 `schema`、`type`、`index`、`ref`、`range`、`size`、`set`、`regex`、`not-default`、`path`、`text`，以及实际声明的自定义规则。

| status | 含义 |
| --- | --- |
| `passed` | 适用的检查已执行，无失败或跳过 |
| `failed` | 约束不满足 |
| `error` | 校验器或提供器执行异常 |
| `skipped` | 如 unchecked 记录、缺少资源目录/文本提供器导致跳过 |
| `blocked` | 前置步骤失败，或本次未加载数据 |
| `notApplicable` | 未声明该规则，或没有适用值 |

每项带 `executed`、`skipped`、`failures`、`unit`；不能把所有项目的计数都理解成记录数。schema 计编译次数，type 计成功解析的表，index 同时覆盖表索引构建与容器索引校验，其余通常计规则调用。容器成员只校验一次。

`completed` 表示字段校验遍历是否完成；`validationPassed` 表示已完成且无失败/受阻。跳过会单独列出，不能据此声称“全部检查都运行了”。custom pipeline 未提供执行证据时，也不会获得完整的默认管线清单。

## 范围、截断与必需检查

`validation.scope` 记录配置、工具版本、profile、Schema 收集器、target/groups、请求/加载/导出的表、variants、tag 过滤、时区、资源和文本设置，以及加载、过滤、校验、unchecked 记录数。tag 筛选发生在建索引及字段校验之前；忽略行在加载器中已丢弃，不计入加载数。这是本次执行证据，不是输入文件内容的不可变存证。

```bash
dotnet Luban.Agent.dll validate --conf luban.conf -t all \
  --requireChecks schema,type,index,ref,path,text --maxDiagnostics 500
```

也可通过 `-x validation.requiredChecks=...`、`-x validation.maxDiagnostics=...` 或 profile 配置。必需项必须达到 `passed`；未知、不适用、跳过和受阻都不能满足要求。未满足的项进入 `requiredChecksMissing`，产生结构化错误并导致非零退出码。主生成器不依赖 `--strict` 来执行这一要求，默认管线也会停止后续输出目标。

`maxDiagnostics` 默认 1000，必须为正数。超过上限仍继续计数，`totalDiagnostics`、`omittedDiagnostics`、`truncated` 明确披露截断；保留项按表、键、字段等信息确定排序。JSON/Excel 单文件解析仍可能在首个坏行停止，其他已运行文件的可用异常会被收集，后续检查保持受阻。

自定义校验器应通过 `DataValidatorContext.Fail` 上报详情；旧的 `LogValidatorFail` 会产生通用自定义规则错误，无法从插件单独写入的日志恢复完整值和消息。
