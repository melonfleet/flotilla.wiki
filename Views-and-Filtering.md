# Views, columns and filtering

Every list section — Containers, Images, Volumes, Networks, Machines — shares the same controls in
the same order. That is deliberate: whatever you learn on one screen works on the others, and a
control that moved between sections would read as a bug.

```
  list / cards   Columns   Filter   search  ⋯  section actions   Refresh
```

The **filter sits nearest the search field** everywhere, because it did on most screens and the
exceptions looked broken.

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

## Columns

**Columns** hides and shows columns. The set is per-section and remembered.

Worth knowing: the table **fills the pane**. An earlier version capped its height by a computed
row count to hide the placeholder rows macOS draws past the last row — and the real rows are
taller than the constant assumed, so the space computed for five containers held four and the
fifth had to be scrolled to, inside a pane with a large empty margin below it. No constant can be
right for long, because row height depends on font, control size and whether a cell wraps.

## Filtering and searching

**Filter** narrows by state — running, stopped, and so on. **Search** matches on name and image.

They compose, and the empty state tells you which kind of empty you are looking at: *no containers
exist* and *none match your filter* are different situations, and drawing the same blank pane for
both makes you doubt the filter you just set.

## Sorting

Click a column header. The default is **by name**, not running-first.

Running-first was the original decision and using the app disproved it: stopping a container moved
its row to the bottom, so the thing you had just acted on left the place you were looking. The
state column is still sortable, so running-first is one click away.

## Selecting more than one

The table multi-selects. With a selection, a bulk bar appears with **Start**, **Stop**,
**Restart** and **Delete**, and the count of what is selected shown alongside it, so you can see
the scope before you act. The right-click menu spells the count into the item itself —
*Delete 4…*

**Bulk deletion always asks, and that cannot be turned off.** The *Confirm destructive actions*
setting governs single items only. A setting that appeared to disable bulk confirmation once
existed, had no code reading it, and is gone — mandatory is what already shipped.

**Double-clicking with several rows selected opens nothing.** The table hands back a *set*, so
"the one you clicked" is not recoverable from it, and opening an arbitrary member would sometimes
open the wrong container.

## Refresh

**Refresh** forces one now. Otherwise containers and their stats refresh on the poll interval, and
machines, images, volumes and networks every sixth tick — see [The dashboard](Dashboard).

## Published ports: Copy is the primary action

On a container with published ports, **Copy** is the main action and **Open** is secondary — and
its tooltip says what it assumes rather than implying every port answers HTTP.

The reason is a real mistake: clicking Open on a container publishing 8080 returned "empty
response". The link was working perfectly; the container was running `sleep` with nothing
listening. **A published port is not necessarily HTTP.** Offering "Open in browser" next to
Postgres on 5432 overpromises, whereas an address is useful whatever is behind it — `psql`,
`redis-cli`, or a browser.
