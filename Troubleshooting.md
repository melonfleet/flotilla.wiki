# Troubleshooting

Most of what looks broken here is either macOS being correct or a limitation stated honestly. This
page separates the two.

## "Apple's `container` CLI isn't installed" — but it is

Almost certainly a `PATH` problem, and it used to be a real bug.

**A GUI-launched app does not inherit your shell's `PATH`.** LaunchServices hands a bundled app
exactly `/usr/bin:/bin:/usr/sbin:/sbin`, and `container` lives in `/usr/local/bin`. Flotilla now
looks there explicitly, so this should not happen — but if it does, set the path yourself in
[Settings](Settings).

To reproduce a GUI launch environment from a terminal:

```sh
env -i PATH=/usr/bin:/bin:/usr/sbin:/sbin build/Flotilla.app/Contents/MacOS/Flotilla
```

Launching from a terminal normally *hides* this class of bug, because your terminal has a rich
`PATH`.

## "Launch at login" will not stay on

Expected for a locally built app. `SMAppService` registration can be **refused for an ad-hoc-signed
bundle**, and `Scripts/make-app.sh` signs ad-hoc. The row shows the real status — including
*awaiting approval* — rather than a toggle that lies.

It works with a Developer ID signed build.

## The window is grey, or appearance looks mixed

Fixed, but if you see it: switching to another app and back used to correct it. The cause was two
different mechanisms both writing window appearance and disagreeing intermittently — `NSApp.appearance`
is only a fallback, and a window with its own `appearance` set ignores it.

**One authority per property** is why this is no longer possible.

## A window opens at login even in menu-bar-only mode

**Known limitation.** With *Show Flotilla in: Menu bar*, the Dock icon correctly disappears but a
window still opens at login. Three approaches were tried and none held.

Do not expect a fix before the app moves to a real Xcode project with an `NSWindow` delegate.

## A machine will not boot

**Use `alpine`.** Ubuntu, Debian and Fedora do not boot as machines — each pulls ~100 MB, creates a
record and dies. See [Machines](Machines).

## Machine settings saved but nothing changed

Correct behaviour. `container machine set` accepts changes on a running machine and applies them at
**next start**. Flotilla says **"Saved — still running on the previous values"**. Stop and start
the machine, or use **Apply and Restart**.

## I cannot edit a container's settings

There is nothing to edit. `container` has no `update` subcommand, so no such operation exists.
Use **Run Again with Changes…**, which prefills a create form — and note it does **not** carry
environment variables, for the reason given in [Containers](Containers).

## Logs stop updating / do not follow

`logs --follow` is not implemented. Every read is one bounded invocation, so the feed updates on
refresh. See [Logs and diagnostics](Logs-and-Diagnostics).

## A log or command output ends abruptly

Each stream is capped at **4 MiB** per invocation. When the cap is hit the result is marked
truncated — look for that marker rather than assuming the output ended naturally.

## Containers report 0% CPU

Stats are sampled as deltas between polls, so the **first** sample after a container starts has
nothing to compare against. Give it one poll interval.

## Nothing happens when I double-click a row

If more than one row is selected, that is deliberate. "The one you clicked" cannot be recovered
from a multi-selection, so opening an arbitrary member would sometimes open the wrong container.

## Still stuck

Produce a **support bundle** — Settings → Support Bundle. It is redacted: home paths, credentials
in URLs, keys, tokens and bare account names are removed. Check it before sharing it anyway; that
is good practice regardless of what the app promises.
