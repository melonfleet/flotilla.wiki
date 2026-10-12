# Containers

The primary view is a **table**, with cards as an alternate toggle. Cards were the original
concept and lost on evidence: they stop scaling somewhere past twenty rows, and a screenshot of a
dense UI is what you are actually trying to read.

Once you have paired a host, the list is the **fleet's**: This Mac's containers and every paired
host's, in one table, with a **Host** column saying where each one runs. The **Host** filter
narrows it to one Mac. Groups are rows in the same list — see [Groups](#groups) below.

## The toolbar

Every section shares the same toolbar shape and the same control order, so nothing moves as you
change section. Table or cards, hideable columns, the filter, search, sorting, multi-select and
bulk actions are all covered in **[Views and filtering](Views-and-Filtering)**.

The filter here asks two independent questions — **State**, and **Show**: **Groups and
containers**, **Groups only** or **Containers only** — plus **Host** once a host is paired. The
search field takes `is:running`, `image:`, `host:` and `tag:` as well as plain words.

The **+** menu has **Run Container…**, **New Group…** and **Suggestions…**. The same three are in
the **File** menu, and **Go To…** (⌘K) reaches them too.

## Running a container

**Run Container…** opens an embedded form with a **live command preview**, validated by the same
allowlist call that will run it, so the preview cannot show a command as accepted that `container`
would then refuse.

- **Run on** — which Mac, once a host is paired. On another Mac, host folders cannot be mounted:
  only named volumes. The preview is checked against that host's rules, not This Mac's.
- **Image reference**, **Name**.
- **Ports** — a bare port is refused, because the CLI needs both halves. Without a host IP the
  port is reachable from your whole network, not just this Mac, and the form says so.
- **Network** — chosen now, because neither the CLI nor Flotilla can move a container onto a
  network after it exists. Without a DNS domain, names do not resolve between containers; see
  [DNS](DNS).
- **Environment variables** — `KEY=VALUE`. The CLI also accepts a bare `KEY` to inherit that
  variable from this Mac; Flotilla refuses it, because it exports your shell environment into the
  container without saying which values went.
- **Volumes** — a named volume, or an absolute path on this Mac. The destination cannot be `/`.
- **Command** — left empty, the image runs its own entrypoint.
- **Detach**, **Architecture**, **Rosetta inside the container**, and **Limit CPU and memory**.
  Defaults come from Settings ▸ Resources.

**Architecture** is **Automatic**, **arm64** or **amd64**. Automatic runs the arm64 build on Apple
silicon; amd64 runs the Intel build under Rosetta. An image with only one build ignores the choice.

**Rosetta inside the container** is a different thing, and it is easy to confuse the two. It lets
an arm64 container run Intel (x86-64) programs as well. It is not needed to run an amd64 image, and
it needs Rosetta installed on the Mac the container runs on.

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

### On a host

A paired host's container has the same lifecycle — **Start**, **Stop**, **Restart**, **Force
Kill**, **Delete…** — plus tags and **Copy**, which adds the **Host**. Each is a bounded request over
the fleet connection, checked by the host's own allowlist; none of them opens a shell there.

Items that open This Mac's own tools are not offered for a host's container: **Terminal**,
**Files** and **Run Again with Changes…**.

## Container detail

Click the name — the name itself, not a button next to it. Detail is **embedded in the window**,
with a Back button and a stepper through the containers *as currently filtered and sorted*.

Tabs: **Overview · Terminal · Logs · Inspect**, then **Processes · Files** after a divider.

The first four are the tabs a [machine](Machines) also has, in the same order, so moving between a
container and a machine does not move the tabs under you. What only a container can offer comes
after the divider. Reopening a container returns you to the tab you were last on for it, for as
long as Flotilla runs.

- **Overview** — state, image, published ports, addresses, uptime. Ports offer **Copy** as the
  primary action; see [Views and filtering](Views-and-Filtering) for why Open in browser is not.
- **Terminal** — a real shell. See [Terminal](Terminal).
- **Logs** — this container's output. The combined feed is in the sidebar's Logs section.
- **Inspect** — the full `inspect` payload, as a table or as JSON.
- **Processes** — what is running inside.
- **Files** — browse the filesystem, copy files in and out. See [Files](Files).

A host's container has **Overview**, **Logs**, **Inspect** and **Processes** only.

## What you cannot edit, and why

**A container has no editable settings.** This is not an omission — `container` has no `update`
subcommand, so there is nothing Flotilla could call. Rather than offer a settings screen that
could never save, the overflow menu has **Run Again with Changes…**, which opens a prefilled
create form. It does not delete the original; that stays a separate, confirmed decision.

That prefill **does not carry environment variables or volume mounts**, and the sheet says so.
`inspect` returns the image's own environment mixed with what you set, with nothing distinguishing
them — so carrying them over would silently reapply the image's defaults as if you had chosen
them. Mounts are not modelled in what the runtime reports, and guessing would be inventing data.

The name gets a suffix, because the original still exists and `container run --name web` fails
while `web` is there. A host port that something else already holds — almost always the original,
still running — is dropped rather than prefilled, and the sheet names it. Copying `8080:80`
verbatim produced a container that could not bind and stopped at once.

## The overflow menu

**Details…**, then straight to **Logs**, **Terminal** (when it is running) or **Inspect**. Then the
whole lifecycle — **Start**, **Stop**, **Restart** and **Force Kill** — always in that order, with
the ones that do not apply greyed out rather than missing, so the item under the pointer does not
depend on the row you opened. **Force Kill** is for the container that ignores its stop signal;
the only alternative used to be deleting it.

Then **Run Again with Changes…**, **Tags**, and a **Copy** submenu with **Name**, **Image**,
**Ports**, **IP / Network** and **Port URL** — the last a `http://localhost:` address you can paste
into a browser, left out when nothing is published. Then **Delete**. All of it is available in
Cards too.

The Inspect tab has its own **Copy JSON** — the payload with secrets redacted — plus **Reload**, a
**Table / JSON** toggle and a **Filter keys** field. Redaction there is narrower than in a support
bundle: image digests and mount paths stay, because they are what you inspect for, while tokens,
certificates, URL credentials and `KEY=value` secrets still go.

## The Logs tab's own controls

Separate from the sidebar's combined feed. Left to right: **Copy** and **Save…**, then
**Reload** and **Live**, then an **Options** button holding **Boot Log** and **Timestamps**, then the
search field. Every button is an icon with its name in the tooltip, and the Inspect tab beside it
is laid out the same way.

Lines always wrap, left-aligned, the way Console shows a log. There used to be a **Wrap**
checkbox; with it off the text was centred and looked shrunken, which is not something anyone
wanted, so the option went rather than being repaired.

**Live** is a real stream, not a faster refresh. Flotilla runs `container logs --follow` and
appends each line as it is written, keeping the newest in view — the same thing Console does. Turn
it off, leave the tab, or close the window and the stream stops with it. Only Live lines carry a
true timestamp: the ones fetched in a batch share the moment you fetched them, because
`container logs` has no `--timestamps` of its own. A host's container streams too, through that
host's own follow.

The machine Logs tab is this same screen. They used to be two, and the machine's had none of it.

## Groups

A group is a saved, ordered set of containers that start and stop together. It shows in this list
as one row with a half dot and "2 of 3 running", and its members below it. A member the group has
not created yet says **Not created**; starting the group creates it.

The group's menu has **Edit…**, **Start**, **Stop**, **Restart**, **Save to File…**, and two ways to
delete: **Delete Group…** forgets the group and leaves its containers, and **Delete Group and
Containers…** removes both. Groups run on This Mac.

A group is a sequence, not an orchestrator: nothing watches its members afterwards or restarts
them. See [Groups and suggestions](Groups-and-Suggestions) for how start order, readiness ports and
passwords work.
