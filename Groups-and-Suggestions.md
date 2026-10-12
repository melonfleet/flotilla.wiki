# Groups and suggestions

A **group** is a saved, ordered set of containers that start and stop together — an app and its
database, say. **Suggestions** are ready-made starting points: whole stacks created as groups, and
single volumes, networks, machines, clusters and DNS domains that fill in a form for you.

## Groups

A group shows in the Containers list as one row — a half dot and "2 of 3 running" — with its members
beneath it. See [Containers](Containers#groups) for the row and its menu.

### What a group is, and what it is not

A group is **a remembered form submission, not an orchestrator**. Starting one issues the same
`container run` for each member that the Run form would issue for one container, through the same
allowlist. It adds no new command to what Flotilla may run.

So there are **no health checks** — nothing keeps watching after the last command returns — and
**no restart policy**, because Flotilla cannot reliably observe that a container failed. There is
**no `docker-compose.yml` import** either: a Compose file describes dependencies, health checks and
scaling, none of which a group honours, and quietly dropping most of its meaning would promise more
than Flotilla does. Groups run on This Mac.

### New Group

**+ ▸ New Group…** in Containers, or **File ▸ New Group…** (⌃⌘O). It works without `container`
running: a group is Flotilla's own record until it is started.

- **Name** — yours alone. It is never passed to `container`, and no container is named after it.
- **Network** — chosen once, for the whole group, because networks are isolated from one another: a
  group spread across two would be a group whose halves cannot talk. It applies when a member is
  first created; one that already exists keeps its network until it is recreated.
- **Services** — started in this order, top to bottom, and stopped in reverse. Each has the Run
  form's fields, plus **From the Keychain** and **Ready when port answers**, below. Its **Name** is
  required here: a group finds what it started by name, and an unnamed container gets a random one
  the group could never find again. A name another group uses is refused, since two groups each
  owning a `db` could never both run.

The **Volumes** field warns that a fresh named volume is owned by root, so an image that runs as a
non-root user and does not fix that itself — Redis is one — fails to write to it, and stops.

### Start, Stop and readiness

**Start** goes down the list. A member whose container already exists is *started*; one that does
not is *created*, because `container run` would refuse a name already taken. A member that is already
running is left alone.

Listed first means **launched** first, not **ready** first. A database takes a few seconds to accept
connections, and an app started in that gap fails. So a member can name **Ready when port answers**:
the port inside the container — 5432 for PostgreSQL, 3306 for MySQL or MariaDB — whether or not it is
published. Start then waits **up to two minutes** for that port to accept connections before
starting the next member. If it gives up, or the member stops while it waits, it says which service
and port, and what was already started. There is no wait after the last member.

Only **Start** and **Restart** wait. Nothing watches the service afterwards, and if Flotilla quits half
way, the rest are not started. It is a bounded check that says when it gives up, not a fixed pause
that only looks as if it works.

**Stop** goes up the list, bottom to top, so an app stops before its database.

The group's running state is **never stored**. It is worked out from the live container list each
time, so it stays right when someone stops a member from the table, the menu bar or Terminal.

### Passwords

A member's **From the Keychain** variables hold a password's **name**, not its value. The value lives
in this Mac's login Keychain and is read when the member is created. Two members may name the same
secret, which is how an app and its database agree on a password nobody typed.

The group's **Passwords** section lists each one with **Show**, **Copy** and **Generate New**.
Passwords never go into Flotilla's settings or an export. Every value is read before anything starts,
so a missing one stops the group cleanly rather than half way through. A new password only matters
for containers created afterwards, with fresh volumes: an existing database keeps the password it
was set up with, and Flotilla says so first.

**Save to File…** writes the group as a [configuration file](Sharing-and-Export), and says what it
left out.

## Suggestions

### Stacks

**+ ▸ Suggestions…** in Containers, the empty Containers list, or **File ▸ Suggestions ▸ Stacks…**.
Five, each pinned to versions pulled and tested before release:

- **PostgreSQL + pgAdmin**
- **WordPress + MariaDB**
- **Redis + RedisInsight**
- **MySQL + phpMyAdmin**
- **Prometheus + Grafana**

**Use…** opens a short form where every field has a working default, so **Create** works untouched:

- **Name** — the start of everything it makes: `blog` gives `blog-db`, `blog-site`, `blog-db-data`
  and `blog-net`.
- **Network** — a new one of its own, which keeps the stack apart, or an existing one.
- **\<Service\> on this Mac** — the port each web page opens on, at `127.0.0.1` only, never your
  network.
- **Settings** — the stack's few choices, such as database and user names.
- **Services find each other** — decided by this Mac's DNS setting. With a domain in use for
  containers, services reach each other by name; without one, Flotilla publishes each database on
  the network's gateway, reachable from this Mac and its containers but never from your network.
- **Passwords** — generated now and kept in the Keychain.

The rail shows what it **will create** and which images it **pulls first**. The stack is then left
ready to start from its row in Containers, with **Getting started** notes on the group's screen, such
as which account to sign in to pgAdmin with.

Volumes are used only where the image fixes their ownership itself. pgAdmin, Grafana, Prometheus,
RedisInsight and Redis cannot write to a fresh root-owned volume, so their state lives in the
container: it survives Stop and Start, but not Delete. Where a licence is not a permissive one —
Redis and RedisInsight — the form says so.

### Everything else

Volumes, Networks, Machines, Kubernetes and DNS each have **+ ▸ Suggestions…**, also under **File ▸
Suggestions**. Their **Use…** fills in that section's ordinary form, which you check and save as if
you had typed it:

- **Volumes** — PostgreSQL, MySQL or MariaDB and MongoDB data, each showing the path where the image
  expects it, because a volume mounted at the wrong path stores nothing.
- **Networks** — an application network, a frontend tier and a host-only backend.
- **Machines** — Alpine, AlmaLinux 9 and AlmaLinux 10, each booted on `container` 1.5.0 before
  release. Stock Ubuntu and Debian cannot be machines: Apple needs `/sbin/init` in the image.
- **Kubernetes** — Starter (2 CPUs, 2 GB), Standard (4 CPUs, 8 GB) and Disposable, which is removed
  when it stops.
- **DNS** — `test` and `internal` for container names, and `host.container.internal` as a host alias.

A name already taken moves on to `-2`, `-3`, and so on. A DNS domain does not: a domain that exists is
the same domain, and the form says so.
