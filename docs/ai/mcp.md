---
sidebar_position: 5
---

# Luban MCP

`Luban.Mcp` 是基于 stdio 的 MCP Server。

- 查询 / 校验 / describe → 调用 **Luban.Agent**
- 生成 → 调用主 **Luban.dll**
- 搜文档 → 本地检索 `LUBAN_DOC`

## 构建

推荐一次性构建三个工具（`luban` 与 `luban_examples` 并列）：

```bash
# Windows
luban_examples/Tools/build-luban.bat

# macOS / Linux
luban_examples/Tools/build-luban.sh
```

产物目录：

| 目录 | 内容 |
|------|------|
| `Tools/Luban` | 主生成器 `Luban.dll` |
| `Tools/Luban.Agent` | Agent CLI `Luban.Agent.dll` |
| `Tools/Luban.Mcp` | MCP Server `Luban.Mcp.dll` |

也可在 Luban 源码仓库内分别编译：

```bash
dotnet build src/Luban/Luban.csproj -c Release -o <out>/Luban
dotnet build src/Luban.Agent/Luban.Agent.csproj -c Release -o <out>/Luban.Agent
dotnet build src/Luban.Mcp/Luban.Mcp.csproj -c Release -o <out>/Luban.Mcp
```

## 环境变量

| 变量 | 含义 |
|------|------|
| `LUBAN_AGENT_DLL` | `Luban.Agent.dll`（查询、定位、校验、Diff、引用和预览） |
| `LUBAN_DLL` | `Luban.dll`（生成） |
| `LUBAN_DOC` | `luban-doc/docs`（SearchDocs） |

## Cursor 配置示例

假设示例工程在 `D:/workspace/luban_examples`，且已跑过 `Tools/build-luban.bat`：

```json
{
  "mcpServers": {
    "luban": {
      "command": "dotnet",
      "args": ["D:/workspace/luban_examples/Tools/Luban.Mcp/Luban.Mcp.dll"],
      "env": {
        "LUBAN_AGENT_DLL": "D:/workspace/luban_examples/Tools/Luban.Agent/Luban.Agent.dll",
        "LUBAN_DLL": "D:/workspace/luban_examples/Tools/Luban/Luban.dll",
        "LUBAN_DOC": "D:/workspace/luban/luban-doc/docs"
      }
    }
  }
}
```

请把路径改成你本机的绝对路径。

## 工具

| Tool | 后端 |
|------|------|
| `list_tables` / `get_schema` / `describe` | 解析后的 Schema，包含类型树、校验器和引用目标 |
| `query_data` / `locate_source` | 按键/条件查询有效数据、定位原始字段 |
| `list_profiles` / `validate` | 命名设置与完整校验证据 |
| `create_snapshot` / `semantic_diff` | 解析快照与语义差异 |
| `find_references` / `preview_changes` | 引用反查、内存变更预览 |
| `edit_records` | 校验后写回 JSON/YAML/XML/CSV/TSV 记录，支持 dryRun 和文件版本保护 |
| `generate_configured` | 结构化设置或 profile 生成，默认 strict |
| `generate` | 保留的命令行字符串兼容入口 |
| `search_docs` | 本地 markdown |

上述名称是 MCP 实际公布的工具名。结构化工具的 `options` 可包含 target、表列表、tags、variants、时区、xargs、requiredChecks、maxDiagnostics 等；`profile` 选择配置中的命名设置。未指定 profile/target 时默认使用 `all`，指定 profile 后保留其中的 target，除非调用者显式覆盖。

## 结构化调用

`query_data` 示例参数：

```json
{
  "conf": "/project/luban.conf",
  "profile": "ci",
  "options": { "variants": { "default": "en" } },
  "query": {
    "table": "TbItem",
    "key": 1001,
    "fields": ["/id", "/name"],
    "limit": 100
  }
}
```

`preview_changes` 接受结构化操作数组：

```json
{
  "conf": "/project/luban.conf",
  "profile": "ci",
  "changes": [
    { "table": "TbItem", "key": 1001, "path": "/price", "value": 50, "checkExpected": true, "expected": 30 }
  ]
}
```

`generate_configured` 使用 `options.codeTargets`、`dataTargets`、`outputCodeDir`、`outputDataDir`，无须手动拼命令字符串。profile/结构化资源及输出路径相对于 `luban.conf`；字典按键合并，列表替换，显式空数组可清空继承的设置。

参数对象和数组直接通过 `tools/list` 的 JSON Schema 公布，Agent 请求通过 UTF-8 标准输入传递。`validate.extraArgs` 保留兼容，但不能和结构化 options/profile 同时使用。普通查询/生成调用取消时会停止子进程树；记录写回采用下述协作式取消。

`edit_records` 是明确的写操作，公布 `readOnlyHint=false`、`destructiveHint=true`。参数使用 `edits` 数组及 `editOptions`：

```json
{
  "conf": "/project/luban.conf",
  "profile": "ci",
  "edits": [{ "table": "TbItem", "key": 1001, "path": "/price", "value": 50, "checkExpected": true, "expected": 30 }],
  "editOptions": { "dryRun": true }
}
```

普通调用会保存；`editOptions.dryRun=true` 只生成候选文件和校验。可把 dry-run 的 `files[].beforeHash` 作为 `editOptions.expectedFileHashes`，保护后续保存。新增记录的 `sourceFile` 相对于 dataDir 或使用绝对路径，必须属于已登记输入。xlsx 等二进制来源始终拒绝；文本格式的具体限制见 [记录级修改](./workflows#文本数据源的记录级修改)。写回的取消是协作式的：保存前停止，已经开始替换文件的批次允许完成，不强杀写入进程。

结果把后端 JSON 放入 `report`；外层 `ok` 同时尊重进程退出码与 `report.ok`。已有结构化报告时不重复返回完整 stdout；日志回退有长度上限并披露截断。应继续检查 `validation` 和业务结果中的跳过、受阻、分页、截断及分析完成标记。

查询/参数详情见 [Agent CLI](./agent-cli)，差异与预览语义见 [变更工作流](./workflows)。
