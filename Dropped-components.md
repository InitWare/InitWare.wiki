InitWare has dropped from its source tree a number of components found in
systemd, the project from which it was originally forked, and components added
to systemd post-forking will not necessarily be imported to the InitWare
project. This page will serve to summarise why these components are not present
in InitWare, with advice on alternatives.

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

journald
--------

**Insufficient benefit-to-flaws ratio.** This is a central events journal providing
structured logging, syslog(3) compatibility, and flexible querying of logs.
Unfortunately it commits the sin of handrolling its own binary format. It would
be much wiser to have instead used SQLite.

We hope to add an alternative events journal to InitWare in the future, which
will be compatible with journald's native socket as well as implementing at
least a significant subset of the sd-journal library and the journalctl tool.

In the meantime, the default log output for InitWare services will be
per-service text files, with dated lines delineating each attempt to start
a service.

Alternatives:
- rsyslog
- InitWare's default per-service text file logs.
- Future journald-compatible logging service for InitWare.

sd-bus and busctl
-----------------

**Provided elsewhere.** A libdbus alternative slightly less programmer-hostile
than libdbus itself, and a D-Bus introspection tool. Another project already
maintains it as an independent form - we recommend using that.

Alternatives:
- [Basu](https://github.com/emersion/basu), an independent version of sd-bus
  and busctl, already portable to FreeBSD.