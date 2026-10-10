# Flotilla

**Apple's containers, with a window.**

Apple shipped `container` for macOS and left it on the command line. Flotilla is the native app
on top: containers, images, volumes, networks and persistent Linux machines — plus a real
terminal in every container.

These pages are about **using** the app. For architecture, decisions and the reasoning behind
them, read the repository: `README.md`, `DECISIONS.md` and `CLAUDE.md`.

## Start here

| | |
|---|---|
| [Requirements and install](Requirements-and-Install) | What you need, and how to get the app while there is no release |
| [First run](First-Run) | What Flotilla checks before it can do anything, and what it does if a check fails |
| [Troubleshooting](Troubleshooting) | The failures that are expected, explained — start here if something looks broken |

## Using it

| | |
|---|---|
| [Machines and containers](Machines-and-Containers) | **Start here** — what a machine is, and why a container does *not* live inside one |
| [The dashboard](Dashboard) | What the numbers mean, and why they differ from Activity Monitor |
| [Menu bar and window](Menu-Bar-and-Window) | The glance popover, and the window's own controls |
| [Views and filtering](Views-and-Filtering) | Table or cards, columns, filtering, sorting, and bulk actions |
| [Containers](Containers) | Lifecycle, row actions, the detail tabs, and what cannot be edited |
| [Images](Images) | Pulling, building from a Dockerfile, tagging, pruning, and the run form |
| [Volumes and networks](Volumes-and-Networks) | Creating them, and how mounts are spelled |
| [Machines](Machines) | Persistent Linux VMs you keep and shell into, and which images actually boot |
| [Terminal](Terminal) | A shell inside a container or a machine |
| [Files](Files) | Browsing a container's filesystem, and copying files in and out |
| [Flotillafile](Flotillafile) | Describing machines and containers in one file |
| [Logs and diagnostics](Logs-and-Diagnostics) | The aggregated feed, and the support bundle |
| [Settings](Settings) | Every setting, including the ones deliberately disabled |

## Understanding it

| | |
|---|---|
| [Security model](Security-Model) | The allowlist, and the three capability policies |
| [Building from source](Building-from-Source) | macOS and Linux, and the invariant checks |
| [FAQ](FAQ) | Short answers, including why there is no download yet |

## The short version of what it is not

Flotilla **shells out** to Apple's `container` and decodes its JSON. It does not link the
Containerization framework, does not reimplement the runtime, and does not talk to the daemon over
XPC. Every command it runs is validated against a default-deny allowlist first, and the app will
show you the exact command it used.

It is a **personal project**, free to use — no account, no sign-in, no telemetry, no
subscription — and open source under **Apache-2.0**.
