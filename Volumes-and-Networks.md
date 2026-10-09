# Volumes and networks

Both sit under **Containers** in the sidebar, because that is what they are for. Both get the same
shapes as every other section: table or cards, hideable columns, filter, search and row actions.

Unlike containers and machines, they have **no embedded detail screen** — **Inspect** opens a
sheet, which is the right weight for something with this little state. Both also have a **Copy**
submenu on the row.

## Volumes

A volume is storage that outlives the container using it. Without one, everything a container
writes disappears when it is removed.

**Create a volume…** in the Volumes toolbar. A volume needs only a name, and the name is validated
as an identifier before anything runs.

**Delete** removes one. When *Confirm destructive actions* is on it asks first, naming the volume
rather than saying "this item" — a volume is exactly the kind of thing you do not want to delete
the wrong one of. Deleting several always asks.

The empty state reads *"Create one to persist data across container runs."* — it says what a
volume is *for*, on the assumption that if you have none you may not yet know.

### Using one

In the run form's volume field, or a Flotillafile's `volumes` list:

```
shared-data:/data          a named volume, mounted read-write
shared-data:/data:ro       read-only
/Users/shared:/host:rw     a host path — subject to the mount policy
```

A **named volume** is always allowed; flotilla manages it. A **host path** is a bind mount and is
governed by the mount policy, which denies host paths by default. See
[Security model](Security-Model).

### A decoding note worth knowing

`container volume inspect` and `volume ls` nest their real payload under `configuration` and
`status`. An early hand-written fixture flattened it, which matched the models but not reality — so
the decoder **threw the moment a real volume existed**, with a green test suite throughout.

Every fixture in this project is now captured from the live CLI. It is the single most useful rule
here.

## Networks

A network gives a set of containers their own isolated addressing, so they can reach each other by
name without publishing ports to your Mac.

**Create a network…** in the Networks toolbar. The detail view shows **addressing** — the subnet
and gateway the runtime assigned.

**Delete** removes one, asking first when *Confirm destructive actions* is on. The **built-in
network cannot be deleted**, and its delete button is *disabled* rather than spinning forever — an early version passed "you cannot delete
this" as the *busy* flag, so the button span indefinitely, claiming the app was working when it was
actually refusing. **Busy and unavailable are different states** and now have separate parameters.

The empty state reads *"Create one to give containers an isolated network."*

### Columns and filters

Networks filter by **built-in or user-defined** and can show **Labels**. Volumes can show
**Size**, **Labels** and **Driver**. Both sets are hideable like any other column.
