<!-- ff-assisted -->
# System Architecture

## Overview

`dry4csharp` is a .NET 8 console application that detects candidate duplicate C# code by syntax structure. It accepts file and directory paths, parses `.cs` files with Roslyn in syntax-only mode, selects supported declaration and expression roots, and normalizes their syntax trees. Names and literal values are removed while syntactic shape and selected markers are retained. The tool compares each candidate pair using Jaccard similarity over subtree fingerprints, excludes overlapping candidates in the same file, sorts qualifying matches deterministically, and writes text or EDN to standard output.

The solution contains 2 projects/components: 1 application component and 1 test component. Recon records 7 application C# files and 8 test C# files. The test project references the application; it is not part of the production runtime. The product loads individual C# files and does not load project/solution semantics or build a Roslyn semantic model.

## Architecture Diagram

```mermaid
graph TD
    User[Developer or automation] -->|CLI options and paths| CLI[.NET 8 console application]
    CLI -->|enumerates .cs files| FS[Local file system]
    FS -->|source text| Parser[Roslyn CSharpSyntaxTree]
    Parser -->|syntax trees| Finder[CSharpDuplicateFinder]
    Finder -->|candidate syntax nodes| Normalizer[CSharpNormalizer]
    Normalizer -->|NormalizedNode trees and fingerprints| Finder
    Finder -->|sorted Candidate results| Formatter[Text and EDN formatters]
    Formatter -->|stdout; errors to stderr| User
    Tests[Dry4CSharp.Tests project] -->|project reference and behavioral tests| CLI
```

## Components

### Dry4CSharp console application

- **Purpose**: Parse CLI options, orchestrate duplicate detection, and return the established text/EDN output and exit codes.
- **Dependencies**: `CSharpDuplicateFinder`, `Options`, candidate/location models, .NET file and console APIs, and `Microsoft.CodeAnalysis.CSharp` 4.14.0.
- **Type**: Application.

### CSharpDuplicateFinder

- **Purpose**: Expand paths into `.cs` files; parse and traverse syntax trees; filter candidates by minimum lines and node count; calculate Jaccard similarity; reject overlapping pairs; and sort matches.
- **Dependencies**: Roslyn syntax APIs, `CSharpNormalizer`, `Options`, `Candidate`, and `Location`.
- **Type**: Application / analysis service.

### CSharpNormalizer and NormalizedNode

- **Purpose**: Convert candidate syntax subtrees to normalized structural trees and deterministic subtree fingerprints. The normalizer strips identifier-name and literal-expression nodes, preserves selected structure, and emits markers for attributes, modifiers, operators, primitive types, switch forms, and parenthesized lambdas. `NormalizedNode` counts nodes and returns fingerprints.
- **Dependencies**: Roslyn syntax nodes and tokens; no additional package beyond the application’s Roslyn dependency.
- **Type**: Model / analysis service.

### Options, Candidate, and Location

- **Purpose**: Carry parsed scan settings, a reported pair’s score and node counts, and each source location’s file and inclusive line range.
- **Dependencies**: .NET base types only.
- **Type**: Model.

### Dry4CSharp.Tests

- **Purpose**: Verify the application’s behavior and ported contract.
- **Dependencies**: Project reference to `Dry4CSharp`; test dependencies are managed through the shared test targets.
- **Type**: Test.

## Data Flow

```mermaid
sequenceDiagram
    actor User
    participant CLI as Dry4CSharp
    participant Options as Options.Parse
    participant Finder as CSharpDuplicateFinder
    participant FS as File system
    participant Roslyn as Roslyn parser
    participant Normalizer as CSharpNormalizer
    participant Output as Text or EDN formatter

    User->>CLI: Invoke with options and paths
    CLI->>Options: Parse arguments
    Options-->>CLI: Options (defaults include path src)
    alt help requested
        CLI-->>User: Usage text; exit code 0
    else analysis requested
        CLI->>Finder: FindDuplicates(options)
        Finder->>FS: Expand paths and read .cs files
        loop each sorted source file
            Finder->>Roslyn: ParseText(LanguageVersion.Latest)
            alt syntax error diagnostic
                Roslyn-->>Finder: Diagnostics containing an error
                Finder-->>CLI: Throw parse failure
                CLI-->>User: Exception to stderr; exit code 1
            else valid syntax tree
                Roslyn-->>Finder: Syntax tree
                Finder->>Normalizer: Normalize each candidate root
                Normalizer-->>Finder: Normalized nodes and fingerprints
            end
        end
        Finder->>Finder: Filter, compare pairs, remove overlaps, sort
        Finder-->>CLI: Candidate list
        CLI->>Output: Format selected output
        Output-->>User: Text or EDN on stdout
    end
```

## Integration Points

- **External APIs**: None identified. The application exposes a command-line interface, not a REST or network API.
- **Databases**: None identified; scan inputs and outputs are local files and standard streams.
- **Third-party Services**: None identified. Roslyn is an in-process NuGet library; no external service integration is described in the supplied evidence.

## Infrastructure

- **Stacks/Deployments**: .NET SDK 8.0.406 with `net8.0` application and test projects; build/test through `dotnet` and MSBuild. The application project is an executable. A published single-file deployment is deferred in the design decisions and is not assumed here.
- **Deployment Model**: Local command-line execution against explicitly supplied paths, or `src` when no paths are supplied. Directories are searched recursively for `.cs` files. No server, container, cloud resource, or deployment pipeline is part of the product architecture evidenced here.
