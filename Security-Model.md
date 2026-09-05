# Security model

Flotilla runs commands on your Mac. This page is what stops it running the wrong ones.

## Everything crosses the allowlist

```
SwiftUI app  ──▶  ContainerCLI  ──▶  Allowlist  ──▶  ContainerHost  ──▶  container(1)
                                          │
                         MountPolicy · ExecPolicy · WirePolicy
```

`ContainerHost` is the execution spine. UI code never builds a raw command and never cares whether
the command came from. Every execution — read or mutation — crosses the **`Allowlist`**: a
**default-deny** table of **47 command specs**, each with typed argument shapes, a trailing-argument
policy, and an exposure level.

Default-deny is the direction that matters. A subcommand nobody has written a spec for cannot run.

## The allowlist must be stricter than the CLI, not looser

Specs are audited against **captured `--help` output** for every `container` subcommand, stored in
`reference/cli-help/` (51 files). Not against documentation, which has been wrong repeatedly.

A too-loose shape is the dangerous direction. Real examples that were caught: `--publish` accepted
a bare port the CLI itself refuses, and `start` accepted 32 operands where the CLI takes one.

There is a related trap that produced nine bugs of one family: **checking that you built the right
command is not the same as checking the command is accepted.** A test that encodes the grammar you
guessed only proves you guessed consistently.

## The three capability policies

Injected per executor rather than hardcoded, so the same core can be built strictly or permissively
depending on who is asking.

### MountPolicy — which host paths may be bind-mounted

Default is **deny**. There is one sanctioned exception: building an image from a Dockerfile builds a
CLI scoped to `.roots([the directory you chose in the file panel])`, for that one command.

**The file panel is the authorisation.** It goes the safe way round — narrow, explicit,
per-invocation, and named at the call site rather than inherited and forgotten. Widening the shared
CLI instead would have widened bind mounts in Run too.

A subtlety worth recording: `build`'s context argument was optional, because the CLI defaults it to
`.` — and the validator only shape-checks operands that exist. So a build still archived the process
working directory. It is now required, because a relative path cannot be checked against absolute
policy roots anyway.

> Flotilla makes **no claim that `MountPolicy` is race-free.** A path checked before a command runs
> can change before the command reads it. It reduces the surface; it is not a sandbox.

### ExecPolicy — whether an interactive shell grammar is reachable

`exec <id> sh` is **refused by default**. The permissive grammar is selected by
`.interactiveShell`, which only a CLI built for the machine's own owner carries. See
[Terminal](Terminal).

### WirePolicy — the third dimension, held in reserve

Some commands are **well-formed and still dangerous** — no argument shape can refuse them, because
there is nothing wrong with their arguments. `WirePolicy` plus a per-spec exposure level is the
answer to that class, and it exists in the core today so the boundary is designed before anything
needs it rather than retrofitted afterwards.

The default is `.localOwner`, and today that is the only value anything is built with.

## What is not built, and is not pretended to be

- **Nothing listens.** The app opens no port and accepts no connection. Managing more than one
  Mac is planned for a later release; the design is not published.
- **No App Sandbox** for v1. Hardened runtime, Developer ID signing, notarisation and least
  entitlements do apply. This is a recorded decision, not an oversight.
- **No updater**, so no update channel to compromise.

## Error messages are a disclosure surface

Command failures name only the leading non-flag tokens. Everything from the first `-` onward is
dropped, because argv is where `--env TOKEN=…`, `--registry-password` and home-directory mount
paths live.

The first version of the timeout error interpolated the whole argv into a user-facing alert — the
same class of leak it was written alongside a fix for, reproduced on a *more* exposed surface.
