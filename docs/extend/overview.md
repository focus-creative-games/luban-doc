---
sidebar_position: 1
---

# 扩展点概览

可以直接修改已有模块，也可以新增源码项目，并将它加入内置模块清单。

## 扩展点地图

| 扩展点 | 作用 |
|--------|------|
| Pipeline | 整条生成管线 |
| SchemaCollector / SchemaLoader | 如何收集、解析 schema |
| DataLoader | 新数据源格式 |
| DataValidator | 新校验规则 |
| CodeTarget | 新语言/代码风格输出 |
| DataTarget | 新数据格式 |
| CodeStyle | 命名风格 |
| PostProcess | 生成后处理 |
| OutputSaver | 输出到哪里 |
| TextProvider | 本地化文本源 |

首次创建会话时，Luban 仅扫描 Core 和编译时列出的程序集，按类上的特性注册 Behaviour 和 SchemaLoader。

## 嵌入调用

嵌入式宿主可导入 `src/Luban.Modules.props`，通过 `RunSession.Create` 创建会话后运行管线。

## 相关链接

- [自定义模板](./templates)
- [新增源码模块](./modules)
- [管线概览](../concepts/pipeline)
