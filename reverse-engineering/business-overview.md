<!-- ff-assisted -->
# Business Overview

## Business Context Diagram

```mermaid
graph TD
    Operator[CLI operator] -->|C# file or directory paths and options| Analyzer[dry4csharp]
    Source[C# source files] -->|syntax| Analyzer
    Analyzer -->|text or EDN candidate report| Findings[Structural match candidates]
    Findings --> Evaluator[Downstream evaluation mechanism<br/>not specified]
    Evaluator -.->|evaluate and reduce duplication| Source
```

The diagram distinguishes the analyzer's confirmed output from the downstream evaluation and
remediation, which the repository does not define as part of this tool.

## Business Description

- **Domain**: back-end (.NET/C# solution)
- **Description**: `dry4csharp` is a command-line tool that identifies candidate duplicate C# code
  across files and directories. It parses C# syntax with Roslyn, selects declarations as candidates,
  normalizes syntax structure so names and literal values do not determine similarity, then compares
  structural fingerprints using Jaccard similarity. Results identify the source file and line range
  for each side of a match and are emitted as text or EDN. The findings are candidates for another
  mechanism to evaluate; the tool does not itself make a business decision about whether code should
  be changed.
- **Key Transactions**:
  - An operator supplies file or directory paths and optional similarity, minimum-line, minimum-node,
    or output-format settings; without paths, the tool scans `src`.
  - The analyzer recursively discovers C# files under supplied directories, parses and compares
    eligible declarations, and reports candidate matches with their score and source locations.
  - A downstream consumer may evaluate reported candidates and decide whether to reduce duplication;
    that consumer and its decision process are not specified by the evidence.
- **Business Dictionary**:
  - **Candidate declaration**: a C# syntax declaration selected for comparison, subject to the
    configured minimum line and normalized-node thresholds.
  - **Normalization**: conversion of a declaration's syntax tree into a structural representation;
    names and literal values are normalized away while syntax shape remains.
  - **Structural fingerprint**: a representation of a normalized syntax node and its descendants,
    collected as a set for comparison.
  - **Jaccard similarity**: the ratio of shared fingerprints to all distinct fingerprints found in
    either candidate; this score is used to report fuzzy structural matches.
  - **Threshold**: the minimum similarity score for a match to be reported; the documented default is
    `0.82`.
  - **Text / EDN report**: the two documented output formats. Reports include file names and line
    ranges; EDN also includes normalized node counts.

## Component Business Descriptions

The recon counts **2 solution projects / components**: one application project and one test project.
This logical-unit count is the number of `.csproj` files in the solution. The application comprises
**1 application component** (`src/Dry4CSharp/Dry4CSharp.csproj`) with **7 application C# files**;
the test suite comprises **1 test component** (`tests/Dry4CSharp.Tests/Dry4CSharp.Tests.csproj`)
with **8 test C# files**. These counts exclude generated and archived paths as recorded in `_recon.md`.

### `Dry4CSharp` application component

- **Purpose**: provide the command-line duplicate-code candidate analysis for C# source files.
- **Responsibilities**: parse command-line options; discover and parse C# files; select and normalize
  candidate declarations; calculate structural fingerprints and pairwise Jaccard similarity; and
  produce text or EDN reports with candidate locations.

### `Dry4CSharp.Tests` test component

- **Purpose**: verify the application's behavior and preserve parity with the Java sibling's
  documented behavior where applicable.
- **Responsibilities**: exercise option parsing, normalization, candidate discovery and comparison,
  report formatting, and CLI outcomes. This is a verification component, not a runtime business
  service.