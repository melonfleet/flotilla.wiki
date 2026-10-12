# First run

The first time Flotilla opens it asks **two questions and no more**, then runs a **preflight**
before it shows you anything. Onboarding that marches through every preference gets dismissed
blind; these two have no defensible default, so they are asked rather than assumed.

## 1. How should Flotilla look?

**Auto**, **Light** or **Dark**. **Auto** is pre-selected, so pressing Continue without thinking
gives the system-following behaviour most people want — including the automatic switch at sunset —
and the first paint does not change under you when you do. "Follow the system" is a choice rather
than an absence of one, which is why it is asked at all.

The colour themes come later, in **Settings ▸ General**. See [Settings](Settings).

## 2. How will you use this Mac?

**Admin** or **Host**:

- **Admin** — the Mac you sit at. It manages its own containers and, once you pair them, other
  Macs'. It listens on nothing.
- **Host** — a Mac that runs containers for an admin, such as a Mac mini in a cupboard. It listens
  on the local network for its paired admins.

Whether a Mac listens on the network at all is not something anybody should find out about later,
so it is asked here. **Admin is pre-selected** because it listens on nothing. You can change it in
**Settings ▸ Host Mode**. If your organisation's profile sets the role, the sheet says so instead of
asking. See [Hosts](Hosts).

## 3. Only if `container` is missing

On a Mac without Apple's `container`, a third section appears.

On an **admin**, a checkbox — ticked — offers to **download and install `container` 1.5.0** when you
continue: Apple's installer, about 118 MB from Apple's GitHub releases. Flotilla checks the package
is Apple's, then **Apple's Installer** asks for your password — Flotilla never performs a privileged
install silently. After that it offers the kernel containers run on.

On a **host**, nobody may be at the keyboard, so Flotilla installs `container` and its kernel itself
once its [Flotilla Helper](Flotilla-Helper) is switched on — in **Settings ▸ Advanced**, or by your
organisation's profile.

## The preflight

Before it trusts any number, Flotilla checks `container`. It distinguishes the cases carefully,
because "not installed" and "installed but not running" want completely different responses from
you. Each gets a banner at the top of Overview and This Mac's page saying what is wrong, with the one
button that fixes it, and the sidebar's bottom band says the same in a line.

| What it finds | The banner | The fix |
|---|---|---|
| No binary | `container` isn't installed | **Download and Install `container` 1.5.0** |
| Older than 1.0.0 | `container` isn't installed, saying which version is too old | the same download |
| Service stopped | The container runtime isn't running | **Start** |
| Upgraded, but the service is still the old build | The container runtime is not available, naming both builds | **Restart Container System** in the sidebar's bottom band |
| No kernel | No kernel is installed | **Download Kernel** |
| Anything else | The container runtime is not available, with the reason | **Retry** |

A stopped service, a missing kernel and a missing `container` are not faults, and are not dressed
as them: amber, plain wording and a button, with the red triangle kept for states where something
really is wrong. In those states every number below the banner is stale, which is why it sits above
everything.

The oldest `container` Flotilla accepts is 1.0.0. Beta 4 is built and tested against **1.5.0**, and
a host older than that gets an **Upgrade** offer — see [Updates](Updates).

### Is the `container` CLI there?

Flotilla resolves the binary by looking along `PATH` and then in `/usr/local/bin`.

That second step is not redundant. **A GUI-launched app does not inherit your shell's `PATH`.** The
environment LaunchServices hands a bundled app is exactly `/usr/bin:/bin:/usr/sbin:/sbin` — and
`container` installs to `/usr/local/bin`, which is not in it. Early builds reported "the CLI isn't
installed" on a machine where it was installed *and running*, and the bug was invisible during
development because an app launched from a terminal inherits the terminal's rich `PATH`.

If the binary genuinely cannot be found, Flotilla says so and does not pretend to have an empty
container list. The message names **every directory it looked in**:

> Apple's container CLI wasn't found in: /usr/bin, /bin, /usr/sbin, /sbin, /usr/local/bin

A diagnosis you can check is worth more than a shorter one. Apple's releases are at
[apple/container](https://github.com/apple/container) if you would rather install by hand, and you
can point Flotilla at the binary yourself — see **Binary path** in [Settings](Settings).

### Is the runtime service running?

`container system status` reports a stopped service by **exiting non-zero while printing valid
status JSON**. Flotilla reads what the command printed rather than discarding it because the exit
code was not zero, so it can tell "the service is stopped" apart from "something is actually
wrong".

Starting the service is a normal, unprivileged operation. The service is always stopped after a
Mac restarts, so by default Flotilla starts it **once after this Mac starts up** — and never again
that boot, so a stop you made stays a stop. **Settings ▸ Advanced ▸ Start `container` by itself**
also offers **Ask** and **Never**. Otherwise the banner's **Start** does it, with a spinner, because
`container system start` takes several seconds.

### Is it the build that is running?

Upgrading `container` without restarting its service leaves a skew that looks healthy:
`system status` says running, and every `container run` fails with *no available interface strategy
for network default*. Flotilla compares the CLI's build with the service's and names both — "upgraded
to 1.5.0 but the running service is still 1.4.1" — because without them the symptom is
inexplicable. One restart fixes it, and **Restart Container System** runs it without asking first:
nothing useful is running in that state anyway.

### Is there a kernel?

A fresh install looks running and cannot start anything until a kernel is downloaded. Flotilla
checks for the file and offers **Download Kernel** — the one Apple's `container` recommends. The
download reports in the banner, and a failure stays there beside **Try Again**, in the CLI's own
words, because a failed download is most often the network.

## What you see first

Flotilla opens on **Overview**, on an admin and on a host alike. The sidebar is one list in four
blocks, and the blocks are the mental model:

```
  Overview           the fleet at a glance

  Containers         what containers are made of and run on
  Images
  Registries
  Volumes
  Networks
  DNS
  Machines
  Kubernetes

  Hosts              This Mac and every paired Mac

  Activity           what happened
  Logs
```

Settings is not in the sidebar: it is the gear at the right of the window bar, because the sidebar
lists the things you manage, not the application's own preferences.

**Machines are listed with containers but are not containers**, and they are not where containers
run either — each container gets its own VM. A machine is a persistent Linux VM you create and shell
into, and you can ignore the section entirely. See [Machines and containers](Machines-and-Containers)
for the measurement behind that.

Overview's **Get started** card offers the first things to do — run a container, pull an image, add
a host, try a suggested stack. Close it with its **X** when you no longer need it. See
[Overview](Dashboard).

## If the container list is empty

An empty list means empty, and Flotilla says which kind of empty it is: no containers exist, or
none match your current filter and search. Those are different, and an app that draws the same
blank pane for both makes you doubt the filter you just set.
