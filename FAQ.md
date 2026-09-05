# FAQ

### Where is the download?

There is not one yet. When there is, it will be a **signed, notarised `.pkg`** — this project will
not ship `.zip` builds. Until then, [build it from source](Building-from-Source); it is two
commands.

### Is it free? Is it open source?

**Both.**

Free to use: no account, no sign-in, no telemetry, no subscription, no paid tier.

Open source under **Apache-2.0** — the same licence Apple uses for `container` itself. You may
use, modify and redistribute it, including commercially, provided you keep the notices. It also
carries an explicit patent grant, which a permissive licence like MIT does not.

The **names and marks are reserved separately** and are not covered by the licence: *Flotilla*,
*melonfleet*, the wordmark and the app icon. Fork the code freely — give the fork its own name and
icon, so nobody is left guessing which build they are running. See `NOTICE` in the repository.

### Does it need Docker?

No. It has nothing to do with Docker. It drives **Apple's** `container` CLI, which is a different
runtime.

### Does it replace `container`?

No — it requires it. Flotilla builds a command, validates it, runs `container`, and decodes the
JSON. It shows you the exact command it used, so nothing happens that you could not have typed.

### Why shell out instead of linking Apple's framework?

A recorded decision. Some other GUIs link `container`'s Swift client libraries and talk to the
daemon over XPC. Shelling out means the CLI is the single source of truth for behaviour and
grammar, every action is reproducible by hand, and the trust boundary is one place — the allowlist
— rather than spread through a linked framework. The reasoning and the rejected alternatives are in
`DECISIONS.md`.

### Can it manage containers on other Macs?

**Not yet.** That is Phase 2 and it is genuinely not built: no transport, no mTLS runtime, no
listener, no Bonjour. Nothing in the shipping app opens a port. The related settings are visible,
disabled, and say why — and are withheld from the MDM payload so an administrator cannot push a
value the app ignores.

### Will it be an SSH wrapper?

No. The design is Network.framework with mTLS, Bonjour discovery, and mandatory manual host entry
for routed networks. Not SSH, not gRPC, not a generic remote shell, not Kubernetes.

### Does it send anything anywhere?

No. It fetches nothing at launch — even the wordmark is drawn in SwiftUI rather than loaded as a
webfont, specifically so an app that promises no phone-home does not request a font from a CDN.

### Will it be on the Mac App Store?

Not planned. Distribution is Developer ID with notarisation.

### Intel Macs?

No. Apple's container runtime requires Apple silicon and macOS 26, so Flotilla does too.

### Why is a setting greyed out?

Because it does not do anything yet, and the row says which reason applies. Eight settings are in
that state — four for host mode, four for updates. A control that persists and changes nothing is
worse than a missing one, so they are visibly disabled instead. See [Settings](Settings).

### Is the AI thing part of the app?

No. Flotilla was built hand-in-hand with an AI assistant, and that is a fact about how it was
written, not a feature of it. **There is no AI in the app**, no MCP server, no model integration,
and nothing phones a model at runtime.

### How many tests are there?

335 at the time of writing, all on the Foundation-only core. Run `swift test` for the current
number rather than trusting that one. The app layer has **no test target** — which is why
decisions that matter are pushed down into the core, and why some invariants are enforced by
script instead.
