# First run

Before flotilla can show you anything it runs a **preflight**. There are only two things it needs,
and it distinguishes between them carefully, because "not installed" and "installed but not
running" want completely different responses from you.

## 1. Is the `container` CLI there?

flotilla resolves the binary by looking along `PATH` and then in `/usr/local/bin`.

That second step is not redundant. **A GUI-launched app does not inherit your shell's `PATH`.** The
environment LaunchServices hands a bundled app is exactly `/usr/bin:/bin:/usr/sbin:/sbin` — and
`container` installs to `/usr/local/bin`, which is not in it. Early builds reported "the CLI isn't
installed" on a machine where it was installed *and running*, and the bug was invisible during
development because an app launched from a terminal inherits the terminal's rich `PATH`.

If the binary genuinely cannot be found, flotilla says so and does not pretend to have an empty
container list. The message names **every directory it looked in**:

> The container runtime is not available
> Apple's `container` CLI was not found in: /usr/bin, /bin, /usr/sbin, /sbin, /usr/local/bin

It does **not** currently link to Apple's releases, so if you need them they are at
[apple/container](https://github.com/apple/container). You can also point flotilla at the binary
yourself — see **Binary path** in [Settings](Settings).

## 2. Is the runtime service running?

`container system status` reports a stopped service by **exiting non-zero while printing valid
status JSON**. flotilla reads what the command printed rather than discarding it because the exit
code was not zero, so it can tell "the service is stopped" apart from "something is actually
wrong".

Starting the service is a normal, unprivileged operation. flotilla will never silently perform a
privileged install.

> **Known gap, found in beta testing.** With the CLI installed but its service stopped, flotilla
> does not currently warn you or offer to start it — the state is detected but not surfaced. Until
> that is fixed, run `container system start` yourself if the app looks empty when you know it
> should not be. Settings ▸ Advanced ▸ *If the API service isn't running* is where the intended
> behaviour will live.

## What you see first

The sidebar is grouped, and the grouping is the mental model:

```
  Dashboard          what the whole Mac is doing
  Activity           a feed of what changed
  Logs               every source in one feed
  Images

  Containers ─┬─ Containers
              ├─ Volumes
              └─ Networks

  Virtualisation ── Machines
```

**Machines sit under Virtualisation on purpose.** They are not containers, and they are not
where containers run either — each container gets its own VM. A machine is a persistent Linux VM
you create and shell into, and you can ignore the section entirely. See
[Machines and containers](Machines-and-Containers) for the measurement behind that.

## If the container list is empty

An empty list means empty, and flotilla says which kind of empty it is: no containers exist, or
none match your current filter and search. Those are different, and an app that draws the same
blank pane for both makes you doubt the filter you just set.
