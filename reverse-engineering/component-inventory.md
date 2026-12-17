<!-- ff-assisted -->
# Component Inventory

> Component counts below are copied from `_recon.md`; a component is one project (`.csproj`), not one file.

## Application Packages

- `Dry4CSharp` - .NET console application component (`src/Dry4CSharp/Dry4CSharp.csproj`); performs C# structural duplicate detection and emits text or EDN results.

## Infrastructure Packages

N/A — the supplied solution and project evidence contain no infrastructure-as-code or deployment project.

## Shared Packages

N/A — there is no separate shared library project. Shared MSBuild targets configure the two projects but are not independently counted as packages/components.

## Test Packages

- `Dry4CSharp.Tests` - Unit/parity/smoke test component (`tests/Dry4CSharp.Tests/Dry4CSharp.Tests.csproj`); references the application project and uses xUnit with FluentAssertions.

## Inventory by Component Type

| Component type | Count | Notes |
|----------------|-------|-------|
| Application project | 1 | `src/Dry4CSharp/Dry4CSharp.csproj` |
| Infrastructure project | 0 | No infrastructure project is present in the solution evidence. |
| Shared library project | 0 | No separate shared library project is present in the solution. |
| Test project | 1 | `tests/Dry4CSharp.Tests/Dry4CSharp.Tests.csproj` |

## Totals

| Type | Count |
|------|-------|
| Application | 1 |
| Infrastructure | 0 |
| Shared | 0 |
| Test | 1 |
| **Total** | **2** |