# ai-findings

Interesting things found while working with AI coding agents.

Short, self-contained field notes from real sessions — the kind of thing that
turns up while doing actual work rather than while running a benchmark. Each
finding is a markdown write-up, usually paired with an infographic that makes
the shape of it visible at a glance.

The recurring theme is that **the model is only one term in the equation**. Most
of what makes an agent session go well or badly lives in the surrounding system:
the tools, the shell, the docs it finds and when it finds them, the shape of the
harness, the order things get discovered in.

> [!IMPORTANT]
> **These are observations, not benchmarks.** Most notes here are n = 1 —
> a single session, a single environment. Numbers are order-of-magnitude and
> usually estimated rather than instrumented, and each note says so. They are
> published because the *mechanism* tends to generalize even when the
> measurement doesn't.

## Findings

### One Black Screen, Five Different Bugs — 2026-08-29

Installing Kubuntu on a 2016 Surface Studio 1, debugged blind over ssh with a
human watching the panel. A black screen is the least informative failure state
a computer has — every layer of the display stack collapses to the same pixel
state when it fails. What worked was laddering a deliberately dumb visual
witness up the stack (backlight glow → white root window → glxgears → greeter
mock → real session), each rung confirmed by eyeball, each failure pinned to
exactly one layer.

The single symptom decomposed into five unrelated bugs: nouveau can't drive the
dual-tile panel, Qt 6's auto-picked RHI backend renders black, every fullscreen
GL compositor presents black, SDDM's session choice is a three-layer config
precedence maze, and NVIDIA temporal dithering shimmers. Sidebars: the NVMe
drive Linux can never see (Intel RST remap, no UEFI toggle), and `pkill -f`
killing its own ssh session in a way that impersonates a network drop.

*Addendum (2026-08-30):* the next morning falsified the compositor theory —
the real killer is the NVIDIA driver's own eDP link retraining (the firmware
trains the dual-tile link perfectly on every boot). The stable end state runs
the desktop on the firmware framebuffer and never modesets after boot.

- 📄 [Write-up](One-Black-Screen-Five-Bugs.md)
- 📊 [Infographic](One-Black-Screen-Five-Bugs.html) ([rendered preview](https://htmlpreview.github.io/?https://github.com/kenhia/ai-findings/blob/main/One-Black-Screen-Five-Bugs.html))

### When the validator is the product — 2026-08-29

An agent drove a diagram generator through seven rounds of validate-and-repair,
ten errors to zero. The interesting part is that the error count went *up* in
round 4 and sat flat through round 6 — because the checks are coupled, and one
round was spent on a wrong causal model that the diagnostics' own numbers
falsified.

What closed the loop was not the checks but their shape: each failure named the
exact field, the measured and required values, and the levers available. Also
finds that an error count is a poor stopping instrument for coupled constraints
— the tool's own "stop after two non-improving rounds" rule would have quit one
round before convergence.

- 📄 [Write-up](Validator-As-Product.md)
- 📊 [Infographic](Validator-As-Product.html) ([rendered preview](https://htmlpreview.github.io/?https://github.com/kenhia/ai-findings/blob/main/Validator-As-Product.html))

### Verifying a "try it without installing" claim — 2026-08-29

Tools that promise to run without touching your machine can be checked in one
run, without a container and without reading the source first: redirect the
environment variables defining home, temp and the package cache, run it for
real, then diff. Measured here: 0 bytes in `HOME`, and a 6.9 MB temp directory
the tool creates per invocation and does not remove — which is ordinary on
Linux, where `/tmp` is swept, and merely untidy on Windows, where it isn't.

The more useful result is an inversion. The residue is inert and deletable,
while the actual exposure is that the command ends by spawning a
fully-privileged agent session in your working directory, seeded with
third-party instructions. A container would isolate the wrong thing.

- 📄 [Write-up](Verifying-No-Install-Claims.md)
- 📊 [Infographic](Verifying-No-Install-Claims.html) ([rendered preview](https://htmlpreview.github.io/?https://github.com/kenhia/ai-findings/blob/main/Verifying-No-Install-Claims.html))

### The token cost of an environment mismatch — 2026-07-24

An agent session drove two remote Linux hosts over SSH. Both run **fish**; the
agent assumed POSIX bash. Four tool calls failed. The interesting result is that
the shell mismatch itself was *cheap* — roughly 1,500 tokens across three
failures — while a single unrelated quoting failure cost about seven times that,
purely because it happened while a 19 KB document was in flight.

Two things fall out of it: cost scales with the payload an agent is carrying
when an assumption breaks, not with the severity of the mismatch; and the
correct documentation was present in the repo the whole time, just read too late
to help. Also finds that re-emission, not context bloat, carries ~90% of the
real cost once caching and output pricing are weighted in.

- 📄 [Write-up](Env-Tools-Cost.md)
- 📊 [Infographic](Env-Tools-Cost.html) ([rendered preview](https://htmlpreview.github.io/?https://github.com/kenhia/ai-findings/blob/main/Env-Tools-Cost.html))

## Related

- [kenhia/harness-eval](https://github.com/kenhia/harness-eval) — a controlled
  comparative evaluation of agent harnesses: same model, same prompt, same
  project, run under each harness and graded by independent reviewers. Where
  this repo collects incidental findings, that one runs the experiment.

## License

[MIT](LICENSE)
