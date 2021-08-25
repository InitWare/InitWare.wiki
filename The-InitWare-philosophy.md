Most forks spring from philosophical differences between the origin project and
the fork instigators. InitWare's philosophy differs from that of systemd by the
Three Shoulds:

1. **InitWare should be  highly portable**. It runs on all major BSDs (including
   macOS) as well as GNU/Linux. Ports to other Unix platforms (e.g. Illumos) are
   a future goal.
2. **InitWare should be modular** to a significantly greater degree than systemd.
   This is in terms both of software architecture and functionality; note for
   example that InitWare doesn't have to be run as the init system.
3. **InitWare should have a clearly-defined scope**, concerning itself only with
   system, service, and session management, and matters ancillary to these, such
   as event log management.

## Portability

Portability is an absolute good: being able to run software on multiple
platforms is a clear advantage. It offers indirect benefits too: writing
portable software forces you to create good abstractions and to make the
software resilient to different environments and setups.

It is a myth that portability makes it impossible to take advantage of
platform-specific features. InitWare has not lost even a single one of systemd's
Linux-specific features; many of them are supported on other InitWare ports by
alternative mechanisms of the target OS, while others are simply only available
on the platform that offers it, if that feature has no analogue that could be
suitably adapted.

## Modularity

Modularity is a basic and indisputable principle of good software engineering.
It allows software to be extended in ways its creators may not have considered.
The division of a system into modules with clear interface boundaries also,
almost invariably, results in much more understandable and reliable systems.

InitWare aims at significantly greater modularity than does systemd; one
particular goal is that the job scheduler (in systemd, the `systemd` binary) be
able to intercommunicate with other daemons, each supervising particular classes
of unit, so that diverse new classes of unit might all be scheduled and managed
by a uniform interface. The `.device` units of systemd are a sign and exemplar
of what could be done. A good first demonstration would be the ability for user units to specify dependencies on system units 

## Clearly-defined scope

The GitHub page of `systemd` identifies itself as a "System and Service Manager"
while the [systemd.io homepage] calls it "a suite of basic building blocks for a
Linux system". The latter definition is unbounded; a 'basic building block' can
be virtually anything imaginable.

[systemd.io homepage]: https://systemd.io

What is most striking is that many of the components really are *not* integrated
that closely with the others. `systemd-networkd`, for example, is an entirely
separate daemon which has no special integration with the service manager, even
though it would be an obvious good if network entities were made available as
units, so that you might have a service that depends on a particular link being
up. systemd, on the other hand, offers only the likes of `network-online.target`
- this is little better than what was available with SysV RC.

It is difficult then to see what compelling reason there is to have such grand
scope, if component projects are ill-integrated. So InitWare chooses to focus on
being a "System and Service Manager" - but the adding of modularity to this
focus should allow InitWare to offer even more potential for integration than
systemd offers.