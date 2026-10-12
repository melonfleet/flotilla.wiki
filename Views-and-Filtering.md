# Views, columns and filtering

Every list section — Containers, Images, Registries, Volumes, Networks, DNS, Machines, Kubernetes
and Hosts — shares the same controls in the same order. That is deliberate: whatever you learn on
one screen works on the others, and a control that moved between sections would read as a bug.

```
  select all   list / cards   Columns   Filter   search  ⋯  section actions   Refresh
```

The **filter sits nearest the search field** everywhere, because it did on most screens and the
exceptions looked broken. The toolbar also says when the section's list was last updated.

## Go To

**⌘K**, or **View ▸ Go To…**, opens one field that goes anywhere: a section, an action such as
**Run Container…** or **Add Host…**, or a container, group, image, volume, network, machine or host
by name. With nothing typed it lists the actions and sections — what you can do and where you can go
— rather than everything at once. A title that starts with what you typed comes first.

It opens things exactly the way a click elsewhere would, through the same request the menu command
or the row makes. So Go To adds no second route to any screen, and nothing it does skips a
confirmation.

It lives in the View menu rather than as a button in the window bar, where a toolbar's own
commands would be.

**⌘F** moves focus to the current section's search field.

## Table or cards

**The table is the default.** Cards are a toggle.

Cards were the original concept and lost on evidence: they stop scaling somewhere past twenty rows,
and a dense table is what you actually read when you are looking for one container among many.

**Cards are not a reduced view.** An early version made switching to cards silently cost you the
Copy actions, which is the kind of asymmetry that makes you distrust the toggle. A card now carries
the row's content, its own action cluster, and a CPU sparkline.

The two views also share **one sort order**. They did not always: the table used the sorted list
while the card grid used model order, so in Cards the "next" container in the detail stepper was
not the next card, and "N of M" indexed a list you were not looking at.

Selecting rows is a table thing. In Cards the select-all box is disabled, and its tooltip says to
switch to list view to select.

## Columns

**Columns** hides and shows columns. The set is per-section and remembered.

Once a host is paired, fleet sections gain a **Host** column. Volumes and Networks also gain **On
hosts**, on This Mac's rows: how many of the hosts that answered have one of the same name — "2 of
3" — with a mark when a host's copy differs from This Mac's. See
[Volumes and networks](Volumes-and-Networks).

Worth knowing: the table **fills the pane**. An earlier version capped its height by a computed
row count to hide the placeholder rows macOS draws past the last row — and the real rows are
taller than the constant assumed, so the space computed for five containers held four and the
fifth had to be scrolled to, inside a pane with a large empty margin below it. No constant can be
right for long, because row height depends on font, control size and whether a cell wraps.

## Filtering and searching

**Filter** narrows by state — running, stopped, and so on — or by whatever that section has to
choose between: platform for images, user-defined or built-in for networks, sign-in status for
registries. **Search** matches on name and the other text in the row.

They compose, and the empty state tells you which kind of empty you are looking at: *nothing
exists* and *nothing matches your filter* are different situations, with **Clear Filter** offered
for the second. Drawing the same blank pane for both makes you doubt the filter you just set.

### The host filter

Once a host is paired, the filter gains a **Host** section: all hosts, This Mac, or one paired
host. In Volumes and Networks, **New…** starts on the Mac the filter is set to, so a list narrowed
to one host creates there.

A host that has not answered recently is still listed, with the age of what it last reported,
rather than vanishing from the list — a row that disappears looks like a container that was
deleted.

### Search words in Containers

The Containers search field reads a small grammar as well as plain words:

- `is:running`, `is:stopped`
- `image:postgres`
- `host:mini`
- `tag:database`

Every part must match: `is:running image:postgres db` is running Postgres containers with "db"
somewhere in them. Matching is case-insensitive and by substring, as plain search is. Quotes keep a
value's spaces: `host:"Studio Mac"`.

A word the grammar does not know — `foo:bar`, or `is:` with a value it does not take — is searched
for as written, so nothing you type is silently dropped. The Notifications list and Go To match
words the same way; other sections use plain text search.

## Tags

Tags are coloured labels you put on containers, machines, volumes, networks and hosts, from the
row's **Tags** menu or the bulk bar. They are stored by Flotilla on this Mac and never sent to the
runtime. **Settings ▸ Tags** renames, recolours and deletes them; see [Settings](Settings). The
`tag:` search word finds them in Containers.

Hosts also carry **built-in tags** that Flotilla sets itself: **This Mac** on the one you are
using, and **Admin** or **Host** from each Mac's role. They are drawn with a symbol instead of a
coloured dot, so they read as facts about the Mac rather than labels someone chose. They are not
stored and cannot be removed — they are read from the Mac's state each time, so they cannot fall
out of step with it.

## Sorting

Click a column header. The default is **by name**, not running-first.

Running-first was the original decision and using the app disproved it: stopping a container moved
its row to the bottom, so the thing you had just acted on left the place you were looking. The
state column is still sortable, so running-first is one click away.

## Selecting more than one

The table multi-selects. With a selection, a bulk bar appears with **Start**, **Stop**,
**Restart** and **Delete**, and the count of what is selected shown alongside it, so you can see
the scope before you act. The right-click menu spells the count into the item itself —
*Delete 4…* A selection can span Macs; the confirmation says which Macs the items are on.

**Bulk deletion always asks, and that cannot be turned off.** The *Confirm destructive actions*
setting governs single items only. A setting that appeared to disable bulk confirmation once
existed, had no code reading it, and is gone — mandatory is what already shipped.

**Double-clicking with several rows selected opens nothing.** The table hands back a *set*, so
"the one you clicked" is not recoverable from it, and opening an arbitrary member would sometimes
open the wrong container.

## Refresh

**Refresh** forces one now. Otherwise containers and their stats refresh on the poll interval, and
machines, images, volumes and networks every sixth tick — see [Overview](Dashboard). Paired hosts
are asked every 30 seconds while they answer, and less often while they do not.

## Published ports: Copy is the primary action

On a container with published ports, **Copy** is the main action and **Open** is secondary — and
its tooltip says what it assumes rather than implying every port answers HTTP.

The reason is a real mistake: clicking Open on a container publishing 8080 returned "empty
response". The link was working perfectly; the container was running `sleep` with nothing
listening. **A published port is not necessarily HTTP.** Offering "Open in browser" next to
Postgres on 5432 overpromises, whereas an address is useful whatever is behind it — `psql`,
`redis-cli`, or a browser.
