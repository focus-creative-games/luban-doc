---
sidebar_position: 3
---

# 新增源码模块

如果只想增加一条校验规则，可以直接在 `Luban.DataValidator.Builtin` 中添加校验器，用 `[Validator("item-id")]` 声明唯一的规则名，然后重新编译。

如果希望单独维护一个项目，可以按以下步骤添加。

1. 创建 `src/GameRules/GameRules.csproj`，使用与 Core 相同的 .NET 版本，引用 `Luban.Core`，并将项目加入 `src/Luban.sln`。
2. 在 `src/Luban.Modules.props` 的模块清单里添加 `<LubanModule Include="GameRules" />`。目录名、项目名和程序集名保持一致。
3. 实现所需的 Behaviour，在类上标注对应特性。校验器可参考 `RangeValidator`。
4. 运行 `dotnet build src/Luban.sln -c Release`。分别用普通 CLI 和 Agent CLI 测试一条通过和一条失败的记录，再部署完整构建产物。

两个 CLI 和测试项目共用这份清单生成项目引用。Core 只扫描自身和清单中的程序集。将额外 DLL 放入程序目录，或由宿主提前加载，都不会自动注册其中的 Behaviour。

嵌入式宿主也可以导入同一份 props 文件。缺少清单内的程序集时，会话创建会失败。
