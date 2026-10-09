# Containers

The primary view is a **table**, with cards as an alternate toggle. Cards were the original
concept and lost on evidence: they stop scaling somewhere past twenty rows, and a screenshot of a
dense UI is what you are actually trying to read.

## The toolbar

Every section shares the same toolbar shape and the same control order, so nothing moves as you
change section. Table or cards, hideable columns, state filter, search, sorting, multi-select and
bulk actions are all covered in **[Views and filtering](Views-and-Filtering)**.

## Row actions

Each row carries the lifecycle controls, an overflow menu and `Delete`, icon-only and on the row
they act on rather than appearing on hover. Which controls appear depends on state — a stopped
container has no Restart, and the slot holds a placeholder so the columns stay aligned.

**Bulk deletion always asks and cannot be turned off.** Single-item deletion asks only when
*Confirm destructive actions* is on in Settings — turn it off and a single Delete goes straight
through.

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
subcommand, so there is nothing flotilla could call. Rather than offer a settings screen that
could never save, the overflow menu has **Run Again with Changes…**, which opens a prefilled
create form.

That prefill **does not carry environment variables**, and the sheet says so. `inspect` returns the
image's own environment mixed with what you set, with nothing distinguishing them — so carrying
them over would silently reapply the image's defaults as if you had chosen them.

## Copy

The overflow menu has **Details…**, jumps straight to **Logs**, **Terminal**, **Configuration**
or **Inspect**, offers **Force Kill** alongside the ordinary stop, and a **Copy** submenu with
**Name**, **Image**, **IP Address** and **Port URL**. All of it is available in Cards too.

The Inspect tab has its own **Copy** — the full payload with secrets redacted — plus **Save…**, a
**JSON / Table** toggle and a **Filter keys** field.

## The Logs tab's own controls

Separate from the sidebar's combined feed. Left to right: **Copy** and **Save…**, then
**Reload** and **Live**, then an options button holding **Boot Log** and **Timestamps**, then the
search field. Every button is an icon with its name in the tooltip, and the Inspect tab beside it
is laid out the same way.

Lines always wrap, left-aligned, the way Console shows a log. There used to be a **Wrap**
checkbox; with it off the text was centred and looked shrunken, which is not something anyone
wanted, so the option went rather than being repaired.

**Live** is a real stream, not a faster refresh. flotilla runs `container logs --follow` and
appends each line as it is written, keeping the newest in view — the same thing Console does. Turn
it off, leave the tab, or close the window and the stream stops with it. Only Live lines carry a
true timestamp: the ones fetched in a batch share the moment you fetched them, because
`container logs` has no `--timestamps` of its own.

The machine Logs tab is this same screen. They used to be two, and the machine's had none of it.
