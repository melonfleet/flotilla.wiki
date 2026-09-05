# Settings

Flotilla's settings are a **typed registry** with three tiers of precedence:

```
locked  ▸  overrides everything and disables the control
user    ▸  what you chose
default ▸  the seed value, which an administrator may also supply
```

An administrator can therefore ship sensible defaults you may still change, **or** lock a value so
you cannot. Locked settings appear with their control disabled and the reason stated.

## The rule this screen is held to

**A control either works, or it is visibly disabled with the reason written in the row.**

This is not decoration. An independent audit found **11 of 26 settings were read by nothing** —
they persisted, survived a relaunch, and changed nothing. That is worse than a missing feature,
because it is a claim the feature exists, and the way you find out otherwise is by depending on it.

It is now enforced mechanically: `Scripts/check-settings-consumers.sh` **fails the build** if a
setting marked available has no code reading it.

## Deliberately disabled

These eight are visible, disabled, and carry their reason verbatim from the registry:

| Setting | Reason shown |
|---|---|
| Mode, listen port, Bonjour, identity keychain label | *"Host mode arrives in Phase 2. Nothing listens on a port and no peer can connect today."* |
| Four update settings | *"Flotilla has no updater yet, so nothing checks for updates."* |

They are also **withheld from the MDM configuration payload**. An administrator cannot push a
value the app ignores — which matters more than the in-app case, because the person being deceived
would not be at the keyboard to notice.

## What is there and works

**Appearance** — Auto, Light or Dark. Auto is the default and means follow the system. Light and
dark are equally supported and every view is checked in both.

**Show Flotilla in** — menu bar or Dock. Only two options exist because macOS has only two
activation policies that differ; an earlier version offered three, and two of them did the same
thing.

**Launch at login** — via `SMAppService`. The row shows the real registration status, including
*awaiting approval*, because macOS can put a login item in that state and a plain on/off toggle
would lie about it. **This can be refused for an ad-hoc-signed build** — see
[Troubleshooting](Troubleshooting).

**Poll interval** — how often containers and stats refresh. Machines, images, volumes and networks
refresh every sixth tick.

**Notifications** — per category.

**Confirm destructive actions** — governs single-item deletion. **Bulk deletion always confirms**
and cannot be turned off; the setting that would have disabled it had no consumer, so mandatory is
what already shipped.

**Container executable path** — where Flotilla found `container`, and an explanation of how. Useful
when the automatic lookup picks something you did not expect.

## A note on persistence

`FlotillaCore` is Foundation-only and deliberately cannot write to disk, so persistence lives in
the app layer. An early version therefore retired an obsolete key correctly in memory and re-derived
it on every launch, leaving it in `UserDefaults` indefinitely. The migration is now written at
load. **An in-memory migration is not a migration.**
