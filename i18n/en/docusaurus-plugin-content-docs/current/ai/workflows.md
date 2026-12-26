---
sidebar_position: 6
---

# Semantic differences and in-memory previews

Snapshot format version 1 contains the compiled schema, execution scope, parsed table
records, source maps and explicit reference edges. `SemanticDiff.ReadSnapshot` accepts
a raw snapshot or the `result` of an Agent snapshot response.

`SemanticDiff.Compare` reports `scope`, `schema`, `added`, `removed`, `modified` and
`tags` changes. It pairs map rows by their primary key and union-index list rows by
their complete index tuple. Independently unique multi-index lists pair by their first
index. Singleton rows have a fixed identity. Lists without indexes use row positions;
their reordering is therefore a data change. Key changes become removal/addition.
Changing an index definition prevents pairing across the two table definitions.

Keyed row reordering, object property ordering, nonordered map ordering and set ordering
do not cause data differences. Ordered maps and lists preserve order. Schema comparison
includes effective types, validators, indexes and export decisions, excluding comments
and source paths. Scope changes are explicit and counted. Each field change has a JSON
Pointer, old/new existence flags, values and available sources. A limit (1..10000) bounds
returned details, while total/omitted counts remain exact.

`ChangePreview.Run` copies the effective parsed snapshot, applies up to 1000 operations,
then reparses all effective records through the JSON loader, rebuilds table indexes and
runs validators. It never writes input files or invokes output targets.

* `replace`: select exactly one record by key/index and replace an existing JSON Pointer
  (empty pointer replaces the entire object).
* `addRecord`: supply a complete object; index fields are read from it.
* `removeRecord`: select exactly one record; do not specify a field path.

`checkExpected: true` compares the selected current value with `expected`, including
explicit null, before applying that operation. Operations execute in request order.
Unknown fields and operations fail instead of being silently ignored by the JSON loader.
Candidates use the snapshot representation: numeric enums, map pairs, canonical sets and
`$type` for polymorphic values. Newly proposed values carry `source.proposed: true`.

The response distinguishes baseline validation from candidate validation. A failure to
parse/build indexes leaves downstream checks blocked. `candidateParsed`,
`candidateIndexed` and `impactAnalysisCompleted` disclose the achieved stages. Ambiguous
duplicate identities can make semantic pairing unavailable; `diffUnavailableReason`
explains this while retaining the original index diagnostic. A diff of an unparsed
candidate describes the proposed values, rather than claiming they are valid data.

Impacts are direct, declared incoming `ref` edges to changed/removed records. Counts are
independent of detail limits. They include alternative references and are not a proof of
transitive effects in game code, resource bundles or arbitrary custom validation logic.

## CLI entry points

```bash
dotnet Luban.Agent.dll snapshot --conf luban.conf -t all > baseline.json
dotnet Luban.Agent.dll diff --conf luban.conf -t all --baseline baseline.json
dotnet Luban.Agent.dll references --conf luban.conf -t all --table TbItem --key 1001
dotnet Luban.Agent.dll preview --conf luban.conf -t all --changesFile changes.json
```

A reference can match multiple rows through a union subindex. `targetKeys` lists all
candidates and `targetAmbiguous` discloses ambiguity; `targetKey` is supplied only for
a unique match. `resolved` describes target existence and `selected` identifies the
first matching table alternative. Reverse results disclose pagination and total counts.

Example changes.json:

```json
[
  { "op": "replace", "table": "TbItem", "key": 1001, "path": "/price", "value": 50, "checkExpected": true, "expected": 30 },
  { "op": "removeRecord", "table": "TbItem", "key": 1003 }
]
```

After editing source files, validate again before generation. Ordinary strict generation
fails with a nonzero exit code on validation errors; it does not roll back generated files.

See [Agent CLI](./agent-cli) and [structured diagnostics](./schema-json).

## Record writes to text inputs

`RecordEditor.Begin(args, session.SourceFiles)` enables explicit source snapshots before schema and
data loading. The loader reads each input from the captured bytes and records its file,
loader format, input selector and original, unfiltered record ordinal. Snapshots/queries
expose this address as `origin`. Ignored/tag-filtered rows never change these addresses.

`RecordEditor.Run` accepts 1..1000 `RecordEdit` operations. These extend preview operations
(`replace`, `addRecord`, `removeRecord`) with optional `sourceFile` and `sourceSelector`.
Operations select the current effective record by typed key or `recordIndex`; later
operations see key changes/additions/removals made by earlier operations. A replace path
is a JSON Pointer; empty string replaces a whole record object. `checkExpected` guards
the selected old value, including explicit null.

An addition must have an unambiguous destination. `sourceFile` is absolute or relative
to dataDir, and must belong to an already registered table input. A new single-record
file can be created inside an existing directory input. Multiple files/selectors require
an explicit destination. Editing does not modify table registration or schema. Private
input names, missing parent directories, symbolic links and read-only files are rejected.

The first built-in writers support `.json`, `.yml`, `.yaml`, `.xml`, `.csv` and `.tsv`.
Binary sources (including all Excel workbook formats) and other source formats remain
read-only. Static text is not assumed to be reversible merely because it has a text
encoding: Lua programs, Lite streams and Unity assets have no writer in this edition.
CSV/TSV writes require horizontal, single-row records; changed fields must be scalar.
YAML anchors/aliases, merge keys, custom tags and multiple documents are refused.
Structural YAML rewrites containing uncommon implicit scalar types are also refused;
ordinary numbers/booleans and quoted strings retain their types.

Writers implement `ITextDataEditor` and are registered by `TextDataEditorAttribute`.
They receive final net record mutations and return candidate bytes without doing I/O.
Known schema fields merge into the original raw data, retaining tag controls, aliases,
unselected variants and unknown members. JSON/YAML scalar updates patch their source
spans; structural changes can reformat the containing object/array and comments inside
that rewritten container. XML retains surrounding nodes/attributes/comments; replacing
a map or changing a collection's cardinality rebuilds that container. CSV/TSV patches
selected cells/rows. UTF-8 and BOM-marked UTF-16 are supported; legacy encodings are
refused rather than silently converted. Original BOM and newline style are retained.

Before writing, the service:

1. Checks original file hashes and optional `expectedFileHashes` guards.
2. Prepares every text candidate and runs the existing in-memory preview validation.
3. Reloads the candidates through their original loaders using an in-memory overlay,
   recompiles schema and reruns validation/required checks, without output targets.
4. Compares the reloaded effective data with the expected preview to detect writer
   mismatches and unintended changes in other table views.
5. Checks source hashes again, stages all changed files beside their destinations and
   replaces individual files atomically, retaining rollback backups during the batch.

`RecordEditOptions.DryRun` performs all checks without filesystem writes. An unchanged
request returns `noChanges: true`, `applied: false`. A failed validation/guard never starts
the commit. Ordinary commit I/O failures roll back earlier replacements. If concurrent
changes prevent rollback, the error reports recovery backup paths and preserves them.
This is not a crash-durable multi-file database transaction; do not forcibly terminate
the process during commit. Source files modified by this operation are listed with old
and new SHA-256 content hashes for detecting source content changes.

Results include the semantic preview, original/candidate validation, file list,
`dryRun`, `noChanges` and `applied`. `commitState` distinguishes `notStarted`, `committed`,
`rolledBack` and `rollbackIncomplete`; the last sets `recoveryRequired: true`.
Allow the CLI process to finish once file replacement starts. The operation never generates runtime outputs.
Field-invalid data can be repaired if the initial records still parse and index;
initial parse/duplicate-index failures must be corrected before record selection.

```bash
dotnet Luban.Agent.dll edit --conf luban.conf --profile ci --changesFile edits.json --dryRun
dotnet Luban.Agent.dll edit --conf luban.conf --profile ci --changesFile edits.json
```

Use structured stdin requests with `edits` and optional `editOptions`.
A normal call saves; set `editOptions.dryRun: true` to validate and plan without saving.
See [Agent CLI](./agent-cli#record-writes-to-text-inputs) for structured requests.

Candidate parsing/validation uses a child session with independent diagnostics and source overlays; the original dataset and validation report remain unchanged.
