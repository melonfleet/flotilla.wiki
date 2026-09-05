# Flotillafile

A **Flotillafile** describes machines and containers you want, in one file, so you can set up a
group of them without filling in a form each time. Think Vagrantfile rather than Docker Compose.

**Import Flotillafile…** reads one and turns it into **pre-filled run forms you still confirm**.

## It does not run anything

This is the important part, and it is a deliberate design decision rather than an unfinished
feature.

Importing a Flotillafile **creates nothing**. It parses and validates the file, then hands you
pre-filled forms. Every actual creation still goes through the same confirmation, the same
allowlist and the same mount policy as if you had typed it — at confirmation time, not at import
time.

There is no `flotilla up`. A file someone sent you cannot cause anything to happen on your Mac by
being opened.

The parser also **resolves no paths, reads no other files, and follows no includes or URLs**. A
Flotillafile is untrusted input, so the file you point at is the entire input.

## Apple's `container` has no such format

Worth stating plainly: this is entirely Flotilla's own. There is no compose, manifest or
declarative format anywhere in `container` — verified against the captured `--help` corpus for
every subcommand, not assumed.

## Format

JSON. `version` is required; everything else is optional.

```json
{
  "version": 1,
  "machines": [
    { "name": "builder", "image": "alpine:3.22", "cpus": 4, "memory": "8G", "homeMount": "ro" }
  ],
  "containers": [
    {
      "name": "web",
      "image": "docker.io/library/nginx:latest",
      "ports": ["8080:80", "127.0.0.1:9000:9000/tcp"],
      "env": ["KEY=VALUE", "DEBUG=1"],
      "volumes": ["shared-data:/data:ro", "/Users/shared:/host:rw"],
      "cpus": 2,
      "memory": "512M"
    }
  ]
}
```

`{"version": 1}` on its own is valid and does nothing.

### Machines

| Field | Required | Notes |
|---|---|---|
| `name` | yes | validated as an identifier |
| `image` | yes | use `alpine` — see [Machines](Machines) for why the others do not boot |
| `cpus` | no | omit to let the CLI apply its own default |
| `memory` | no | e.g. `8G`, `512M` |
| `homeMount` | no | `ro`, `rw` or `none` — three states, not a boolean, because the CLI has three |

### Containers

| Field | Required | Notes |
|---|---|---|
| `name` | yes | validated as an identifier |
| `image` | yes | any image reference the CLI accepts |
| `ports` | no | `8080:80`, or `127.0.0.1:9000:9000/tcp` to bind one interface |
| `env` | no | `KEY=VALUE` |
| `volumes` | no | named volume or host path — host paths are still subject to the mount policy |
| `cpus`, `memory` | no | omit for the CLI's defaults |

## Validation refuses rather than ignores

**An unknown key is an error.** The file is not decoded leniently and surplus fields are not
skipped, because a typo in a key you meant to set is exactly the case where silently ignoring it
produces the wrong container and no warning.

Every value is checked against **the same vocabulary the allowlist uses for the CLI** — the same
identifier rule, the same port-mapping shape, the same mount spelling. There is deliberately no
second, parallel definition of what a valid port looks like, because two definitions of one rule
disagree eventually and the disagreement is the bug.

## Limits, applied before most of the file is read

A Flotillafile may arrive from anywhere, so it is bounded structurally first:

| Limit | Default |
|---|---|
| File size | 1 MiB |
| Machines | 64 |
| Containers | 64 |
| Ports per container | 16 |
| Environment variables per container | 24 |
| Volumes per container | 16 |

Exceeding one is a clear error naming the limit — `"machines has more entries than the 64-entry
limit"` — not a truncated import that half-worked.

## What it does not cover

No health checks, no restart policies, no dependency ordering, no `depends_on`, no build steps.
It describes machines and containers, and that is all. Anything the run form cannot express, a
Flotillafile cannot express either — on purpose, since the file's whole job is to fill that form
in.
