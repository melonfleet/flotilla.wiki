# Machines and containers

If one thing on this page is worth reading, it is this. Everything else in Flotilla sits on top
of it, and the app's sidebar makes more sense once it lands.

## The short version

**A container runs inside a Linux virtual machine. That VM is the "machine".**

Your Mac cannot run a Linux container directly — Linux containers need a Linux kernel, and macOS
does not have one. So Apple's `container` boots a small Linux VM and runs your container inside
it. That VM is what Flotilla calls a **machine**.

```
your Mac (macOS)
└── machine — a small Linux VM
    ├── container   nginx
    ├── container   redis
    └── container   your app
```

That is why **Machines** sits under a **Virtualisation** heading in the sidebar, away from
Containers, Volumes and Networks. It is not a peer of a container. It is the thing a container
lives in.

## Do I have to care?

Mostly no. You can run containers all day without opening the Machines section — Apple's
`container` starts a machine for you when it needs one.

You care when:

- **A container will not start and the error is nothing to do with your image.** Look at the
  machine. Its boot log is on the machine's Logs tab and is usually where the real answer is.
- **You want to control the resources.** A machine has CPUs and memory; the containers inside it
  share those. Giving a container 4 CPUs means nothing if its machine only has 2.
- **You want a persistent machine** for a long-running set of containers, rather than whatever
  the runtime creates on demand.

## Set as Default

**Set as Default** on a machine makes it the machine new containers run in.

Without it, `container` picks — normally the machine named `default`. Set your own default when
you have built a machine with the CPU and memory you want and you would like new containers to
land there rather than somewhere with less.

It changes nothing about containers that already exist. They stay in the machine they were
created in.

## Which images boot as a machine

**Use `alpine`.**

This is the one place the answer is narrower than you would expect. A machine image is not the
same as a container image: it has to boot as a VM. `ubuntu`, `debian` and `fedora` are perfectly
good *container* images and **do not boot as machines** — each pulls around 100 MB, creates a
machine record, and dies.

Flotilla's create form only offers images that have actually been booted successfully, which is
why the list is short. See [Machines](Machines).

## A container's own resources versus its machine's

Both exist and they are different limits:

| | Set on | Means |
|---|---|---|
| **Machine** CPUs / memory | the VM | the total available to everything inside it |
| **Container** CPUs / memory | one container | that container's share of its machine's total |

A container cannot exceed its machine. If you set a container to 8 GB inside a 4 GB machine, the
machine is the limit that applies.

## Where the other things fit

- **Images** are what containers are made from. They live on your Mac, not inside a machine.
- **Volumes** are storage that outlives a container — see
  [Volumes and networks](Volumes-and-Networks).
- **Networks** give containers their own addressing so they can reach each other by name.
- The **Terminal** tab opens a shell inside a *container*. A machine's Terminal tab opens a shell
  inside the *VM* — one level further out. Both are real shells; they are just in different
  places. See [Terminal](Terminal).
