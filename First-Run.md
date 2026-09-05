# First run

Before Flotilla can show you anything it runs a **preflight**. There are only two things it needs,
and it distinguishes between them carefully, because "not installed" and "installed but not
running" want completely different responses from you.

## 1. Is the `container` CLI there?

Flotilla resolves the binary by looking along `PATH` and then in `/usr/local/bin`.

That second step is not redundant. **A GUI-launched app does not inherit your shell's `PATH`.** The
environment LaunchServices hands a bundled app is exactly `/usr/bin:/bin:/usr/sbin:/sbin` — and
`container` installs to `/usr/local/bin`, which is not in it. Early builds reported "the CLI isn't
installed" on a machine where it was installed *and running*, and the bug was invisible during
development because an app launched from a terminal inherits the terminal's rich `PATH`.

If the binary genuinely cannot be found, Flotilla says so and does not pretend to have an empty
container list. You can also set the path yourself — see [Settings](Settings).

## 2. Is the runtime service running?

`container system status` reports a stopped service by **exiting non-zero while printing valid
status JSON**. Flotilla reads what the command printed rather than discarding it because the exit
code was not zero, so it can tell "the service is stopped" apart from "something is actually
wrong" — and offer to start it.

Starting the service is a normal, unprivileged operation, so Flotilla will offer a button. It will
never silently perform a privileged install.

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

**Machines sit under Virtualisation on purpose.** They are not containers; they are the Linux
virtual machines your containers run *inside*. Understanding that one relationship explains most
of the app — see [Machines](Machines).

## If the container list is empty

An empty list means empty, and Flotilla says which kind of empty it is: no containers exist, or
none match your current filter and search. Those are different, and an app that draws the same
blank pane for both makes you doubt the filter you just set.
