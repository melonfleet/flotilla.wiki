# Containers

The primary view is a **table**, with cards as an alternate toggle. Cards were the original
concept and lost on evidence: they stop scaling somewhere past twenty rows, and a screenshot of a
dense UI is what you are actually trying to read.

## The toolbar

Every section shares the same toolbar shape and the same control order, so nothing moves as you
change section. Table or cards, hideable columns, state filter, search, sorting, multi-select and
bulk actions are all covered in **[Views and filtering](Views-and-Filtering)**.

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

## Container detail

Click the name — the name itself, not a button next to it. Detail is **embedded in the window**,
with a Back button and a stepper through the containers *as currently filtered and sorted*.

Tabs: **Overview · Processes · Logs · Terminal · Files · Inspect · Configuration**

Reopening a container returns you to the tab you were last on for it.

- **Overview** — state, image, published ports, addresses, uptime. Ports offer **Copy** as the
  primary action; see [Views and filtering](Views-and-Filtering) for why Open in browser is not.
- **Processes** — what is running inside.
- **Logs** — this container's output. The combined feed is in the sidebar's Logs section.
- **Terminal** — a real shell. See [Terminal](Terminal).
- **Files** — browse the filesystem, copy files in and out. See [Files](Files).
- **Inspect** — the full `inspect` payload as a table, with **Copy JSON** (secrets redacted).
- **Configuration** — what the container was created with.

## What you cannot edit, and why

**A container has no editable settings.** This is not an omission — `container` has no `update`
subcommand, so there is nothing Flotilla could call. Rather than offer a settings screen that
could never save, the overflow menu has **Run Again with Changes…**, which opens a prefilled
create form.

That prefill **does not carry environment variables**, and the sheet says so. `inspect` returns the
image's own environment mixed with what you set, with nothing distinguishing them — so carrying
them over would silently reapply the image's defaults as if you had chosen them.

## Copy

The overflow menu copies the container's ID, its IP address, the `container` command that would
recreate it, or the full inspect JSON with secrets redacted. All of it is available in Cards too.

## Starting from a file instead of a form

**Import Flotillafile…** reads a declarative description of machines and containers and turns it
into pre-filled forms you still confirm. See [Flotillafile](Flotillafile).
