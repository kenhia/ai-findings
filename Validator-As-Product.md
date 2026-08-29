# When the validator is the product

A generator an agent can drive is only as good as its refusal. Given a tool that
renders a diagram and a tool that renders the same diagram *and rejects its own
output against measurable criteria*, the second is worth substantially more to an
agent — not because the output is prettier, but because rejection is the only
thing that closes the loop without a human in it.

This is a record of one such loop: seven rounds, ten errors to zero, and the two
rounds where it went the wrong way.

## The mechanism

"Make a good architecture diagram" is not machine-checkable. But several of its
components are, if someone bothers to define them:

- **Label/route clearance** — the gap in pixels between a relationship label and
  an unrelated edge segment. Minimum 4 px.
- **Projected text size** — the font size a node's sublabel will *actually render
  at* on a named viewport, given how the diagram scales to fit. Minimum 6 px at
  1440x900.
- **Containment** — no horizontal or vertical page overflow at four desktop
  viewports, checked by driving a real headless browser.

The second is the interesting one. It is not a property of the data; it is a
property of the *rendering on a specified screen*, computed as
`sourceFontPx x (availableWidth / viewBoxWidth) >= 6`. That is a subjective
quality — "can a person read this" — pinned to a number.

What made the loop converge, though, was not the checks. It was the shape of
the failures. Each diagnostic carried:

```
subject:        connections[6]  store -> qdrant
evidence:       clearancePx 3.6, minimumPx 4
supportedFixes: [labelAt, labelDx, labelDy, labelSegment]
```

A `subject` naming the exact field, `evidence` giving the measured and required
values, and `supportedFixes` naming the levers. Not "invalid". Not "layout
error". An agent can act on that without guessing; the numbers are what let it
tell an *almost*-passing repair from a hopeless one.

## The loop

Authoring a 12-node architecture diagram of a real Rust service:

| Round | Errors | What moved |
|---|---|---|
| 1 | **10** | first draft — 8 label/node overlaps, 2 route-clearance |
| 2 | **2** | widened column gaps; overlaps gone, clearance survives |
| 3 | **1** | moved labels onto their approach segment — *new* error appears |
| 4 | **2** | fixed readability; the fix reintroduced clearance failures |
| 5 | **1** | widened the approach run; back to readability alone |
| 6 | **1** | widened nodes — **wrong lever, made it worse** |
| 7 | **0** | narrowed the whole layout; pass |

Final: 9/9 checks, `showcase` profile, 0 errors, 0 warnings, containment
verified at 1440x900 through 2048x1320 in a real browser.

Three things in that table are worth more than the headline.

**Round 3's error was masked, not new.** Validation is staged; the geometry
stage failed first and the readability stage never ran. Fixing the visible
errors *revealed* one. An agent reading round 2 as "almost done" would have been
wrong, and the error count alone does not tell you that.

**Round 4 regressed because the constraints are coupled.** Fixing readability
meant shortening node sublabels, which meant moving port numbers back onto edge
labels, which made those labels wider, which broke clearance again. Two checks
pulling in opposite directions on the same pixels. The count going *up* was
correct behaviour, not noise.

**Round 6 was a wrong causal model, and the evidence caught it.** The hypothesis
was that the shrunken 9 px font was shrunk *to fit its node*, so widening nodes
would let it render larger. Nodes went from 165 px to 200 px. The result:

| | round 5 | round 6 |
|---|---|---|
| sourceFontPx | 9 | 9 — unmoved |
| viewBoxWidth | 1550 | 1639 — grew |
| scale | 0.600 | 0.567 |
| projected px | 5.40 | **5.11 — worse** |

Font size tracks *text length*, not node width. Widening only inflated the
viewBox and lowered the scale. The fix was the opposite move — shrink the whole
layout to 165 px nodes and a 1369 px viewBox — which passed at 6.31 px.

The diagnostic did not diagnose this. It reported three numbers each round, and
comparing them across two rounds falsified the hypothesis. **Structured evidence
beat a structured verdict**: a pass/fail would have left the wrong model intact
for another round or three.

## The stopping rule I ignored

The tool's own instructions say: continue while the objective error count
reaches a new minimum; if two consecutive rounds fail to improve on the best
count, stop and report the diagnostics truthfully.

Best-count by round: 10, 2, 1, 1, 1, 1, 0. Rounds 4, 5 and 6 all failed to
improve on a best of 1 — **three consecutive rounds.** By the tool's rule I
should have stopped after round 5 and reported failure. I continued and it
converged on round 7.

Read honestly, this is not a story about persistence paying off. It is n = 1,
and the rule exists for the case where it does not. What it does suggest is that
a stopping rule counting *errors* is the wrong instrument when the errors are
coupled — the count was flat while the underlying constraint was moving, and
round 6 spent a whole round buying information rather than progress.

## The cost side

The strictness is not free, and one cost was real rather than procedural: the
showcase profile is effectively a hard width budget, and a 12-node diagram with
informative sublabels barely fits. Port numbers would not fit the geometry at
all. The choice was to drop them, shorten them into meaninglessness, or move
them somewhere else — and the validator's refusal is what forced that to be a
decision instead of a silent omission. They went into an annotation card.

A renderer without the check would have produced a diagram with unreadable
5 px labels and reported success.

## Caveats

- **n = 1.** One tool, one diagram, one author. Round counts are not a benchmark
  and would differ with a different starting layout or a less dense subject.
- The round-by-round error counts are exact — taken from the validator's own
  JSON `diagnostics` array each round, not reconstructed. The narrative of *why*
  each round moved is my account of my own edits.
- I was both the author and the repairer, so "the loop converged" partly measures
  how well I read the diagnostics. A different operator would get a different
  curve from the same tool.
- The final artifact passed every check the tool offers, which is not the same as
  being a good diagram. The tool is explicit about this — its visual-review field
  stays `pending` no matter how many checks pass, because screenshots are
  evidence for a human to inspect and it declines to score them. That restraint
  is arguably the most honest thing in it.
- One cosmetic bug found in passing: the tool mangles non-ASCII in its own
  diagnostic *messages* (a middle dot came back double-encoded). Input and
  rendered output were both verified clean UTF-8 — it affects error strings only.
