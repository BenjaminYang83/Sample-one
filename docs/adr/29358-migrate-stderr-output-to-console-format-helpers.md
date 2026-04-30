# ADR-29358: Migrate Raw stderr Writes to console.Format* Helpers

**Date**: 2026-04-30
**Status**: Draft
**Deciders**: Unknown

---

## Part 1 — Narrative (Human-Friendly)

### Context

The project's `console` package provides a set of `Format*` helpers (`FormatSuccessMessage`, `FormatInfoMessage`, `FormatWarningMessage`, `FormatErrorMessage`, `FormatProgressMessage`, `FormatListItem`) that integrate Lipgloss terminal styling, TTY detection, and consistent icon prefixes into all CLI output written to `os.Stderr`. However, 139 source files across `pkg/cli/` and `pkg/workflow/` were bypassing this abstraction and writing directly to `os.Stderr` via raw `fmt.Fprintf` and `fmt.Fprintln` calls. As a result, a large share of user-facing messages lacked styling, colour, and semantic icons entirely, producing an inconsistent experience depending on which code path executed. The inconsistency also made the codebase harder to audit for UX quality since there was no single layer where output policy was enforced.

### Decision

We will perform a large-scale mechanical migration of all raw `fmt.Fprintf(os.Stderr, ...)` and `fmt.Fprintln(os.Stderr, ...)` call sites in `pkg/cli/` and `pkg/workflow/` to the semantically appropriate `console.Format*` helper (approximately 350 conversions across 56 files). Intentionally plain output — blank separator lines, aligned/tabular blocks, YAML/code snippets, and the internals of `console`/`logger` packages themselves — is explicitly left unchanged. This ensures every user-visible status message passes through the single formatting layer that owns styling and TTY decisions.

### Alternatives Considered

#### Alternative 1: Lint-only enforcement (no backfill)

Add a static-analysis rule (e.g., a custom `go vet` analyser or `golangci-lint` check) that flags new raw-stderr call sites at CI time, without touching existing violations. This approach has zero blast radius and no merge-conflict risk. It was rejected because it does nothing to fix the existing 139 files, leaving the UX inconsistency indefinitely and requiring a separate, larger migration effort later anyway.

#### Alternative 2: Transparent stderr wrapper

Replace `os.Stderr` with a custom `io.Writer` implementation that intercepts all writes and applies formatting automatically. This would require no call-site changes. It was rejected because it cannot distinguish between output that should be styled (status messages) and output that must remain plain (code snippets, YAML blocks, blank lines), making correct behaviour impossible without per-call metadata that the raw write interface cannot carry.

### Consequences

#### Positive
- All user-facing status messages in the CLI now receive consistent Lipgloss styling, TTY detection, and semantic icons regardless of which code path produces them.
- Semantic intent (success, warning, error, progress) is encoded at each call site, making the codebase easier to audit for UX policy and enabling future theming changes in a single place.

#### Negative
- The migration touches ~350 call sites across 56 files, creating a large diff with elevated merge-conflict risk for any concurrent in-flight branch.
- The "leave plain output unchanged" rule requires case-by-case human judgment; there is no automated way to verify every exclusion was intentional, so edge cases may have been missed or over-included.

#### Neutral
- The `console` package becomes a hard dependency of every file previously using raw stderr writes; this is already the case for a majority of the codebase.
- Downstream integration tests that assert exact stderr content (including lack of ANSI escapes) may need updating for the newly styled call sites.

---

## Part 2 — Normative Specification (RFC 2119)

> The key words **MUST**, **MUST NOT**, **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**, and **OPTIONAL** in this section are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

### stderr Output Routing

1. Implementations **MUST** route all user-facing status messages destined for `os.Stderr` through one of the `console.Format*` helpers (`FormatSuccessMessage`, `FormatInfoMessage`, `FormatWarningMessage`, `FormatErrorMessage`, `FormatProgressMessage`, `FormatListItem`) rather than writing raw strings via `fmt.Fprintf(os.Stderr, ...)` or `fmt.Fprintln(os.Stderr, ...)`.
2. Implementations **MUST NOT** add new raw `fmt.Fprintf(os.Stderr, ...)` or `fmt.Fprintln(os.Stderr, ...)` call sites in `pkg/cli/` or `pkg/workflow/` for user-facing status messages.
3. Implementations **SHOULD** select the helper whose name matches the semantic intent of the message (e.g., `FormatErrorMessage` for failure states, `FormatProgressMessage` for in-flight operations).
4. Implementations **MAY** write plain strings directly to `os.Stderr` for content that is intentionally unformatted: blank separator lines, aligned/tabular output blocks, YAML snippets, embedded code blocks, and output produced within the `console` or `logger` packages themselves.

### Helper Selection

1. Implementations **MUST** use `FormatSuccessMessage` for messages that signal the completion of an operation or a positive outcome.
2. Implementations **MUST** use `FormatErrorMessage` for messages that signal a failure or error state.
3. Implementations **SHOULD** use `FormatWarningMessage` for cautions or non-fatal issues that require user attention.
4. Implementations **SHOULD** use `FormatInfoMessage` for general status, guidance, and informational output that does not fit a more specific category.
5. Implementations **MAY** use `FormatProgressMessage` for messages describing an in-flight or ongoing operation.
6. Implementations **MAY** use `FormatListItem` for bullet-list entries.

### Conformance

An implementation is considered conformant with this ADR if it satisfies all **MUST** and **MUST NOT** requirements above. Specifically: no new raw `fmt.Fprintf(os.Stderr, ...)` or `fmt.Fprintln(os.Stderr, ...)` calls are introduced for user-facing status messages in `pkg/cli/` or `pkg/workflow/`, and all such messages pass through a `console.Format*` helper. Failure to meet any **MUST** or **MUST NOT** requirement constitutes non-conformance.

---

*This is a DRAFT ADR generated by the [Design Decision Gate](https://github.com/github/gh-aw/actions/runs/25181238397) workflow. The PR author must review, complete, and finalize this document before the PR can merge.*
