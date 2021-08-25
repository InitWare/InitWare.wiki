InitWare has dropped from its source tree a number of components found in
systemd, the project from which it was originally forked, and components added
to systemd post-forking will not necessarily be imported to the InitWare
project. This page will serve to summarise why these components are not present
in InitWare, with advice on alternatives.

**Do not think that dropping a component necessarily means less functionality!**
InitWare has a modular focus. Consider the example of udev: its omission is accompanied by the
addition of *greater* flexibility - you can use InitWare with various other device
managers and get similar features. And ultimately, InitWare used with udev from elsewhere (i.e. the official
systemd udev) provides the exact same featureset as does systemd with its own
udev. *See the [Myths & Truths](myths-and-truths) article.*

Each entry begins (in bold) with a short description of the principal reason(s)
why the component was dropped, followed by a brief explanation of the function
of the component, and closing with a list of possible alternatives, if relevant.

udev
----

**Outwith scope.** This is a device node manager. The reasoning for its integration
into the systemd source tree is that both it and systemd have to implement high-level
functionality in C, so Kay and Lennart prefered to have just one set of that functionality.

There is no need to maintain another udev in InitWare - use another implementation.
Since InitWare continue to use `libudev` (or a compatible implementation on other
platforms) for `.device` units if available, no functionality is thereby lost.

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
unportable to other platforms. It has very little integration of note with
the systemd service manager - `network-online.target` is basically no change
to the situation before systemd existed.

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