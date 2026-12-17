<!-- ff-assisted -->
# Dependencies

## Internal Dependencies

```mermaid
graph TD
    Tests[Dry4CSharp.Tests project] -->|ProjectReference| App[Dry4CSharp application project]
    App -->|composition and calls| Finder[CSharpDuplicateFinder]
    Finder -->|owns and invokes| Normalizer[CSharpNormalizer]
    Normalizer -->|creates| Node[NormalizedNode]
    Finder -->|uses settings and creates results| Models[Options, Candidate, Location]
    Entry[Dry4CSharp CLI] -->|parses| Models
    Entry -->|invokes| Finder
```

The solution has 2 projects/components: 1 application project and 1 test project. The test project references the application project directly. Within the application, the entry point calls `Options.Parse` and `CSharpDuplicateFinder`; the finder owns a `CSharpNormalizer`, which creates normalized nodes. The finder consumes `Options` and creates `Candidate`/`Location` results. These are source-level relationships, not separately deployed services or packages.

### Dry4CSharp.Tests --> Dry4CSharp

- **Type**: Test / compile-time project reference.
- **Reason**: The test project exercises the production executable assembly and its public testable APIs.

### Dry4CSharp --> Microsoft.CodeAnalysis.CSharp

- **Type**: Compile-time and runtime library dependency.
- **Reason**: Roslyn parses C# source into syntax trees; the implementation uses syntax-only parsing and does not use a semantic model.

### Dry4CSharp --> .NET base class library

- **Type**: Runtime framework dependency.
- **Reason**: File/directory access, collections, LINQ, console streams, text formatting, and argument/error handling are provided by the .NET runtime. No additional application package is listed in the supplied project evidence.

## External Dependencies

| Dependency | Version | Purpose | License |
|------------|---------|---------|---------|
| `Microsoft.CodeAnalysis.CSharp` | 4.14.0 | Roslyn C# syntax parser and syntax-tree APIs used by the application. | Not specified in the supplied project evidence. |
| .NET runtime / SDK | `net8.0` target; SDK 8.0.406 per recon | Executes and builds the application; supplies base framework APIs. | Not specified in the supplied project evidence. |
| `coverlet.collector` | 6.0.0 | Collects test coverage in the test project. | Not specified in the supplied project evidence. |
| `FluentAssertions` | `[7.0.0,8.0.0)`; lock resolves 7.0.0 | Test assertions. | Not specified in the supplied project evidence. |
| `Microsoft.NET.Test.Sdk` | 17.8.0 | Test execution infrastructure. | Not specified in the supplied project evidence. |
| `xunit` | 2.5.3 | Test framework. | Not specified in the supplied project evidence. |
| `xunit.runner.visualstudio` | 2.5.3 | Runs xUnit tests through the .NET test platform. | Not specified in the supplied project evidence. |
| `xunit.analyzers` | 1.15.0 | Test-project analyzers. | Not specified in the supplied project evidence. |
| `FluentAssertions.Analyzers` | 0.34.1 | Test-project assertion analyzers. | Not specified in the supplied project evidence. |

### Microsoft.CodeAnalysis.CSharp

- **Version**: 4.14.0, declared in the application project file.
- **Purpose**: Parse source text with `CSharpSyntaxTree.ParseText` and traverse Roslyn syntax nodes/tokens. The project documentation identifies this as the syntax-only JavaParser analog.
- **License**: Not specified in the supplied project evidence; verify package metadata before relying on a license classification.

The supplied evidence identifies no database, network client, external service, or additional application runtime package. Test package versions are declared in `Dry4CSharp.Tests.Common.targets`; license classifications are not established by the supplied project evidence.
