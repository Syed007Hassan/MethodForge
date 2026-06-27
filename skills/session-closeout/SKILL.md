---
name: session-closeout
description: Close out a working session into a durable, structured handoff so engineering judgment compounds across sessions instead of evaporating. Use when the user signals the end of a work block — "wrap up", "close out", "session summary", "handoff", "what did we do", "pick this up later", "end of day", "hand this off" — and you need to capture decisions made, work completed, open threads, and concrete next steps before context is lost. Not a general mid-session summarizer; it produces a single reproducible handoff document, not memory writes or commits.
---

# Session Closeout

Turn the end of a working session into one structured handoff document. The reader — a teammate or future-you — must be able to resume the work without re-reading the whole transcript or re-deriving lost context.

This skill produces a markdown handoff only. It does not write persistent memory and does not commit to git. It is tool-agnostic.

## When To Use

- The user signals a stopping point: "wrap up", "close out", "handoff", "end of day", "pick this up later".
- A work block is ending and decisions or open threads would otherwise be lost.

## When Not To Use

- Mid-session recap to realign on the current task — that is a short inline summary, not a closeout.
- Producing a polished external artifact (post-mortem, status report) — use `[[living-artifacts]]` directly.

## Scan Procedure

Make one deliberate pass over the session and sort everything into five buckets. Do not invent content to fill a bucket — an empty bucket is a valid finding.

1. **Decisions made** — each choice plus its rationale. Why this option over the alternatives.
2. **Work completed** — what changed. Separate *verified* (you ran it / saw the output) from *claimed* (asserted but unconfirmed).
3. **Open threads** — unresolved questions, blockers, and known risks still in flight.
4. **Next steps** — concrete, ordered, actionable. Not "improve tests" but "add a test for the empty-input case in `parser.py`".
5. **Evidence** — files touched, commands run, links, ticket IDs. The trail to re-derive the above.

## Fact vs Assumption

Apply the `[[living-artifacts]]` discipline: mark anything not directly verified in this session as an assumption, not fact. A handoff that confidently states something false is worse than one that flags the gap. Use the messaging discipline from `[[messaging-framework]]` — concise, no filler, evidence-linked.

## Output Template

Fill this skeleton. Drop a bucket only if it is genuinely empty, and say so.

```markdown
# Session Handoff — <topic> — <YYYY-MM-DD>

## Decisions
- **<decision>** — <rationale; alternative rejected and why>

## Completed
- ✅ Verified: <change> (<how it was verified>)
- ⚠️ Claimed (unverified): <change>

## Open Threads
- <question / blocker / risk>

## Next Steps
1. <concrete, ordered action — file/function level>
2. <…>

## Evidence
- Files: `path/one`, `path/two`
- Commands: `<command run>`
- Links: <ticket / PR / thread>

> Assumptions (unverified at time of writing): <list, or "none">
```

## Worked Example

```markdown
# Session Handoff — auth token refresh — 2026-06-27

## Decisions
- **Refresh tokens stored in httpOnly cookie, not localStorage** — XSS exposure on localStorage outweighed the extra CSRF handling; CSRF mitigated by SameSite=Strict.

## Completed
- ✅ Verified: `refreshToken()` added to `auth/session.ts`, unit test passes (`npm test auth` → 12 passing).
- ⚠️ Claimed (unverified): cookie flags set correctly in prod build — only checked dev config.

## Open Threads
- Token rotation interval not decided (15m vs 60m) — waiting on security review.
- No revocation path yet if a refresh token leaks.

## Next Steps
1. Verify `SameSite`/`Secure` flags in `config/prod.ts`.
2. Add revocation endpoint + denylist lookup in `refreshToken()`.
3. Get rotation interval from security review, then implement.

## Evidence
- Files: `auth/session.ts`, `config/dev.ts`
- Commands: `npm test auth`
- Links: JIRA AUTH-214

> Assumptions (unverified at time of writing): prod cookie flags correct; 15m interval is acceptable.
```
