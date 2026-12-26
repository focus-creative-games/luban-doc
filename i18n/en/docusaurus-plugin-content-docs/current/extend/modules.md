---
sidebar_position: 3
---

# Adding a source module

For a new rule in an existing module, add a validator with a unique attribute such as
`[Validator("item-id")]` to `Luban.DataValidator.Builtin`. Rebuild both hosts.

For a separate project:

1. Create `src/GameRules/GameRules.csproj` targeting the same .NET version as Core. Reference `Luban.Core` and add the project to `src/Luban.sln`.
2. Add `<LubanModule Include="GameRules" />` to the module list in `src/Luban.Modules.props`. Keep the folder, project and assembly names identical.
3. Implement the behaviour and annotate the class. See `RangeValidator` for an example.
4. Build with `dotnet build src/Luban.sln -c Release`. Test a passing and failing record in both CLIs. Deploy the full build output.

The list supplies project references for both hosts and the tests. Core scans only itself and those named assemblies. Copying another DLL beside the executable or loading it in the host does not register its behaviours.

Embedded hosts can import the same props file. A missing listed assembly causes session creation to fail.
