<!-- ff-assisted -->
# Test Coverage Analysis

Figures reuse `_recon.md`: **8 test C# files** and **49 `[Fact]`/`[Theory]` methods** across **1 test
project**. The 49 count is test methods, not expanded parameterized theory invocations. CI
configuration proves coverage collection is configured; no generated coverage report or measured
percentage is present in the supplied evidence.

## Coverage Summary

| Metric | Value | Source |
|--------|-------|--------|
| Line coverage | unknown — no measured result supplied | `.github/workflows/ci.yml` configures collection but provides no report or percentage; recon records no result. |
| Branch coverage | unknown — no measured result supplied | `.github/workflows/ci.yml` configures collection but provides no report or percentage; recon records no result. |
| Function coverage | unknown — no measured result supplied | `.github/workflows/ci.yml` configures collection but provides no report or percentage; recon records no result. |

## Test Pyramid

| Level | Count | Status |
|-------|-------|--------|
| Unit | 8 source files; 49 test methods | Present; focused xUnit tests cover core normalization, candidate discovery, options, and output behaviors. |
| Integration | 0 dedicated integration-test files evidenced | The reviewed tests call application types in-process; some exercise finder behavior over temporary files, but no separately identified integration suite is present. |
| E2E | 0 end-to-end test files evidenced | No test launches the built CLI as a separate process in the reviewed test directory. |

```mermaid
graph TD
    E2E["E2E · 0 evidenced"] --> INT["Integration · 0 dedicated files evidenced"]
    INT --> UNIT["Unit · 8 source files"]
```

The evidenced shape is a unit-focused suite, not a fully measured pyramid. The integration and E2E values describe dedicated test files observed in the supplied directory, not proof that no integration-like behavior is exercised: finder tests read temporary source files, and `RunTests` exercises the CLI entry methods in-process.

## Coverage by Area

| Area / module | Tests present | Coverage | Risk if untested |
|---------------|---------------|----------|------------------|
| Structural normalization and fingerprints | Yes — `CSharpNormalizerTests.cs`, `NormalizedNodeTests.cs` | Qualitative evidence present; measured percentage unavailable. Identifier/literal removal, markers, generic structure, node counts, subtree fingerprints, deduplication, and ordering are asserted. | Med — a regression can change duplicate equivalence and candidate scores. |
| Candidate discovery and filtering | Yes — `CSharpDuplicateFinderTests.cs`, `CSharpDuplicateFinderParityTests.cs` | Qualitative evidence present; measured percentage unavailable. Cross-file matches, C# declaration roots, line/node filters, overlap exclusion, ordering, and Java-parity scenarios are tested. | High — this is the primary product behavior. |
| CLI options and defaults | Yes — `OptionsTests.cs`, parity tests | Qualitative evidence present; measured percentage unavailable. Defaults, flags, multiple paths, help, missing values, and invariant-culture numeric parsing are tested. | Med — incorrect parsing changes scan scope or thresholds. |
| Text and EDN output | Yes — `OutputTests.cs`, parity tests | Qualitative evidence present; measured percentage unavailable. Empty/populated output, line ranges, score rounding, separators, and path escaping are tested. | Med — output-format regressions break downstream use and expected CLI behavior. |
| CLI run and exit behavior | Yes — `RunTests.cs`, `SmokeTests.cs` | Partial qualitative evidence; measured percentage unavailable. Help, success, unknown format, malformed numeric input, and entry-point type reachability are checked; separate-process behavior is not evidenced. | Med — exit-code or stream behavior can be externally visible. |
| Filesystem failures, malformed source, and scale | No focused tests evidenced | No coverage result; behavior remains unverified by the supplied tests. | High — failures could abort scans or behave poorly on invalid or large inputs. |

## Coverage Gaps

- Coverage percentages — CI runs `dotnet test` with `--collect:"XPlat Code Coverage"` and uploads `coverage.cobertura.xml`, but missing files are ignored; no generated report or coverage result was supplied, so line, branch, and function coverage remain unknown.
- Separate-process CLI execution — `RunTests.cs` calls `Run` and `Main` in-process; packaging, process exit propagation, and real stdin/stdout/stderr behavior are not evidenced end to end.
- Filesystem and parser failure paths — the tests use temporary directories and valid C# samples, but no focused cases for inaccessible paths, I/O errors, or malformed C# input are evidenced.
- Large-input and performance boundaries — no scale or resource-limit tests are evidenced; no timing-sensitive test is inferred or recommended as a substitute for deterministic behavior checks.

## Business Flow Coverage

| Flow | Covered | Risk |
|------|---------|------|
| Parse C# inputs, normalize syntax, and report structurally matching declarations | Yes — finder and normalizer tests exercise cross-file samples and declaration-root cases. | Medium |
| Apply minimum line/node filters and avoid overlapping candidate pairs | Yes — explicit boundary and overlap tests are present. | Low |
| Configure scan paths and thresholds from CLI arguments | Yes — defaults, parsing, multiple paths, and malformed values are tested. | Medium |
| Render text/EDN output and handle empty results | Yes — exact output strings and escaping are asserted. | Low |
| Run the published CLI as a separate process against real filesystem inputs | Partial — entry methods are tested in-process; a process-level test is not evidenced. | Medium |
| Continue or fail predictably for inaccessible, malformed, or very large input sets | No focused coverage evidenced. | High |

## Recommended Testing Strategy

| Phase | Focus | Rationale |
|-------|-------|-----------|
| 1 | Add deterministic tests for invalid/unreadable paths and malformed source, according to the product's expected failure contract. | These are high-impact input boundaries without focused evidence in the current test suite. |
| 2 | Add a small process-level CLI smoke test for arguments, output streams, and exit codes. | Existing `RunTests` verifies entry methods in-process but not the executable boundary. |
| 3 | Decide whether coverage is a required CI signal; if so, require a report and enforce an agreed threshold. | CI currently collects and uploads Cobertura but ignores missing reports and does not evaluate coverage. |