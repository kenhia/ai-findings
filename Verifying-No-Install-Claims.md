# Verifying a "try it without installing" claim

Agent tooling increasingly ships with a one-liner that promises to run without
touching your machine. The claim is usually *mostly* true and rarely *exactly*
true, and the gap is where the surprise lives. It is also cheap to check — you
do not need a container or a VM, and you do not need to read the source first.

## The mechanism

**Redirect the environment variables that define "home", "temp", and the package
cache into an empty directory; run the tool for real; then diff the directory.**

Node resolves `os.homedir()` from `USERPROFILE` on Windows and `HOME` on POSIX,
and `os.tmpdir()` from `TEMP` / `TMP` / `TMPDIR`. npm resolves its cache from
`npm_config_cache`. Point all three somewhere disposable and the tool writes its
residue where you can count it instead of into your profile:

```sh
SB=/some/scratch/sandbox
mkdir -p "$SB"/{home,tmp,npmcache,cwd}
cd "$SB/cwd"

env -i PATH="$PATH" SYSTEMROOT="$SYSTEMROOT" \
    USERPROFILE="$SB/home" HOME="$SB/home" \
    TEMP="$SB/tmp" TMP="$SB/tmp" TMPDIR="$SB/tmp" \
    npm_config_cache="$SB/npmcache" \
    DO_NOT_TRACK=1 DISABLE_TELEMETRY=1 \
    npx -y <package> <command>

find "$SB/home"; du -sh "$SB"/*
```

Whatever lands in `$SB/home` is what the tool would have put in your profile.
Whatever lands in `$SB/tmp` is what it leaves behind per invocation.

This is not a sandbox. It is an *accounting* trick — see the limits at the end.

## What it found

The subject was `skills@1.5.23` (vercel-labs, MIT), specifically
`skills use <owner>/<repo>@<skill>`, which advertises itself as the
without-installing path. Measured on Windows under git-bash, n = 1:

| Location | Left behind | Whose |
|---|---|---|
| `HOME` | **0 bytes** | — |
| working directory | **0 bytes** | — |
| `TEMP/skills-use-*` | **6.9 MB** | the tool's, left in place |
| npm `_npx` cache | **7.9 MB** | the CLI itself, persists |
| `TEMP/node-compile-cache` | 3.2 MB | npm's own; any `npx` does this |

**The headline claim holds.** No `~/.claude/skills`, no `~/.agents`, no config,
no lock file, nothing on `PATH`. `skills use` is genuinely a different code path
from `skills add`, and the separation is real rather than aspirational.

**One directory survives the run.** The command materialises the fetched skill
into a second temp directory and does not remove it. Reading the bundled CLI
confirms what the measurement showed: the git clone is cleaned up
(`cleanupClone`), the materialised copy is not — nothing ever unlinks it.

**That is mostly ordinary, and calling it a leak overstates it.** Writing
transient files into the OS temp directory is normal, expected behaviour, and
sweeping that directory is the platform's job rather than the application's. On
Linux `/tmp` is cleared on reboot and typically aged out by `systemd-tmpfiles`
besides — nobody would call this a leak there. Windows `%TEMP%` has no
equivalent automatic sweep; Storage Sense and Disk Cleanup handle it when
enabled, and otherwise it is something a user is expected to clear occasionally.
So the practical cost is *nothing* on Linux, and *a few MB per invocation until
you next clean TEMP* on Windows.

What survives that correction is the **asymmetry**, not the residue: the tool
cleans up one of its two temp directories and not the other. That reads like an
intention to clean left half-finished rather than a deliberate choice. Worth
knowing; not worth an issue.

Note the fourth row is **not** the tool's fault. Attributing all 18 MB to the
tool would make a punchier number and a wrong one.

## The part that actually matters

The files turned out to be the least interesting result.

With `--agent` supplied, the command ends in a process spawn — the CLI launches
your coding agent in the current working directory, passing the fetched skill's
instruction document as the opening prompt. Everything after that is an ordinary
agent session on your real repository, running under whatever permission mode
you normally use, seeded with 14 KB of third-party instructions.

So the risk model inverts. **A container would isolate 18 MB of inert files that
need no isolating, while the actual blast radius is a fully-privileged agent
session on the code you care about.** Reading the fetched instruction document
costs a minute and addresses the real exposure; containerising addresses the
imaginary one.

The safe trial is therefore to omit `--agent` entirely. Without it the command
prints the prompt to stdout and exits — no spawn, no nested session — and you
can read what you were about to be handed.

## Two smaller things

- Telemetry exists (a pixel-style GET to the vendor's endpoint) and is opt-out
  via `DO_NOT_TRACK` / `DISABLE_TELEMETRY`. Tracing the call sites, the `use`
  path fires none of them. Setting the variables anyway costs nothing.
- Agent names are not aliased. `--agent claude` is rejected; the accepted name
  is `claude-code`. Worth knowing before assuming a failed run means something
  deeper.

## Limits of the technique

Honest scope, because this is the part that will bite someone:

- **It only catches writes that route through env-derived paths.** A tool that
  builds `~/...` by string concatenation, reads a platform "known folder" API,
  or shells out to a child that re-reads the real environment will escape the
  redirect entirely and write to your actual profile.
- **It sandboxes nothing.** Network calls, process spawns, and writes by absolute
  path all proceed normally. It answers "what did it leave on disk", not "what
  did it do".
- **A clean result is evidence, not proof.** It shows what the tool did on this
  run, on this platform, with these arguments. A different code path may behave
  differently.

If those limits matter for your case, that is exactly when the container is
worth it — but now you are reaching for it on evidence rather than on unease.

## Caveats

- **n = 1.** One tool, one version (`skills@1.5.23`), one platform (Windows 11,
  git-bash, Node 24), one command. Nothing here generalises to the ecosystem;
  the *method* is what generalises.
- Sizes are `du -sh` output rounded to 0.1 MB, measured once, immediately after
  a single invocation. The `_npx` cache figure will vary with the package's
  dependency tree.
- The surviving directory was confirmed two independent ways — by observing it
  on disk, and by reading the bundled CLI's cleanup path. No upstream issue was
  filed, and on reflection none is warranted; see the platform note above.
- The Linux `/tmp` behaviour is stated from general platform convention, not
  measured — this run was on Windows only. `systemd-tmpfiles` ageing policy
  varies by distribution.
- "0 bytes in HOME" is the measurement. The claim it supports — that the tool
  installs nothing — is an inference from a single run, not an audit.
