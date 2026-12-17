<!-- ff-assisted -->
# API Documentation

## REST APIs

N/A — `dry4csharp` is a local .NET console application. The supplied source, project files, README, and decisions describe no HTTP endpoints or network service.

## Internal APIs

### Command-line interface (`dry4csharp`)

- **Methods**: `dotnet run --project src/Dry4CSharp -c Release -- [options] [file-or-directory ...]`; direct executable entry point `Dry4CSharp.Main(string[] args)`; testable dispatch `Dry4CSharp.Run(string[] args)`.
- **Parameters**: Optional `--threshold N` (default `0.82`), `--min-lines N` (default `4`), `--min-nodes N` (default `20`), `--format text|edn` (default `text`), `--edn`, `--text`, `--help`/`-h`, then file/directory paths. If no path is supplied, `src` is scanned. Directory paths are recursively expanded to `.cs` files; nonexistent and non-`.cs` paths are ignored per the design contract.
- **Return Types**: `Main` and `Run` return an integer exit code. `0` indicates help or successful output; `2` indicates an unknown format; exceptions reaching `Main` are written to stderr and return `1`. Reports go to stdout.

### `Options`

- **Methods**: `Options.Defaults() : Options`; `Options.Parse(params string[] args) : Options`.
- **Parameters**: `args` contains CLI tokens. Recognized value options are `--threshold`, `--min-lines`, `--min-nodes`, and `--format`; `--edn`, `--text`, `--help`, and `-h` are switches. Unrecognized tokens are paths. Missing option values and malformed numbers throw.
- **Return Types**: Immutable `Options` with `Paths : IReadOnlyList<string>`, `Threshold : double`, `MinLines : int`, `MinNodes : int`, `Format : string`, and `Help : bool`.

### `CSharpDuplicateFinder`

- **Methods**: `FindDuplicates() : IReadOnlyList<Candidate>`; `FindDuplicates(Options options) : IReadOnlyList<Candidate>`.
- **Parameters**: Optional `Options` controls source paths, threshold, minimum declaration lines, and minimum normalized node count. A null options value is rejected.
- **Return Types**: Candidates meeting the threshold, sorted by descending score and then by left/right file and start line. Overlapping candidate ranges in the same file are excluded. Parse trees containing error diagnostics fail fast.

### `CSharpNormalizer`

- **Methods**: `Normalize(SyntaxNode node) : NormalizedNode`.
- **Parameters**: A non-null Roslyn syntax node representing a candidate subtree.
- **Return Types**: A normalized structural tree. Identifier-name and literal-expression children are dropped; syntax tags, selected markers, and retained child structure form the result.

### `NormalizedNode`

- **Methods**: Constructor `NormalizedNode(string tag, IReadOnlyList<NormalizedNode> children)`; `Fingerprints() : ISet<string>`; `ToFingerprint() : string`.
- **Parameters**: A tag and ordered child nodes; `children` must not be null.
- **Return Types**: `Tag` and `Children` expose the normalized shape; `NodeCount` returns this node plus all descendants; fingerprint methods return a subtree fingerprint string and the ordinally ordered set of all subtree fingerprints.

### Output formatters on `Dry4CSharp`

- **Methods**: `PrintText(IReadOnlyList<Candidate> candidates) : void`; `FormatCandidate(Candidate candidate) : string`; `ToEdn(IReadOnlyList<Candidate> candidates) : string`.
- **Parameters**: Candidate list or single candidate; null inputs are rejected. Text uses two-decimal scores and file/line ranges. EDN reports raw scores, both locations, and both node counts.
- **Return Types**: `PrintText` writes to stdout; `FormatCandidate` returns one text block; `ToEdn` returns the complete EDN document. Empty results produce the documented empty-result text or `{:candidates []}`.

## Data Models

### `Options`

- **Fields**: `Paths` (scan inputs), `Threshold` (minimum Jaccard similarity), `MinLines` (minimum candidate source lines), `MinNodes` (minimum normalized nodes), `Format` (`text` or `edn` at dispatch), and `Help` (help requested).
- **Relationships**: Consumed by `Dry4CSharp` and `CSharpDuplicateFinder`.
- **Validation**: Paths are copied into a read-only-list-facing property; null paths/argument arrays are rejected. Defaults are threshold `0.82`, 4 lines, 20 nodes, text output, and path `src`. Numeric parsing is invariant-culture. Unknown format is handled during output dispatch with exit code 2.

### `Candidate`

- **Fields**: `Score` (Jaccard similarity), `Left` and `Right` (`Location`), `LeftNodes` and `RightNodes` (normalized node counts).
- **Relationships**: Produced by `CSharpDuplicateFinder`; locations identify the paired source ranges.
- **Validation**: Created for qualifying, non-overlapping pairs; the supplied evidence does not define additional constructor-level validation.

### `Location`

- **Fields**: `File` (source path), `StartLine`, and `EndLine` (1-based inclusive line range).
- **Relationships**: Used by each side of a `Candidate` and by output formatters.
- **Validation**: Line values are derived from Roslyn line positions with one added for 1-based output. The record itself has no explicit validation rules in the supplied source.

### `NormalizedNode`

- **Fields**: `Tag` (Roslyn syntax type name with `Syntax` suffix removed or a marker), and ordered `Children`.
- **Relationships**: Recursively composes the normalized syntax representation used by the finder.
- **Validation**: A null child list is rejected and copied on construction. Node count is recursive. Fingerprints use ordinal comparison; names and literal values are excluded according to the normalization rules.
