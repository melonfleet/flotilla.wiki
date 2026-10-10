# Settings

Six tabs: **General · Resources · Network · Updates · Fleet · Advanced**.

Flotilla's settings are a **typed registry** with three tiers of precedence:

```
locked  ▸  overrides everything and disables the control
user    ▸  what you chose
default ▸  the seed value, which an administrator may also supply
```

An administrator can ship sensible defaults you may still change, **or** lock a value so you
cannot. A locked setting appears with its control disabled and the reason stated.

## The rule this screen is held to

**A control either works, or it is visibly disabled with the reason written in the row.**

An independent audit found **11 of 26 settings were read by nothing** — they persisted, survived a
relaunch, and changed nothing. That is worse than a missing feature, because it is a claim the
feature exists. It is now enforced mechanically: `Scripts/check-settings-consumers.sh` **fails the
build** if a setting marked available has no code reading it.

## General

| Setting | What it does |
|---|---|
| **Show Dock icon** | Off puts Flotilla in the menu bar only. Only two states, because macOS has only two activation policies that differ — an earlier version offered three and two of them did the same thing. |
| **Confirm destructive actions** | Governs **single-item** deletion. Bulk deletion always confirms and this does not affect it. |
| **Refresh containers every** | How often the container list and its state refresh. |
| **Refresh stats every** | CPU, memory and I/O sampling, on its **own** interval — stats are more expensive than a list, so they are deliberately not tied together. |

## Resources

Defaults for new containers, so you are not retyping them in every run form. The Run form says so:
*"Defaults come from Settings ▸ Resources."*

| Setting | What it does |
|---|---|
| **CPUs** | Default CPU allocation for a new container. |
| **Memory** | Default memory allocation. |
| **Default registry** | The registry assumed when you type a bare image name. |

## Network

The four settings for managing other Macs. **All four are disabled**, and each says:

> *"Host mode arrives in Phase 2. Nothing listens on a port and no peer can connect today."*

**Mode**, **Port**, **Discoverable on this network**, **Identity Keychain label**.

They are also **withheld from the MDM configuration payload**, so an administrator cannot push a
value the app ignores — which matters more than the in-app case, because the person being deceived
would not be at the keyboard to notice.

## Updates

Four settings, **all disabled**, each saying:

> *"Flotilla has no updater yet, so nothing checks for updates."*

**Automatically check for updates**, **Automatically download updates**, **Check every**,
**Update channel**.

## Fleet

The section for managing other Macs. Nothing here is active yet.

## Advanced

| Setting | What it does |
|---|---|
| **Binary path** | Where Flotilla found the `container` binary, with an explanation of how it looked. Set it yourself when the automatic lookup picks something unexpected — see [Troubleshooting](Troubleshooting). |
| **If the API service isn't running** | Whether Flotilla offers to start the container runtime service, always starts it, or never does. |
| **Lines requested when opening logs** | How many lines are asked for per source. |
| **Log buffer cap per container** | How many are retained in memory. |
| **Show timestamps** | Timestamps in the log feed. |
| **Keep a local error log** | Whether Flotilla records its own errors on disk, for the support bundle. |
| **Error log cap** | How much of it is kept. |

## Launch at login

Registered through `SMAppService`. The row shows the **real registration status**, including
*awaiting approval* — macOS can put a login item in that state, and a plain on/off toggle would
lie about it.

**This can be refused for an ad-hoc-signed build**, which is what `Scripts/make-app.sh` produces.
See [Troubleshooting](Troubleshooting).

## Support bundle and About

**About Flotilla** and the support bundle are reached from here. The bundle offers **Save…** and
**Show in Finder** once written. See [Logs and diagnostics](Logs-and-Diagnostics).

There are also reset actions for returning settings to their defaults.

## Where settings live

**One key per setting**, in `dev.melonfleet.Flotilla`:

```sh
defaults read dev.melonfleet.Flotilla                       # every choice you have made
defaults write dev.melonfleet.Flotilla pollIntervalSeconds -int 15
```

A key that is absent means "not chosen", so that listing is a list of decisions rather than a dump
of the whole registry. A key of the wrong type is ignored and its built-in default applies.

Settings used to be one JSON blob under a single `userSettings` key. It worked, and it was
invisible to `defaults`, `plutil` and every script an admin already has — so an existing blob is
moved to individual keys the first time a newer build starts, and then deleted.

**Configuration profiles were never affected by that, either way.** MDM does not write an app's
own preference domain; it writes `/Library/Managed Preferences/dev.melonfleet.Flotilla.plist` as
two dictionaries, `defaults` (seeded, user may change) and `locked` (enforced), and those outrank
anything above. `ManagedPayload` in the source is the payload shape.

## A note on persistence

`FlotillaCore` is Foundation-only and deliberately cannot write to disk, so persistence lives in
the app layer. An early version therefore retired an obsolete key correctly in memory and
re-derived it on every launch, leaving it in `UserDefaults` indefinitely. The migration is now
written at load. **An in-memory migration is not a migration.**
