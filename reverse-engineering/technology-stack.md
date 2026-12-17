<!-- ff-assisted -->
# Technology Stack

> Versions are taken from the supplied project/configuration files and NuGet lock files, or from `_recon.md` where indicated.

## Languages

| Language | Version | Usage / proportion |
|----------|---------|--------------------|
| C# | `LangVersion` is `latest`; target framework `net8.0` | Application and tests; 7 application files and 8 test files per `_recon.md`. |
| XML | MSBuild project/targets format | Two project files and two shared `.targets` files define build configuration and package references. |
| JSON | Versioned JSON configuration/lock format | `global.json` selects the SDK; each project has a NuGet `packages.lock.json`. |
| YAML | Version not applicable | CI workflow configuration is identified in `_recon.md`. |
| Markdown | Version not applicable | Documentation and repository guidance, as described in `_recon.md`. |

## Frameworks & Libraries

| Framework / library | Version | Purpose |
|---------------------|---------|---------|
| .NET | `8.0` (`net8.0`) | Runtime target for both solution projects. |
| Microsoft.CodeAnalysis.CSharp (Roslyn) | `4.14.0` | Parses and traverses C# syntax trees for structural comparison. |
| Microsoft.CodeAnalysis.NetAnalyzers | `9.0.0` | .NET code-quality analysis, included by shared build targets. |
| StyleCop.Analyzers | `1.2.0-beta.556` | C# style analysis, included by shared build targets. |
| Microsoft.CodeAnalysis.BannedApiAnalyzers | `3.3.4` | Banned API analysis, included by shared build targets. |

## Data Stores & Platforms

N/A — no database, warehouse, queue, cache, object storage, or external data platform is declared in the supplied project manifests; `_recon.md` also reports no external service or database integration.

## Infrastructure & Hosting

N/A — the supplied evidence defines a console executable and identifies CI, but does not identify a runtime hosting or deployment platform.

## Build, CI/CD & Tooling

| Tool | Version | Purpose |
|------|---------|---------|
| .NET SDK | `8.0.406`; `latestFeature` roll-forward | SDK selection in `global.json`; builds the `net8.0` solution. |
| MSBuild | Provided by the selected .NET SDK; standalone version not specified | Evaluates project files and shared targets. |
| NuGet | Version not separately specified | Restores project dependencies; lock-file generation is enabled in shared targets. |
| GitHub Actions | Runner/tool versions not specified in the supplied evidence | CI platform; `_recon.md` reports restore, Release build, tests with coverage, and coverage artifact upload. |

## Testing Tools

| Tool | Version | Purpose |
|------|---------|---------|
| xUnit | `2.5.3` | Unit, parity, and smoke test framework. |
| xunit.runner.visualstudio | `2.5.3` | Runs xUnit tests through the .NET test platform. |
| Microsoft.NET.Test.Sdk | `17.8.0` | .NET test execution infrastructure. |
| FluentAssertions | `7.0.0` resolved; declared range `[7.0.0, 8.0.0)` | Assertion library; lock file resolves the permitted 7.x line to `7.0.0`. |
| coverlet.collector | `6.0.0` | Collects test coverage. |
| xunit.analyzers | `1.15.0` | Analyzers for xUnit tests. |
| FluentAssertions.Analyzers | `0.34.1` | Analyzers for FluentAssertions usage. |

## Environments

N/A — the supplied evidence configures Debug and Release solution configurations but does not define separate deployed environments or environment-specific parameters/targets.

## Security & Observability

- **Secrets / access**: Unknown — no secrets or access-management configuration is present in the supplied evidence.
- **Monitoring / logging**: CLI output is written to standard output and errors to standard error; the supplied evidence does not show a monitoring or telemetry integration.