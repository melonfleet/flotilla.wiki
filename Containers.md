# Containers

The primary view is a **table**, with cards as an alternate toggle. Cards were the original
concept and lost on evidence: they stop scaling somewhere past twenty rows, and a screenshot of a
dense UI is what you are actually trying to read.

## The toolbar

Every section shares the same toolbar shape and the same control order, so nothing moves as you
change section:

`list / cards` · `Columns` · `Filter by state` · `search` · … · section actions · `Refresh`

The **filter sits nearest the search field** on every screen. Columns can be hidden. Sorting is by
column header.

## Sorting: name, not state

The table sorts by **name** by default, not running-first.

Running-first was the original decision and using the app disproved it: stopping a container moved
its row to the bottom, so the thing you had just acted on left the place you were looking. With a
screenful of rows that is a hunt every time. The state column is still sortable, so running-first
is one click away when you want it.

## Row actions

Each row carries `Stop` (or `Start`), `Restart`, an overflow menu, and `Delete`. They are always
visible, icon-only, and on the row they act on — rather than appearing on hover or requiring you
to select the row first.

**Deleting always asks.** Bulk deletion always asks and cannot be turned off. `Delete` on a single
container honours the *Confirm destructive actions* setting.

That rule lives in one place — `DeletePolicy` in the core, which is tested — rather than being
reimplemented per screen. The reason is instructive: there used to be five private copies of the
confirmation logic, and collapsing them into one exposed a context menu that deleted with **no
confirmation at all**, two lines away from a button that always asked.

## Double-click

Double-clicking a row opens that container. If several rows are selected, double-clicking opens
**nothing** — because the selection is a set and "the one you clicked" is not recoverable from it,
so opening an arbitrary member would sometimes open the wrong container.

## Container detail

Click the name — the name itself, not a button next to it. Detail is **embedded in the window**,
with a Back button and a stepper through the containers *as currently filtered and sorted*.

Tabs: **Overview · Processes · Logs · Terminal · Files · Inspect · Configuration**

Reopening a container returns you to the tab you were last on for it.

## What you cannot edit, and why

**A container has no editable settings.** This is not an omission — `container` has no `update`
subcommand, so there is nothing Flotilla could call. Rather than offer a settings screen that
could never save, the overflow menu has **Run Again with Changes…**, which opens a prefilled
create form.

That prefill **does not carry environment variables**, and the sheet says so. `inspect` returns the
image's own environment mixed with what you set, with nothing distinguishing them — so carrying
them over would silently reapply the image's defaults as if you had chosen them.

## Copy

The overflow menu can copy the container's ID, name, or the command that would recreate it.
Switching to Cards does not cost you any of it — an early version dropped Copy in card mode, which
is the kind of asymmetry that reads as a bug.
