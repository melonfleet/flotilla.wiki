# Logs and diagnostics

## The aggregated feed

**Logs** in the sidebar combines the **running** containers and machines into one feed, each line
tagged with where it came from.

The controls: **Kind** picks ordinary output or the **Boot** log; a source selector offers
**All sources** or any individual container or machine; **Lines** caps the request at 100, 200,
500 or 1000; and **Refresh** re-reads. Stopped things are not in the feed — there is nothing running to
read from.

It was per-source blocks first, which reads well with two containers and turns into a scrolling
exercise with five. One stream you can filter is almost always what you actually want.

Three settings, on the Advanced tab — see [Settings](Settings):

- **Lines requested when opening logs** — how many are asked for per source.
- **Log buffer cap per container** — how many are retained in memory.
- **Show timestamps**.

## Logs are snapshots, not a live tail

`logs --follow` is **not implemented**. Every read is one bounded invocation, which means the feed
updates on refresh rather than streaming continuously.

This is a real limitation and it is listed as one. Live following needs an async streaming API,
because the current execution model reads a command's output to EOF — and a streaming command
never reaches EOF, so asking for one through this runner is an infinite read followed by a
guaranteed timeout.

## Output ceilings

Each stream of each command is capped at **4 MiB**. Past the ceiling, output is read and
**discarded** rather than the read being stopped — stopping the read is what re-creates the
deadlock the ceiling exists to prevent.

When it happens, the result is **reported as truncated** rather than presented as complete. A
truncated log that says so is usable; one that silently ends is misleading.

## Support bundle

**Settings → Support Bundle** produces a redacted diagnostics archive: a snapshot of the app's
state, its error log, and environment detail.

**Redaction is the point of it**, and it is tested adversarially. The redactor covers home
directory paths, credentials embedded in URLs, private keys and certificates, tokens, and bare
account-name fields.

That last category exists because of a real failure: the machine Inspect panel printed "Secrets
are redacted" above `userSetup.username: <the account name>`. Every rule matched a *path* like
`/Users/<name>`; nothing matched a bare account field — so the host user's own name was displayed
and handed out by Copy JSON, under a note promising otherwise. **A note claiming a protection is
a promise the code has to keep.**

Bare `user` is deliberately *not* redacted, because container configuration uses it for the
runtime user and redacting it would destroy information you need.

## Inspect

Containers and machines both have an **Inspect** tab, and both use the same table and the same
flattening walk. They did not always: the machine tab shipped JSON-only because the row view was
private to the container view, which meant a fix to one could not reach the other.
