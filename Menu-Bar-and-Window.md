# The menu bar and window chrome

Flotilla lives in the menu bar as well as in a window. **Closing the window does not stop
anything**, and neither does quitting: containers belong to `container`, not to Flotilla, and keep
running either way.

## The menu-bar item

The icon is Flotilla's three sails, with a status badge in the corner:

| Badge | Means |
|---|---|
| none | Flotilla is still finding out — a badge that guesses is worse than no badge |
| green | `container` is running on This Mac and nothing needs attention |
| red | something on This Mac or a host needs attention — the same list Overview shows |
| no-entry | `container` is stopped, or not installed, on This Mac |

A dismissed notice no longer turns the badge red. The icon is drawn rather than loaded, because the
badge is colour and a template image is one colour by definition; the sails come from the same
geometry as the app icon, so the two cannot drift.

### A status line and a way in, not a second app

Clicking the icon opens a **native menu**. It used to be a 380-point popover with per-container rows,
inline start and stop, hover boxes and meters, and it grew with every container and every host until
it no longer fitted the job. Docker Desktop's menu was the model instead: one status line, a way into
the window, a few submenus. Every item is a door into the window rather than a copy of part of it,
and nothing in the menu exists only there.

From the top:

- **The status line** — what the badge says, in words, and the fleet in one clause: "3 of 4 hosts
  connected". Whenever Flotilla is keeping this Mac awake it says so instead, and why.
- **Open Flotilla** (⌘O) — the window, on Overview.
- **Needs Attention (12)**, only when something does. Up to ten notices as short headings; each opens
  a submenu with the full message, its fix (**Start**, **Retry**…), **Dismiss** where allowed, and
  **Show in Flotilla**. **All Notifications…** opens the rest. A menu cannot wrap, so a long message
  is broken into lines there; the whole of it is in Flotilla.
- **Hosts** — This Mac and every paired host, each opening its page. A host that is not answering,
  or whose `container` is stopped, says so in its row, so the submenu is a roll-call as well as a
  list. Thirty Macs are thirty short rows one level down rather than thirty tall rows in the menu.
- **Run Container…** and **Pull Image…**, greyed out while `container` is not usable.
- **Settings…** (⌘,).
- **Troubleshoot** — **Start**, **Restart** and **Stop Container System**, the last two asking
  first in the same words as everywhere else; **Show Logs**, **Show Activity** and **Create Support
  Bundle…**.
- **About Flotilla**.
- **Check for Updates…** on an admin, or **Updated by Your Admin Mac** on a host.
- **Quit Flotilla**, whose second line says **Containers keep running** — Docker Desktop's most-cited
  gap is not saying what quitting does to your containers.

**Show Dock icon** in Settings ▸ General decides whether Flotilla also appears in the Dock, or
lives in the menu bar alone. The menu-bar item is always there, which is what makes hiding the Dock
icon safe: there is always a way back to the window. The setting has two states, not three, because
macOS has only two activation policies that differ.

### One known limitation

With the Dock icon off, the icon correctly disappears but **a window still opens at login**.
Three approaches were tried and none held. It is recorded rather than quietly left, and it is not
expected to be fixed before the app moves to a real Xcode project.

## The window bar

Across the top of the window, the full width, sidebar included: the traffic lights, the wordmark,
and at the right edge four app-level controls in one capsule:

- **The bell** — [Notifications](Notifications), with a red count of what needs attention, gone at
  zero.
- **Links** — **Flotilla on GitHub** and **melonfleet.dev**.
- **Appearance** — cycles **Auto → Light → Dark** from the bar, so you can check both without
  opening Settings. It writes the same stored setting Settings does, so the two can never disagree.
  Auto is first in the cycle because it is where most people should end up. Both appearances are
  equally supported.
- **Settings** — the gear. Settings is not in the sidebar: the sidebar lists the things you manage,
  not the application's own preferences.

The whole bar drags the window. It is the window's first row rather than a title-bar accessory
because a sidebar runs up under the title bar, and nothing in the title-bar region can span across
it — that was measured, not assumed.

The traffic lights, the wordmark and this cluster are aligned deliberately; if something here looks
a pixel out, it is a bug worth reporting rather than a rounding decision.

**Go To** (⌘K) is in the **View** menu rather than on the bar: one field to reach any section, any
item by name, or any command. See [Views and filtering](Views-and-Filtering#go-to).

## The sidebar

- **Collapse sidebar to icons** / **Expand sidebar** — the toggle in the middle of the sidebar's
  edge. The icon-only rail gives you the width back; each row's name moves to its tooltip.
- **Counts** beside each section, right-aligned, so "how much is there" is answered without visiting
  every one.
- **The runtime band** at the foot: a dot and two short lines saying whether `container` is running —
  *Container system running* over *container 1.5.0* — with a spinner while it starts or installs,
  rather than a dot that stays amber and says neither. Its **⋮** menu has **Start**, **Stop** and **Restart Container
  System**, **Download and Install `container` 1.5.0…** and **Install Recommended Kernel**, always
  listed and greyed out unless they apply, because a menu whose items come and go teaches nothing.
  Then **Settings…**, and links to Apple's `container` releases and to Flotilla on GitHub.

A runtime the whole app depends on should say whether it is up without being asked, and the corner
furthest from the toolbar is where Docker Desktop puts the same thing.

## The app menus

The menu bar at the top of the screen, while Flotilla is in front:

- **Flotilla** — **Check for Updates…** (or **Updated by Your Admin Mac**) and **Settings…** (⌘,).
- **File** — **Run Container…**, **New Group…**, **New Machine…**, **New Cluster…**, **Pull
  Image…**, **Build Image from Dockerfile…**, **Add Registry…**, **New Volume…**, **New Network…**
  and **New DNS Domain…**, each with a ⌃⌘ shortcut except the last; **Suggestions** for stacks,
  volumes, networks, machines, clusters and DNS domains; and **Import Configuration…** (⇧⌘I) and
  **Export Configuration…** (⇧⌘E).
- **View** — **Go To…** (⌘K).
- **Help** — **Create Support Bundle…**.

Every one goes through the same request path as the button in the window, so a form opened from the
menu is the same form, and it still works with the window closed: the window opens to show it.
