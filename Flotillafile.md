# Flotillafile

A **Flotillafile** describes machines and containers in one file. Think Vagrantfile rather than
Docker Compose.

## What the app actually does with one, today

**Import Flotillafile…** is in the **machine create form**, and it is machine-only:

- It parses and validates the file.
- It loads the **first machine** into the form's fields.
- If the file declares more, a banner says what was **left behind** — loading several machines into
  one form is not possible, and pretending otherwise would lose the rest silently.
- You still press **Save**, with the validated command preview showing exactly what will run.

**Containers in the file are not imported.** The format describes them and the parser validates
them, but no part of the UI consumes them yet. If your file has only containers, the import reports
*"That Flotillafile declares no machines."*

That gap is worth knowing before you write a large file expecting it to be applied.

## It does not run anything

Importing **creates nothing**. Every creation still goes through the same confirmation, the same
allowlist and the same mount policy as if you had typed it — at Save time, not at import time.

There is no `flotilla up`. A file someone sent you cannot cause anything to happen by being
opened. The parser also **resolves no paths, reads no other files, and follows no includes or
URLs**: the file you point at is the entire input.

The file panel does not insist on a particular extension, because the parser takes JSON from
anywhere and an extension it cannot rely on is not a check.

## Apple's `container` has no such format

This is entirely Flotilla's own. There is no compose, manifest or declarative format anywhere in
`container` — verified against the captured `--help` corpus for every subcommand, not assumed.

## Format

JSON. `version` is required; everything else is optional. `{"version": 1}` is valid and does
nothing.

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

### Machines — the part the app reads

| Field | Required | Notes |
|---|---|---|
| `name` | yes | validated as an identifier |
| `image` | yes | use `alpine`; see [Machines](Machines) for why the others do not boot |
| `cpus` | no | omit to let the CLI apply its own default |
| `memory` | no | e.g. `8G`, `512M` |
| `homeMount` | no | `ro`, `rw` or `none` — three states, not a boolean, because the CLI has three |

### Containers — parsed and validated, not yet imported

| Field | Required | Notes |
|---|---|---|
| `name`, `image` | yes | |
| `ports` | no | `8080:80`, or `127.0.0.1:9000:9000/tcp` to bind one interface |
| `env` | no | `KEY=VALUE` |
| `volumes` | no | named volume or host path; host paths are still subject to the mount policy |
| `cpus`, `memory` | no | |

Note the format is **narrower than the Run form**, which also offers a **Command** and **Detach
(run in background)**. Neither has a Flotillafile field.

## Validation refuses rather than ignores

**An unknown key is an error.** Surplus fields are not skipped, because a typo in a key you meant
to set is exactly the case where silently ignoring it produces the wrong machine and no warning.

Values are checked against the same vocabulary the allowlist uses for the CLI — the same
identifier rule, the same port-mapping shape, the same mount spelling — so there is no second
definition of what a valid port looks like to drift out of step.

## Limits, applied before most of the file is read

| Limit | Default |
|---|---|
| File size | 1 MiB |
| Machines | 64 |
| Containers | 64 |
| Ports per container | 16 |
| Environment variables per container | 24 |
| Volumes per container | 16 |

Exceeding one gives a clear error naming the limit — *"machines has more entries than the
64-entry limit"* — not a truncated import that half-worked.

## What it does not cover

No health checks, no restart policies, no dependency ordering, no build steps. It describes
machines and containers, and that is all.
