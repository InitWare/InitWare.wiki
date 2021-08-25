InitWare has dropped from its source tree a number of components found in
systemd, the project from which it was originally forked, and components added
to systemd post-forking will not necessarily be imported to the InitWare
project. This page will serve to summarise why these components are not present
in InitWare, with advice on alternatives.

**Do not think that dropping a component necessarily means less functionality.**
InitWare has a modular focus and the omission of e.g. udev is accompanied by the
addition of *greater* flexibility - you can use InitWare with various other device
managers. Ultimately, InitWare used with udev from elsewhere (e.g. the official
systemd udev) provides the exact same featureset as does systemd with its own
udev. *See the [Truths & Myths](Truths-and-Myths) article.*

Each entry begins (in bold) with a short description of the principal reason(s)
why the component was dropped, followed by a brief explanation of the function
of the component, and closing with a list of possible alternatives, if relevant.

udev
----

**Outwith scope.** This is a device node manager. It is not portable to non-Linux
systems. We do continue to use `libudev` (or a compatible implementation on BSD
platforms) for `.device` units if available.

Alternatives:
- eudev, mdev on GNU/Linux.
- libdevattr on DragonFly BSD.
- libudev-devd on FreeBSD.

resolved
--------

**Outwith scope.** A caching DNS resolver. I have no experience in programming
anything like this, and thus do not feel it right to risk users' safety by
trying to maintain it.

Alternatives:
- Unbound

networkd
--------

**Outwith scope.** A network configuration manager. Likely to be quite
unportable to other platforms.

Alternatives:
- NetworkManager on GNU/Linux.
- Network AutoMagic (NWAM) on Illumos, Solaris.
- NetworkMgr on FreeBSD.

sd-bus and busctl
-----------------

**Provided elsewhere.** A libdbus alternative slightly less programmer-hostile
than libdbus itself, and a D-Bus introspection tool. Another project already
maintains it as an independent form - we recommend using that.

Alternatives:
- [Basu](https://github.com/emersion/basu), an independent version of sd-bus
  and busctl, already portable to FreeBSD.