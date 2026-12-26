---
sidebar_position: 1
---

# 更新说明

本文说明 **Luban 5.x** 相对 **4.x 最后一版**的主要变化。

本站默认文档即为 5.x；历史文档见顶部版本下拉里的 **4.x**。

## 一览

| 类别 | 内容 |
|------|------|
| 破坏性 | `--validationFailAsError` → `--strict` |
| 诊断 | 统一 `LubanException` + 中英消息目录；`--locale`；`--errorFormat json` |
| AI | 官方 Skills、`schema-json`、`Luban.Agent` |
| 架构 | `RunSession`（显式执行依赖，独立候选校验，支持并发生成目标） |
| 版本号 | 主版本升至 **5.0.0** |

## 破坏性变更 / 迁移

### 命令行：`--strict` 取代 `--validationFailAsError`

```bash
# 4.x
dotnet Luban.dll ... --validationFailAsError

# 5.x
dotnet Luban.dll ... --strict
```

语义不变：校验失败时以失败退出（退出码 1）。请更新 CI / `gen.bat` / `gen.sh`。

### 面向用户的报错文案可能变化

5.x 将原先散落的 `Exception` / 裸字符串报错收敛为 **`LubanException` + `MessageCatalog`**（内置 `en` / `zh`）。

- 脚本若依赖**精确匹配英文错误字符串**，可能需要改为匹配错误码 / `--errorFormat json` 输出。
- 自定义模块若直接 `throw new Exception(...)` 仍可运行，但推荐改为 `LubanException`，以便走统一本地化与 JSON 诊断。

### 嵌入式宿主（非 CLI）

自定义宿主导入 `src/Luban.Modules.props`，通过显式的 `RunSession` 创建管线并读取诊断：

```csharp
var session = RunSession.Create(options);
session.Config = config;
var pipeline = session.Pipelines.CreatePipeline("default", session);
pipeline.Run(arguments);
var report = session.Validation.Report();
```

旧的环境式 scope、静态 Manager 入口以及当前生成目标已移除。模块通过构造函数接收所需依赖；
校验规则从传入的 `DataValidatorContext` 获取数据、记录和字段位置。生成目标绑定各自的
`CodeTargetContext`，数据目标绑定数据集与选项。依赖旧静态入口的模块需要迁移。
CLI 的参数、JSON 报告和生成结果保持原有约定。源码迁移细节见 `Luban.Core/Pipeline/README.md`。

## 新增能力

### 本地化与严格模式相关 CLI

| 参数 | 说明 |
|------|------|
| `--strict` | 校验失败即失败（原 `--validationFailAsError`） |
| `--locale` | 错误/警告语言：`en` / `zh`（亦支持如 `zh-CN`） |
| `--errorFormat json` | 机器可读诊断输出到 stderr（供 AI / CI） |

详见 [CLI 参考](../reference/cli)。

### AI 工具链

| 组件 | 用途 | 文档 |
|------|------|------|
| `ai/skills/*` | 官方 Agent Skills（加表、schema、排错等） | [Skills](../ai/skills) |
| `-c schema-json` | 导出机器可读 schema（通常不加载数据） | [schema-json](../ai/schema-json) |
| `Luban.Agent` | 独立 CLI：`validate` / `schema` / `list-tables` / `describe` / `capabilities`，stdout 为 JSON | [Agent CLI](../ai/agent-cli) |

AI 接入统一通过 Agent CLI。`help`、`request-schema`、`response-schema` 和 `capabilities` 无须项目配置即可发现命令及其参数与输出约定。

总览见 [AI 支持](../ai/overview)。

### 示例工程构建

`luban_examples/Tools/build-luban.bat`（及 `.sh`）一次编译两个目录：

- `Tools/Luban`
- `Tools/Luban.Agent`

见 [安装与获取工具](../guide/install)。

## 架构改进（对多数用户透明）

- 使用显式 **`RunSession`** 组装执行依赖，构造 `GenerationContext` 不再修改隐藏的当前环境。
- **多个生成目标可并行**；每个目标持有自己的类型映射、命名和模板上下文。
- `Luban.Tests` 覆盖并发执行、目标隔离、模块依赖注入、记录上下文和预览前后状态不变。

二次开发若依赖「全局单例 Manager」或「code target 一定串行」，请按上节宿主说明调整。

## 小改动

- 部分 Scriban 模板（Dart / Golang）将制表符规范为 4 空格，不影响生成语义。

## 相关提交（自 `ce50b05` 之后）

| Commit | 摘要 |
|--------|------|
| `4576423` | `LubanException` + 消息本地化；`--strict` / `--locale` |
| `405c5a2` | 并发 code target（执行依赖现已改为显式传入） |
| `a8f527f` | 版本号 5.0.0 |
| `7ff057f` | 模板缩进规范化 |
| `d7cf6ee` | Skills、`schema-json`、`--errorFormat json` |
| `5498ae5` | 抽出 `Luban.Agent` |

## 相关链接

- [文档怎么读 · 版本说明](../how-to-read)
- [AI 支持概览](../ai/overview)
- [历史 changelog](./changelog)（偏早期按日记录，不含完整 5.x 说明）
