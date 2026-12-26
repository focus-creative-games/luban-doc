---
sidebar_position: 4
---

# Luban.Agent CLI

`Luban.Agent` 是面向 Agent / 脚本的独立 CLI，与主生成器 `Luban.dll` 分离。

- **主 Luban**：生成代码/数据；可用 `--errorFormat json` 得到机器可读报错。
- **Luban.Agent**：校验、Schema/数据查询、来源定位、引用反查、语义差异和变更预览；**stdout 始终输出一份 `AgentResult` JSON**，日志写入 stderr。

## 构建

推荐与主工具一起构建（`luban` 与 `luban_examples` 仓库并列时）：

```bash
# Windows
luban_examples/Tools/build-luban.bat

# macOS / Linux
luban_examples/Tools/build-luban.sh
```

产物在 `luban_examples/Tools/Luban.Agent/`（同脚本还会生成 `Tools/Luban`）。

也可单独编译源码：

```bash
dotnet build src/Luban.Agent/Luban.Agent.csproj -c Release -o <out_dir>
```

## 用法

```bash
dotnet Tools/Luban.Agent/Luban.Agent.dll capabilities

dotnet Tools/Luban.Agent/Luban.Agent.dll list-tables --conf luban.conf -t all
dotnet Tools/Luban.Agent/Luban.Agent.dll describe --conf luban.conf -t all --name TbItem
dotnet Tools/Luban.Agent/Luban.Agent.dll schema --conf luban.conf -t all
dotnet Tools/Luban.Agent/Luban.Agent.dll schema --conf luban.conf -t all --name item

dotnet Tools/Luban.Agent/Luban.Agent.dll validate --conf luban.conf -t all
# 可加 -x pathValidator.rootDir=... 等
```

也支持 `--mode list-tables` 写法。

## 命令发现与自描述

以下命令不需要 `luban.conf`，可在读取项目之前调用：

```bash
dotnet Luban.Agent.dll help
dotnet Luban.Agent.dll help --name query
dotnet Luban.Agent.dll request-schema --name edit
dotnet Luban.Agent.dll response-schema
dotnet Luban.Agent.dll capabilities
```

无参数、`--help`、`-h` 与 `query --help` 也返回成功的 JSON 帮助。
`help` 列出每个命令的用途、参数名称/短名/类型/说明、必需的请求字段、
stdin 请求示例及是否写入源文件。`edit` 是唯一会保存配置源文件的命令；
先用 `--dryRun` 或 `editOptions.dryRun` 检查候选结果。

`request-schema` 返回 JSON Schema draft 2020-12；使用 `--name` 获取一个命令的 Schema，
省略时返回全部命令的联合 Schema。它描述嵌套参数、允许字段、操作枚举、分页上限和变更数量限制。
Schema 描述请求结构，表名、索引、字段类型和引用等项目约束仍由运行时校验。
`response-schema` 描述共享的 `AgentResult` 输出外层；`result` 随命令变化，见帮助中的 `resultShape`。

这些命令的 stdout 仍然是 `AgentResult`，Schema 位于 **`result`** 中；
把 Schema 交给校验器前先提取该字段。错误也通过同一外层返回，退出码见下表。
`capabilities` 公布工具版本、命令目录版本、格式版本、功能限制和退出码，供调用方检查兼容性。

复杂请求通过 `--requestStdin` 传入，避免命令行转义；该开关必须单独使用。
未知字段、错误类型或不适用于当前命令的请求字段会返回用法错误（退出码 3）。
代码/数据生成继续调用主 `Luban.dll --conf luban.conf --profile ci --strict --errorFormat json`。

## 数据查询与来源定位

```bash
dotnet Tools/Luban.Agent/Luban.Agent.dll query --conf luban.conf -t all --table TbItem --key 1001
dotnet Tools/Luban.Agent/Luban.Agent.dll locate --conf luban.conf -t all --table TbItem --key 1001 --field /name
dotnet Tools/Luban.Agent/Luban.Agent.dll references --conf luban.conf -t all --table TbItem --key 1001
```

`key` 是 JSON 值：单索引可使用数值或带 JSON 双引号的字符串；多索引使用对象，例如 `{"uid":1,"stage":2}`。无索引 list 表通过 `--recordIndex` 选择记录。

复杂条件使用 `--queryJson`，或通过标准输入传递结构化请求：

```json
{
  "mode": "query",
  "conf": "/project/luban.conf",
  "profile": "ci",
  "query": {
    "table": "TbItem",
    "filters": [{ "path": "/price", "op": "ge", "value": 100 }],
    "fields": ["/id", "/name", "/price"],
    "offset": 0,
    "limit": 50
  }
}
```

将请求 JSON 送入 `dotnet Luban.Agent.dll --requestStdin`。该参数须单独使用，Agent 与脚本可使用这种方式传递请求，避免命令行引号和长度限制。

- 字段路径采用 JSON Pointer：`/name`、`/rewards/0/count`；空字符串表示整条记录。属性名中的 `/`、`~` 分别转义为 `~1`、`~0`。
- 条件支持 `eq`、`ne`、`lt`、`le`、`gt`、`ge`、`contains`、`in`；多个条件同时满足才返回。大小比较用于数值，`contains` 用于字符串或数组，`in` 的条件值必须是数组。
- `result` 包含 `total`、`offset`、`limit`、`hasMore`、`records`。分页上限为 1000。字段投影返回以请求路径为键的对象。
- `records[].sources` 将字段路径映射到原始文件、工作表、单元格或 JSON 路径。别名和 variant 会定位到实际读取的字段；复合单元格内的数据共用包含它的单元格。
- 查询使用已经解析、经过 tag 筛选的数据，发生在本地化 key 转文本之前。枚举使用数值，map 使用 `[key,value]` 对数组，set 使用规范顺序，多态 bean 带 `$type`。

## 命名 profile

`luban.conf` 可增加可选的 `profiles`：

```json
{
  "profiles": {
    "ci": {
      "target": "server",
      "variants": { "default": "en" },
      "requiredChecks": ["schema", "type", "index", "ref", "path"],
      "maxDiagnostics": 1000,
      "xargs": { "pathValidator.rootDir": "Assets" },
      "codeTargets": ["cs-bin"],
      "dataTargets": ["bin"],
      "outputCodeDir": "Generated/Code",
      "outputDataDir": "Generated/Data"
    }
  }
}
```

```bash
dotnet Luban.Agent.dll profiles --conf luban.conf
dotnet Luban.Agent.dll validate --conf luban.conf --profile ci
dotnet Luban.dll --conf luban.conf --profile ci --strict --errorFormat json
```

profile 还支持 `schemaCollector`、`pipeline`、`timeZone`、`outputTables`、`includeTags`、`excludeTags`。不存在的名称会报错。Agent 只读模式不运行 profile 中的代码/数据生成目标；查询与预览使用默认管线，`validate` 可使用自定义管线。

覆盖顺序为：配置默认 xargs → 命名 profile → `--optionsJson` 结构化设置 → 显式 CLI 参数。字典按键合并，列表整体替换，结构化空数组可清空列表。profile/结构化设置中的输出目录、`pathValidator.rootDir` 和 `l10n.textFile.path` 相对于配置目录解析；文本文件的 `*@` 等选择器会保留。显式 `-x` 路径继续沿用工作目录语义。

## 完整命令与报告

| Mode | 用途 |
| --- | --- |
| `help` / `request-schema` / `response-schema` | 命令帮助与请求/输出外层 Schema，无须项目配置 |
| `capabilities` | 查询支持的功能、版本、操作和限制 |
| `profiles` | 列出配置中的命名 profile，无须 target |
| `schema` / `list-tables` / `describe` | 解析后的 Schema、表清单、指定定义；`describe` 必须提供 `--name` |
| `validate` | 加载并校验有效数据，不生成文件 |
| `query` / `locate` | 查询数据 / 只返回来源信息 |
| `snapshot` / `diff` | 导出解析快照 / 与 `--baseline` 快照比较 |
| `references` | 查询显式 ref 的传入引用 |
| `preview` | 在内存中预览并校验变更 |
| `edit` | 校验后写回文本数据源的记录；支持 `--dryRun` |

校验报告字段、执行清单和必需检查见 [结构化诊断](./schema-json)。Schema-only 命令不会声称已完成数据校验；若共用 profile 要求 `ref` 等数据检查，此类调用会失败，可用 `options.requiredChecks: []` 明确清空本次要求。

Diff、引用与预览的请求格式见 [Agent 变更工作流](./workflows)。数据已经成功加载但约束校验失败时，查询仍可返回 `result`，同时 `ok=false`、退出码为 1，供 Agent 定位和修复问题。

文本记录写回使用 `edit --changesFile edits.json`；JSON/YAML/XML/CSV/TSV 的支持范围、目标文件选择、文件版本保护和回滚状态见 [记录级修改](./workflows#文本数据源的记录级修改)。它会保存源文件，与只在内存中操作的 `preview` 分开。`capabilities.recordEditing` 公布支持的格式和操作。

## 退出码

| Code | 含义 |
|------|------|
| 0 | 成功 |
| 1 | 数据 / 校验 |
| 2 | Schema / 配置 |
| 3 | 用法错误 |
| 4 | 内部错误 |
