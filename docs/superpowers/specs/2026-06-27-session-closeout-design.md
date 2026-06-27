# session-closeout — Design

**Date:** 2026-06-27
**Author:** Syed Muhammed Hassan Ali

## Problem

MethodForge captures recurring engineering judgment as reusable skills, but has no skill for the *end* of a session. Decisions, open threads, and next steps evaporate when a work block ends — the most community-requested missing pattern (the "/close" skill). Without it, judgment does not compound across sessions.

## Goal

Add a tool-agnostic judgment skill that turns the end of a working session into one structured, reproducible handoff document.

## Approach

A pure prose skill (no scripts), matching the repo's existing convention: one folder, lean `SKILL.md`. Tool-agnostic — no memory-system or git assumptions — so it works across Codex and Claude Code.

### Output

A single markdown handoff with five buckets: Decisions (+ rationale), Completed (verified vs claimed), Open Threads, Next Steps (concrete/ordered), Evidence. Fact-vs-assumption marking borrowed from `living-artifacts`.

### Trigger

Router-style `description` firing on stopping-point phrases ("wrap up", "close out", "handoff", "end of day"). Explicitly excludes mid-session summaries.

## Out of Scope (YAGNI)

- Persistent memory writes (ties skill to specific runtimes).
- Git commit of the handoff (assumes a repo; not all sessions are).
- Bundled scripts (this is judgment, not deterministic work).

## Cross-links

- `[[living-artifacts]]` — fact-vs-assumption + snapshot discipline.
- `[[messaging-framework]]` — communication baseline.

## Discoverability

`README.md` Included Skills table is generated; run `./scripts/update-readme.sh` to regenerate rather than hand-editing.
