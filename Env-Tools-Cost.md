# The token cost of an environment mismatch

*A measured case study from one Claude Code session, 2026-07-24.*

An agent session on a Windows workstation (`cleo`) drove a design-research task
against two remote Linux hosts (`kai`, `kubsdb`) over SSH. Both remote hosts use
**fish** as the login shell; the agent's default assumption was POSIX `sh`/bash.

This document estimates what that mismatch actually cost, in tokens — and finds
that the fish mismatch itself was cheap, while a single unrelated quoting failure
that happened to be carrying a large payload cost roughly seven times as much.

---

## Diagnosis: four failed tool calls, two different causes

| # | Call | Actual cause |
|---|---|---|
| 1 | `ssh kai 'B=...; curl $B/...'` | **fish** — `Unsupported use of '='` |
| 2 | `ssh kai "bash -lc '...' <<'EOF'"` | **fish** — `Expected a string, but found a redirection` |
| 3 | `docker exec psql` with nested quote-escaping | **fish** — contorted quoting to survive it; produced a docker usage dump |
| 4 | Nested heredoc writing a 400-line document | **Not fish.** The error was `/usr/bin/bash: -c: line 105` — the `-c` flag and that path shape indicate the *local* Git Bash, and the remote invocation was `bash -s`. Remote fish errors in this session all printed a `fish:` prefix. The local shell failed to parse the nested heredoc before anything was transmitted. ~70% confidence. |

Failures 1–3 are genuine shell-dialect mismatches. Failure 4 is a local
heredoc-nesting limitation that would have occurred against a bash host too.

---

## Estimated cost

Derived from character counts at ~3.7 chars/token. No token counters were
visible to the agent; treat as ±25%.

| # | Wasted output tokens | Junk left in context |
|---|---|---|
| 1 | ~60 | ~60 |
| 2 | ~110 | ~80 |
| 3 | ~120 | **~1,100** (docker help text) |
| 4 | **~5,000** (a 19,486-byte document re-emitted after the failed heredoc) | ~5,000 (document present in context twice) |
| **Total** | **~5,300** | **~6,200** |

### The multiplier

Junk introduced at turn *N* is re-sent on every request after it.

- The docker dump (~1,100 tokens) landed around turn 6 with ~10 requests to
  follow → **~11,000 cumulative input tokens**
- The duplicated document (~5,000 tokens) landed around turn 13 with ~3 to
  follow → **~15,000 cumulative input tokens**
- Small errors and retried commands (~250 tokens) across ~12 turns → ~3,000

**Cumulative billed input from all four failures: ~29,000 tokens**, on top of
~5,300 output tokens.

### Weighting the two correctly

These two numbers are not comparable at face value:

| Component | Raw | Price behaviour | Input-equivalents |
|---|---|---|---|
| Re-emitted output | ~5,300 | Never cached; ~5× input's per-token price | **~26,500** |
| Carried context | ~29,000 | Cached (1-hour TTL this session); reads bill ~10% | **~2,900** |

**~90% of the real cost was re-emitting the payload, not polluting the
context.** That inverts the common intuition that context bloat is the main tax.

Against a session total of roughly 20,000–25,000 output tokens, the waste is
**~20–25% of all output** — and ~95% of that waste traces to the single failure
that happened to be holding a 19 KB payload.

---

## Three transferable findings

### 1. Cost scales with the payload in flight, not the severity of the mismatch

Failures 1–3 were textbook shell-dialect mismatches and together cost ~1,500
tokens — noise. Failure 4 was a trivial quoting issue that cost ~10,000 purely
because a 3,000-word document was in flight.

**Design implication:** an agent should discover environment constraints with
cheap probes early, and should never *learn* them while carrying something
large. Write-locally-then-transfer beats inline heredoc for any sizable payload,
independent of shell dialect.

### 2. The knowledge existed, and arrived too late in the read order

The target repository's own `docs/operations.md` states verbatim that the login
shell is fish, that a bare `ssh host '…'` mis-parses `$()` and `$$`-quoted SQL,
and that non-trivial commands should be piped through `ssh host bash -s <<'EOF'`.

The agent read that file at roughly turn 5 — *after* burning failures 1 and 2 —
and the passage is written about `kubsdb`, while `kai` runs fish as well.

This was not a missing-documentation problem. It was a **read-order** problem:
correct knowledge, in the right repository, discovered after the cost was
already paid. That is squarely an environment- and tooling-discovery issue
rather than a model capability issue.

### 3. The fix is asymmetrically cheap

One line in a global instructions file —

> `kai` and `kubs0` use fish; always `ssh <host> bash -s <<'EOF'`

— costs roughly 25 tokens per session and would have eliminated failures 1–3
outright. That is about **60:1 payback in this session alone**, and it compounds
across every future session touching those hosts.

---

## Caveats

- Token figures are character-count derived, not measured from a counter.
- The ~5× output-to-input price ratio and ~10% cache-read rate are typical
  industry shapes; verify against your own provider's pricing.
- **n = 1.** One session, one task, one agent, one environment. These are
  order-of-magnitude figures intended to support a qualitative argument, not
  a benchmark.
