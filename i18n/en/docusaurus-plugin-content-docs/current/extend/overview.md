---
sidebar_position: 1
---

# Extension points overview

Edit an existing module or add a source project to the built-in module list.

## Extension map

| Extension point | Role |
|--------|------|
| Pipeline | The full generation pipeline |
| SchemaCollector / SchemaLoader | How schema is collected and parsed |
| DataLoader | New data source formats |
| DataValidator | New validation rules |
| CodeTarget | New language / code-style output |
| DataTarget | New data formats |
| CodeStyle | Naming styles |
| PostProcess | Post-generation processing |
| OutputSaver | Where output is written |
| TextProvider | Localization text sources |

The first session scans only Core and the assemblies listed at build time for behaviour and schema loader attributes.

## Embedded invocation

Import `src/Luban.Modules.props` into your host project, then create a session with `RunSession.Create` and run the pipeline.

## Related links

- [Custom templates](./templates)
- [Adding a source module](./modules)
- [Pipeline overview](../concepts/pipeline)
