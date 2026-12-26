---
sidebar_position: 1
---

# CLI full reference

```bash
dotnet <path_of_Luban.dll> [args]
```

## Standard arguments

| Argument | Required | Default | Description |
|------|------|------|------|
| `-s, --schemaCollector` | No | default | Schema collector name |
| `--conf` | Yes | | luban.conf |
| `-t, --target` | Conditional | Profile target | May also be supplied by profile/structured settings |
| `-c, --codeTarget` | No | | Can be repeated |
| `-d, --dataTarget` | No | | Can be repeated |
| `-p, --pipeline` | No | default | Pipeline name |
| `-f, --forceLoadTableDatas` | No | false | Load data even without dataTarget |
| `-i, --includeTag` | No | | Mutually exclusive with exclude |
| `-e, --excludeTag` | No | | Exclude record tags |
| `--variant` | No | | `{bean}.{field}={name}`, can be repeated |
| `-o, --outputTable` | No | | Export only specified tables, can be repeated |
| `--timeZone` | No | local | Affects datetime |
| `--customTemplateDir` | No | | Custom template directory |
| `--strict` | No | false | Fail when validation fails (exit code 1) |
| `--locale` | No | system UI language | Locale for error/warning messages: `en` / `zh` (also accepts `zh-CN`, `en-US`, etc.) |
| `--errorFormat` | No | text | Structured `json` reports go to stderr on success and failure |
| `--profile` | No | | Named execution settings from luban.conf |
| `--optionsJson` | No | | Structured profile overrides; see [Agent CLI](../ai/agent-cli) |
| `--requireChecks` | No | | Comma-separated checks that must reach passed |
| `--maxDiagnostics` | No | 1000 | Positive detail limit; full failure counts remain available |
| `-x, --xargs` | No | | Extra options; see [Cascading options xargs table](./cascading-options) |
| `-l, --logConfig` | No | nlog.xml | |
| `-w, --watchDir` | No | | Watch directories and regenerate |
| `-v, --verbose` | No | | |
| `--help` / `--version` | No | | |

Daily usage: [Common CLI](../runtime/cli-common). Full xargs table: [Cascading options xargs table](./cascading-options).
