InitWare is designed to be reasonably portable. The bounds of reason for
InitWare are the Unix-like systems, however. InitWare is so dependent on their
semantics as to make e.g. a Windows port unlikely. A number of features are
further expected, beyond those provided for by the X/Open or POSIX standards,
but these may be perfectly well provided by facilities on any number of systems.

The codebase from which the InitWare Suite was forked, the X Desktop Group's
`systemd`, is notorious for its unportability. In fact, per its author:

>Porting systemd to other kernel is not feasible. We just use too many
>Linux-specific interfaces. For a few one might find replacements on other
>kernels, some features one might want to turn off, but for most this is nor
?really possible. Here's a small, very incomprehensive list: cgroups, fanotify,
>umount2(), /proc/self/mountinfo (including notification), /dev/swaps (same),
>udev, netlink, the structure of /sys, /proc/$PID/comm, /proc/$PID/cmdline,
>/proc/$PID/loginuid, /proc/$PID/stat, /proc/$PID/session, /proc/$PID/exe, 
>/proc/$PID/fd, tmpfs, devtmpfs, capabilities, namespaces of all kinds,
>various prctl()s, numerous ioctls, the mount() system call and its semantics,
>selinux, audit, inotify, statfs, O_DIRECTORY, O_NOATIME, /proc/$PID/root,
>waitid(), SCM_CREDENTIALS, SCM_RIGHTS, mkostemp(), /dev/input, ...

An intimidatingly huge list!

Let's put aside that several of these are, in fact, POSIX standard facilities
(namely SCM_RIGHTS, mkostemp(), waitid(), O_DIRECTORY, and POSIX capabilities.)
Poettering once said:

> I think you might be able to find a job opening as sheep herder in Scotland or
> so, which still works basically the same as 200 years ago. There, things won't
> be so damn fast as in the computer industry. And if you are lucky then cell phone
> reception won't be available in the Scottish highlands

I can tell Poettering as a Highlander (by grace of God) that we have mobile
phone reception in the Highlands and have had for some time. To label
a whole suite of functionality as Linux-only when in fact it has been in the
POSIX standard for years makes one wonder whether it's his place that "works
the same as 200 years ago." No signal to look it up with?

Portability appears ill-defined here.
We must make a clearer definition of what portability means, lest we should 
hold ourselves to an impossible standard. Portability in the sense of
maintaining an identical feature-set on every platform is indeed outwith the
scope of InitWare, as it is for most highly-featured packages. Instead we define
portability thus:

> Designing and implementing a software package such that it should be able to
> run on multiple platforms, with at least a core set of functionality available
> on all supported platforms, but with provisions for optional functionality to
> vary between platforms according to the primitives they provide.

That core set of functionality, for InitWare, is the management of `.service`,
`.target`, `.socket`, and `.timer` units, with readiness notification and all
the other features which are found in a modern service management system. For
all our currently-available ports, we add to that advanced (undefeated by
daemonisation) tracking of processes and login/session management.

With that in mind, let's review the list of GNU/Linux-specific functionality,
minus that functionality which is in fact POSIX-standard. This list will further
serve as a resource for anyone who'd like to port InitWare to their system, that
they might know what they must do.

## CGroups

InitWare's GNU/Linux port uses Control Groups to two ends:

- resource management
- unescapable process tracking

Resource management is entirely optional (a limited form of it is provided by
POSIX-standard rlimits,) although we hope to (optionally) adopt mechanisms
provided by our target platforms, e.g. FreeBSD Jails.

Unescapable process tracking is useful - it appears that CGroups are in fact
inspired by Illumos' Process Contracts, which SMF used as the first service
manager (to my knowledge) to provide unescapable service tracking. 

InitWare uses the PROC event filter for Kernel Queues to provide this on BSD
platforms, using a very light abstraction over this called PTGroups, which ought
to work with any other platform which can provide notification of the forks and
exits of a process (and all its children, and which does not require explicitly
watching the children, lest a race condition appear.)

## FANotify

We did not observe any use of FANotify in the systemd source tree.

## `umount2()`, `/proc/self/mountinfo`, `mount()`

Mount units are optional in InitWare. We intend to carry out a brief study on
whether they provide any benefits over running `/sbin/mount` in a `.service`
unit, and if so we may think to implement these for the BSD ports in terms of
their native functionality, which is just as flexible.

## `/proc/$PID/*`

These interfaces are provided by KVM on BSD platforms, and indeed the KVM
interface is far simpler than the hassle of parsing those ProcFS files.

## TmpFS, DevTmpFS

It is unclear how these are **required**. Most platforms provide some kind of
memory-backed filesystem anyway. The necessity of DevTmpFS is entirely unclear
to us: if it is something to do with Udev, then it's important to note that
InitWare deleted Udev from its source tree as a subsystem best provided
elsewhere.

On that note: we use DragonFly BSD's Udev-compatibility DevAttr and FreeBSD's
libudev-devd to provide `.device` units on those platforms. For NetBSD, the
`drvctl(4)` subsystem might be used to that end in the future. `.device` units
nonetheless remain optional.

## Capabilities

Although POSIX capabilities are available on a lot of platforms, we have simply
made the capabilities-related options an optional feature for now. In the future
we should like to make use of platform-specific features.

## Namespaces of all kinds

These have also been made optional for now. Different platforms have different
ways of providing namespacing - on FreeBSD, Jails might be the appropriate
mechanism.

## Various `prctl()` calls

The subreaper functionality is found on FreeBSD and DragonFly BSD and used via
their `procctl` mechanisms, while on other platforms it is optional. Kernel
Queue-based process tracking provides notifications not offered by CGroups, so
the need for subreaping is somewhat reduced by that.

The other `prctl` calls did not appear to be essential, but did such things
as giving a process a false name.

## Numerous `ioctl` flags

We did not observe any `ioctl` flags which were both not present on the BSDs but
were used to essential ends.

## SELinux

This was already optional in systemd.

## Audit

This was also already optional in systemd.

## iNotify

iNotify (and E-Poll) are provided by libinotify-kqueue and libepoll-shim on BSD,
and are natively available on Illumos. At some point, we may implement the
`sd-event` library with KQueue and E-Poll/iNotify/TimerFD/SignalFD/etc backends,
and move to use that rather than the shim libraries.

## `statfs`

This was a BSD thing already present there since 4.4BSD and available on some
other systems too. `statvfs` is the POSIX standard and provides similar
information.

## `SCM_CREDENTIALS`

Other platforms already provided a mechanism to receive the sender's credentials
alongside a datagram in the Unix domain, e.g. FreeBSD's `SCM_CREDS`, NetBSD's
`LOCAL_CREDS`, or Illumos' `SCM_UCRED`. 

## `/dev/input`

This is provided on FreeBSD via its EVDev subsystem, and it's unclear that the
logind functionality depending on it is in any way essential.
