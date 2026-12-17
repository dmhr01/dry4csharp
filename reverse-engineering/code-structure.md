<!-- ff-assisted -->
# Code Structure

## Build System

- **Type**: .NET SDK-style solution using MSBuild and NuGet.
- **Config files**: `dry4csharp.sln`, `global.json`, `src/Dry4CSharp/Dry4CSharp.csproj`, `tests/Dry4CSharp.Tests/Dry4CSharp.Tests.csproj`, `Dry4CSharp.Common.targets`, `Dry4CSharp.Tests.Common.targets`, and one `packages.lock.json` per project.
- `global.json` selects SDK `8.0.406` and permits `latestFeature` roll-forward. Both projects target `net8.0`.
- Shared targets centralize nullable/implicit-using/language settings, analyzers, warning policy, product and assembly metadata, and lock-file restore. Test-specific targets add test package references and shared test imports.

## Directory Layout

Direct-file counts below are copied verbatim from `_recon.md`; they are a recon snapshot and are non-additive. Generated, archived, and reverse-engineering output paths were excluded by the recon method.

| Directory | Purpose | Approx. files |
|-----------|---------|---------------|
| `.` | Solution, SDK/NuGet/build settings, README, license, and agent instructions | 11 |
| `.github/` | Repository agent, skill, and workflow configuration | 2 |
| `.github/agents/` | Agent guidance | 4 |
| `.github/skills/` | Repo-local skills | 3 |
| `.github/workflows/` | CI workflow | 1 |
| `docs/` | Decisions and meta-design | 2 |
| `docs/features/` | Feature plans and template | 3 |
| `reverse-engineering/` | Generated reverse-engineering output; excluded from source-inventory counts | 0 counted |
| `src/` | Application project container | 0 |
| `src/Dry4CSharp/` | Console application and locked package manifest | 9 |
| `tests/` | Test project container | 0 |
| `tests/Dry4CSharp.Tests/` | Unit/parity/smoke tests and locked package manifest | 10 |

## File Inventory

Application files:

- `src/Dry4CSharp/Dry4CSharp.cs` - Public CLI entry point, argument dispatch, text formatting, and EDN serialization.
- `src/Dry4CSharp/Options.cs` - CLI option defaults and parsing.
- `src/Dry4CSharp/CSharpDuplicateFinder.cs` - Enumerates C# inputs, parses syntax trees, selects candidate declarations, computes Jaccard similarity, filters overlaps, and sorts results.
- `src/Dry4CSharp/CSharpNormalizer.cs` - Converts Roslyn syntax into structural nodes while removing names and literal values and adding structural markers.
- `src/Dry4CSharp/NormalizedNode.cs` - Normalized tree representation, node count, and deterministic subtree fingerprints.
- `src/Dry4CSharp/Candidate.cs` - Duplicate match result with score, locations, and node counts.
- `src/Dry4CSharp/Location.cs` - File and inclusive source-line range value.
- `src/Dry4CSharp/Dry4CSharp.csproj` - Executable project targeting `net8.0`, with the Roslyn C# package reference.
- `src/Dry4CSharp/packages.lock.json` - Resolved NuGet dependency versions for the application target framework.

Test files:

- `tests/Dry4CSharp.Tests/CSharpDuplicateFinderTests.cs` - Finder behavior: matching, candidate roots, filtering, overlap handling, and ordering.
- `tests/Dry4CSharp.Tests/CSharpDuplicateFinderParityTests.cs` - Port-parity cases for finder, options, and output behavior.
- `tests/Dry4CSharp.Tests/CSharpNormalizerTests.cs` - Normalization markers, fingerprints, and syntax-shape behavior.
- `tests/Dry4CSharp.Tests/NormalizedNodeTests.cs` - Node counts and deterministic fingerprint behavior.
- `tests/Dry4CSharp.Tests/OptionsTests.cs` - Defaults, flag parsing, help, missing values, and invariant-culture parsing.
- `tests/Dry4CSharp.Tests/OutputTests.cs` - Text/EDN formats, rounding, escaping, and console output.
- `tests/Dry4CSharp.Tests/RunTests.cs` - CLI run results, exit codes, and console streams.
- `tests/Dry4CSharp.Tests/SmokeTests.cs` - Public entry-point type accessibility and shape.
- `tests/Dry4CSharp.Tests/Dry4CSharp.Tests.csproj` - Test project targeting `net8.0` and referencing the application project.
- `tests/Dry4CSharp.Tests/packages.lock.json` - Resolved NuGet dependency versions for the test target framework.

Solution and shared build files:

- `dry4csharp.sln` - Groups the application and test projects under solution folders `src` and `tests` with Debug/Release configurations.
- `global.json` - SDK version and roll-forward selection.
- `Dry4CSharp.Common.targets` - Shared compiler settings, analyzers, warning policy, package lock-file configuration, and analyzer references.
- `Dry4CSharp.Tests.Common.targets` - Test-project properties and xUnit/assertion/coverage dependencies; imports the shared targets.

## File Types

Source and test counts are from `_recon.md`. Configuration counts refer only to the structure evidence files listed above.

| Extension / type | Count | Role |
|------------------|-------|------|
| `.cs` | 15 | Application and test source: 7 application files and 8 test files |
| `.csproj` | 2 | Application and test project definitions |
| `.targets` | 2 | Shared MSBuild configuration for application and tests |
| `.json` | 3 | SDK selection and the two NuGet lock files |
| `.sln` | 1 | Visual Studio/.NET solution definition |

## Design Patterns

### Normalization Pipeline

- **Location**: `CSharpDuplicateFinder` composes `CSharpNormalizer`; `NormalizedNode` supplies fingerprints.
- **Purpose**: Separates syntax-tree scanning and candidate comparison from structural normalization, and represents normalized syntax as a tree before fingerprint comparison.

### Immutable Result and Value Types

- **Location**: `Candidate`, `Location`, and `NormalizedNode` are records; `Options` is a record with read-only properties and a copied path list.
- **Purpose**: Carries match data, source locations, normalized nodes, and parsed options as values rather than mutable shared state.

### CLI Boundary and Format Dispatch

- **Location**: `Dry4CSharp.Main`, `Run`, and the text/EDN formatting methods.
- **Purpose**: Keeps process-level exception/exit handling at the entry point, dispatches format output in `Run`, and exposes formatting operations separately for tests.

### Deterministic Collection and Ordering

- **Location**: `CSharpDuplicateFinder` sorts paths and candidate results; `NormalizedNode.Fingerprints` uses an ordinally sorted set.
- **Purpose**: Makes result ordering and structural fingerprint sets stable for output and comparison.

## Critical Dependencies

### Microsoft.CodeAnalysis.CSharp

- **Version**: `4.14.0` (declared and locked).
- **Usage**: Parses source with Roslyn, traverses C# syntax nodes, identifies candidate declaration kinds, and provides source locations and syntax kinds. The recon describes the use as syntax-only.