# Requirements and install

## What you need

**macOS 26 or later, on Apple silicon.** Both, not either. Apple's container runtime requires
them, so flotilla does too. There is no Intel build and there will not be one.

**Apple's `container` CLI**, installed separately from
[apple/container](https://github.com/apple/container). flotilla drives that tool — it does not
bundle it, does not replace it, and does not install it for you.

That last point is deliberate rather than lazy. Installing `container` needs a privileged package
install, and an app that silently escalates to install something is an app you cannot audit. If
the CLI is missing, flotilla says so and points you at Apple's releases.

**Nothing else.** No account, no sign-in, no telemetry. The app fetches nothing at launch — even
the wordmark is drawn in SwiftUI rather than loaded as a webfont, because an app that promises no
phone-home should not be requesting a font from a CDN.

## Getting the app

**There is no release yet.** When there is one it will be a **signed, notarised `.pkg`**. This
project will not ship `.zip` builds.

Until then, build it:

```sh
git clone https://github.com/melonfleet/flotilla.git
cd flotilla
Scripts/make-app.sh
open build/Flotilla.app
```

`make-app.sh` assembles a real app bundle — bundle identifier, `Info.plist`, icons, version
stamping — and signs it **ad-hoc**. That is fine for local use. Two consequences worth knowing:

- macOS may **refuse login-item registration** for an ad-hoc-signed bundle. "Launch at login"
  can therefore fail to stick. That is macOS being correct, not flotilla being broken.
- Gatekeeper will treat it as unsigned software, because it is.

See `RELEASING.md` in the repository for the signed-and-notarised path, which needs a Developer ID
Application certificate and a stored `notarytool` credential.

## Why a `.pkg` and not a `.zip` or a `.dmg`

A `.pkg` can place the app, register it properly, and be signed and notarised as a unit. It is
also the format a managed Mac can deploy without a human dragging an icon. Since the app is
intended to work on both an individual's Mac and a managed fleet, one format that serves both is
worth more than two that each serve half.
