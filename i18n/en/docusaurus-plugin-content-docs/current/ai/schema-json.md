---
sidebar_position: 4
---

# Compiled schema and structured diagnostics

## Schema JSON version 3

```bash
dotnet Luban.dll --conf luban.conf -t all -c schema-json -x outputCodeDir=./schema-out
```

The default output is `schema-out/schema.json`. Change the filename with
`-x schema-json.outputFile=my-schema.json`. This code target compiles schema without
loading table data, unless data loading is otherwise requested or required.

Version 3 retains each field's original `type` and adds `resolvedType`: kind,
nullability, the full bean/enum definition name, effective tags, nested element/key
types and compiled validators. Reference validators expose resolved target tables,
indexes and optional-default settings. Fields include selected variants, export
decisions and available definition sources. Tables include resolved value types,
index fields and union-index metadata.

```json
{
  "version": 3,
  "target": "all",
  "tables": [{ "fullName": "TbItem", "resolvedValueType": "Item", "mode": "map", "indexes": ["id"] }],
  "beans": [{ "fullName": "Item", "fields": [{ "name": "id", "type": "int", "resolvedType": { "kind": "int", "nullable": false, "validators": [] } }] }]
}
```

Agent schema inspection includes nonexported definitions and marks export decisions;
the `schema-json` code target retains its exported-definition scope. Definition sources
normally identify files/sheets, not invented field line numbers.

## Structured errors and execution evidence

```bash
dotnet Luban.dll --conf luban.conf -t all -f --strict --errorFormat json -x outputSaver=null
dotnet Luban.Agent.dll validate --conf luban.conf -t all --requireChecks type,index,ref,path --maxDiagnostics 500
```

The main CLI writes `DiagnosticReport` JSON to stderr on success and failure. Agent
writes one `AgentResult` to stdout. Both include `errors` and `validation` evidence.

| Error field | Meaning |
| --- | --- |
| `severity`, `category`, `code`, `rule` | Severity, category, stable error key and rule name |
| `table`, `recordKey`, `recordIndex` | Table, typed index keys and effective row ordinal |
| `fieldPath`, `actualValue`, `expected` | Field, actual value and constraint |
| `source`, `relatedLocations` | Original file/sheet/cell/JSON path and related duplicate-key locations |
| `file`, `location`, `message` | Compatibility locations and readable message |

Built-in validators directly report concrete failures such as
`error.validator.range.out_of_range`, rather than only `validation_fail`.
Diagnostic `fieldPath` retains Luban field notation; query/diff/preview paths are
JSON Pointers. Source `precision` describes available granularity and `proposed`
identifies values changed in a preview. Compound Excel values can share their containing
cell. JSON sources retain actual alias/variant property selection.

`validation.checks` covers schema, type, index, ref, range, size, set, regex,
not-default, path and text, plus declared custom rules.

| Status | Meaning |
| --- | --- |
| `passed` | Applicable checks ran without failures or skipped invocations |
| `failed` | A constraint failed |
| `error` | Validator/provider execution failed |
| `skipped` | For example an unchecked row, missing resource root or missing text provider |
| `blocked` | A prerequisite failed, or data was not loaded |
| `notApplicable` | Rule not declared or no applicable values |

Each check reports executed/skipped/failure counts and a `unit`. Schema counts
compilations, type counts successfully parsed tables, index includes table index
construction and collection index validation, and field validators count invocations.
Nested values are visited once. `completed` means field validation traversal finished;
`validationPassed` does not imply that skipped checks ran.

## Scope, required checks and truncation

`validation.scope` records configuration, tool version, profile, schema collector,
target/groups, requested/loaded/exported tables, variants, tags, time zone, resource/text
settings and loaded/filtered/validated/unchecked row counts. Tag filtering precedes
index/field validation; ignored rows are discarded by loaders. This is execution
evidence, not immutable input-content attestation.

`--requireChecks` (or `validation.requiredChecks` xarg / profile `requiredChecks`)
requires every named check to reach `passed`. Unknown, inapplicable, skipped, blocked
and failed checks do not satisfy it. Missing checks appear in `requiredChecksMissing`,
produce errors and fail the process. The main CLI enforces this without `--strict`;
the default pipeline also suppresses subsequent output targets.

Schema-only calls leave data checks incomplete. A shared profile requiring data checks
therefore fails schema-only inspection; use an explicit `requiredChecks: []` override
for that call. Custom pipelines only receive evidence they actually report.

`maxDiagnostics` defaults to 1000 and must be positive. The detail limit never stops
failure counting: total/omitted counts and `truncated` disclose omissions. Retained
details use deterministic table/key/field ordering. Individual data files may stop at
their first invalid row; other available worker exceptions are collected, and dependent
checks remain blocked.

Custom validators should use `DataValidatorContext.Fail` for details. Legacy
`LogValidatorFail` produces a generic custom-rule failure; arbitrary logger messages
cannot be reconstructed into full diagnostics.

See [Agent CLI](./agent-cli), [MCP](./mcp) and [change workflows](./workflows).
