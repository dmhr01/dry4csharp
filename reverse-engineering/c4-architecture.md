<!-- ff-assisted -->
# C4 Architecture Model

> Follows [C4 model](https://c4model.com/). All diagrams use Mermaid C4 syntax.

## Level 1: System Context

```mermaid
C4Context
  title System Context - dry4csharp
  Person(user, "Developer or automation", "Invokes the local duplicate-detection command and consumes its report.")
  System(dry4csharp, "dry4csharp", "Finds candidate structural duplicates in C# source files.")
  System_Ext(files, "Local file system", "Provides source files and directories selected by command-line paths.")
  Rel(user, dry4csharp, "Runs with options and paths")
  Rel(dry4csharp, files, "Enumerates and reads .cs files")
  Rel(dry4csharp, user, "Writes text or EDN to stdout; errors to stderr")
```

| Element | Type | Description |
|---------|------|-------------|
| Developer or automation | Person | Supplies options/paths and receives the command result. |
| dry4csharp | System | .NET command-line duplicate-code candidate detector. |
| Local file system | External system | Source of input `.cs` files; no database or remote service is identified. |

## Level 2: Containers

```mermaid
C4Container
  title Containers - dry4csharp
  Person(user, "Developer or automation", "Runs the command or test suite.")
  System_Boundary(product, "dry4csharp solution") {
    Container(app, "Dry4CSharp", "C# / .NET 8 console executable", "Scans C# syntax and emits text or EDN candidate reports.")
    Container(tests, "Dry4CSharp.Tests", "C# / xUnit test project", "Exercises the application through a project reference; not deployed with the runtime.")
  }
  System_Ext(files, "Local file system", "Supplies C# source files.")
  Rel(user, app, "Invokes with CLI arguments")
  Rel(app, files, "Reads .cs source files")
  Rel(app, user, "Writes report and diagnostics")
  Rel(user, tests, "Runs dotnet test")
  Rel(tests, app, "References and verifies")
```

| Container | Technology | Type | Purpose |
|-----------|-----------|------|---------|
| Dry4CSharp | C#, .NET 8, Roslyn `Microsoft.CodeAnalysis.CSharp` 4.14.0 | Production executable | Parses C# source, computes structural similarity, and formats reports. |
| Dry4CSharp.Tests | C#, `net8.0`, xUnit test stack from shared test targets | Test project | Tests the application via a direct project reference; test-only component. |

## Level 3: Components

### Dry4CSharp executable

```mermaid
C4Component
  title Components - Dry4CSharp executable
  Container_Boundary(app, "Dry4CSharp") {
    Component(entry, "Dry4CSharp", "C#", "CLI entry point, argument dispatch, exit codes, and text/EDN formatting.")
    Component(options, "Options", "C#", "Parses paths, thresholds, candidate-size limits, output format, and help.")
    Component(finder, "CSharpDuplicateFinder", "C# / Roslyn", "Discovers files and candidates, parses syntax, scores pairs, and orders results.")
    Component(normalizer, "CSharpNormalizer", "C# / Roslyn", "Normalizes syntax subtrees and strips names and literal values.")
    Component(node, "NormalizedNode", "C#", "Represents normalized structure and produces node counts and fingerprints.")
    Component(models, "Candidate and Location", "C# records", "Carries match scores, node counts, paths, and line ranges.")
  }
  System_Ext(files, "Local file system", "C# source input")
  Rel(entry, options, "Parses arguments")
  Rel(entry, finder, "Runs analysis")
  Rel(finder, files, "Enumerates and reads .cs files")
  Rel(finder, normalizer, "Normalizes each candidate")
  Rel(normalizer, node, "Builds normalized tree")
  Rel(normalizer, finder, "Returns normalized candidate")
  Rel(finder, models, "Creates sorted match results")
  Rel(entry, models, "Formats candidates")
```

| Component | Technology | Responsibility |
|-----------|-----------|----------------|
| Dry4CSharp | C# / .NET | CLI orchestration, help, output formatting, and exit-code mapping. |
| Options | C# | Immutable parsed command settings with defaults and path fallback. |
| CSharpDuplicateFinder | C# / Roslyn | File expansion, syntax parsing, candidate-root traversal, threshold filtering, pairwise Jaccard calculation, overlap exclusion, and stable ordering. |
| CSharpNormalizer | C# / Roslyn | Retains syntax shape and selected markers while dropping identifier-name and literal-expression nodes. |
| NormalizedNode | C# | Stores a tag/children tree and derives recursive node count and ordered subtree fingerprints. |
| Candidate and Location | C# records | Result and inclusive source line-range values. |

## Level 4: Code (selective)

The following types are architecturally central to the documented processing path; this is a type relationship view, not a complete class inventory.

```mermaid
classDiagram
  class Dry4CSharp {
    +Main(args) int
    +Run(args) int
    +PrintText(candidates) void
    +FormatCandidate(candidate) string
    +ToEdn(candidates) string
  }
  class Options {
    +IReadOnlyList~string~ Paths
    +double Threshold
    +int MinLines
    +int MinNodes
    +string Format
    +bool Help
    +Defaults() Options
    +Parse(args) Options
  }
  class CSharpDuplicateFinder {
    +FindDuplicates() IReadOnlyList~Candidate~
    +FindDuplicates(options) IReadOnlyList~Candidate~
  }
  class CSharpNormalizer {
    +Normalize(node) NormalizedNode
  }
  class NormalizedNode {
    +string Tag
    +IReadOnlyList~NormalizedNode~ Children
    +int NodeCount
    +Fingerprints() ISet~string~
    +ToFingerprint() string
  }
  class Candidate {
    +double Score
    +Location Left
    +Location Right
    +int LeftNodes
    +int RightNodes
  }
  class Location {
    +string File
    +int StartLine
    +int EndLine
  }
  Dry4CSharp ..> Options : parses
  Dry4CSharp ..> CSharpDuplicateFinder : invokes
  CSharpDuplicateFinder *-- CSharpNormalizer : owns
  CSharpDuplicateFinder ..> Options : consumes
  CSharpDuplicateFinder ..> Candidate : produces
  CSharpNormalizer ..> NormalizedNode : creates
  Candidate *-- Location : left and right
```
