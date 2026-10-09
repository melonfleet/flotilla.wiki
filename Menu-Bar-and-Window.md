# The menu bar and window chrome

## The menu-bar item

flotilla lives in the menu bar as well as in a window, and the popover is a glance plus the
handful of actions you would otherwise open the window for:

- **Open flotilla** — bring the main window forward.
- **Run Container…**, **New Machine…** — straight into the create forms.
- **Settings…**, **Refresh**, **Quit flotilla**.
- Your containers and machines listed by name, each with **Start**, **Stop** or **Restart** on it,
  and clicking a name opens it in the window.
- **Needs attention** — anything in a state worth looking at, so the popover is useful without
  reading every row.

Names are clickable rather than having a pop-out button next to them. The buttons were removed in
favour of that: an affordance next to a name that does what clicking the name should do is one
control too many.

**Show Dock icon** in Settings ▸ General decides whether flotilla also appears in the Dock, or
lives in the menu bar alone.

### One known limitation

With the Dock icon off, the icon correctly disappears but **a window still opens at login**.
Three approaches were tried and none held. It is recorded rather than quietly left, and it is not
expected to be fixed before the app moves to a real Xcode project.

## Window chrome

- **Collapse sidebar to icons** / **Expand sidebar** — the sidebar has an icon-only rail, for when
  you want the width back.
- **Appearance** — cycles Auto, Light and Dark from the title bar, so you can check both without
  opening Settings. Auto follows the system, and both appearances are equally supported.
- A links button with **flotilla on GitHub** and **melonfleet.dev**.
- **Settings**.

The traffic lights, the wordmark and this cluster are aligned deliberately; if something here looks
a pixel out, it is a bug worth reporting rather than a rounding decision.
