# The dashboard

What the whole Mac is doing, in three bands — **Hosts**, **Pressure** and **Resources** —
above a table of **running** containers with their CPU, memory, I/O and PIDs. Stopped containers
are not in it; the table is about what is consuming something right now.

**Range** switches the pressure graph between **5m**, **15m** and **1h**. A container's row has
**Open** to jump to it, and anything unhealthy is collected under **Needs attention**.

## The numbers, and why they differ from Activity Monitor

Two things here are easy to get wrong, and Flotilla got both wrong once before measuring properly.

**Memory "used" is App Memory + Wired + Compressed.** An earlier version summed
`active + inactive + wired + compressed` and reported memory at 96–98% permanently. `inactive_count`
is reclaimable file cache, and Activity Monitor excludes it — which is why the gauge always read
full and was therefore worse than no gauge at all. The current figure is cross-checked against
`top` at the same instant.

**RAM is reported in binary units, disk in decimal.** A 64 GiB Mac reads "64 GB" everywhere else in
macOS, so reporting it as "68.72 GB" — which is what a decimal formatter does — invites the obvious
question. Disk sizes stay decimal because that is the convention for storage. The two conventions
genuinely differ by medium, and matching each is better than picking one and being wrong half the
time.

## Refresh cadence

Containers and their stats have **two separate intervals** — *Refresh containers every* and
*Refresh stats every* in [Settings](Settings) — because sampling stats is more expensive than
listing containers and tying them together would mean paying the higher cost for both. Machines,
images, volumes and networks refresh every **sixth** container tick.

That is a deliberate compromise. Refreshing all five collections every tick would spawn several
processes a second for state that barely changes; refreshing them only when you look at them meant
the Activity feed and the sidebar counts were silently wrong until you visited the screen.

## Activity

A feed of what changed, with **Kind** and **Subject** filters, **Clear filters** when you have set
both and want out, and drill-down from an entry to the thing it happened to. The same feed appears
as a collapsible **Recent activity** strip at the bottom of the container and machine sections, so
you can see what just happened without leaving the list.

Two kinds of entry end up in it:

- **Observed transitions** — the poll loop comparing one refresh with the next.
- **Performed actions** — recorded by whatever performed them.

Both exist because a poll loop cannot see an action with no net state change. A **restart** of a
running container ends with it running, so comparing refreshes finds nothing; a stop-then-start
from the CLI produced no event at all. Start and stop each leave a lasting state, which is why
only those two ever showed up before actions were recorded directly.
