# Files

Every container detail has a **Files** tab: browse the container's filesystem, copy a file out of
it, and copy a file into it.

## Browsing

The tab lists a directory and lets you walk down into subdirectories. The path is a row of
**clickable breadcrumbs**, so you can jump back several levels at once rather than stepping up one
at a time, and **Copy path** copies the current location. Paths are as the container sees them, not
as the host does.

A **stopped container has no filesystem to browse** — the tab says *"Container is not running"*
rather than showing an empty directory. A directory it cannot read says *"Cannot list this
directory"* and offers **Try again**.

## Copying out

**Download…** on an entry copies it out of the container to a location you choose. Its tooltip
says what that means in full — *"Copy «name» out of the container"* — because nothing is being
fetched from a network and the button label alone invites the wrong mental model.

If the destination already exists you are offered **Replace**.

## Copying in

**Upload** copies a file from your Mac into the current directory, described as *"Copy a file from
this Mac into «path»"*.

## Controls that are refused rather than stuck

Up-one-directory at the filesystem root, and upload where it is not possible, are **disabled** —
not spinning.

This is the same bug the built-in network's delete button had: "you cannot do this" was passed as
the *busy* flag, so the control span forever and claimed the app was working when it was refusing.
`busy` now means *in flight*; `disabled` means *not offered*. If a control here is greyed out, it
is because the action is genuinely unavailable, and it is not going to complete if you wait.

## Scope

This is file *transfer*, not editing. There is no in-place editor, and there is no bulk or
recursive directory copy — one entry at a time, in either direction. For anything more involved,
open a [terminal](Terminal) in the container.
