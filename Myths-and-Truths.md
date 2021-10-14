#### Myth: *InitWare was conceived to subvert OpenBSD*

One critic sent me an email asserting that:

>[...] you conceived this project as a plot to undermine OpenBSD, the last
 place of refuge from Poetteringware. This is a project inspired by the biblical
 Jezebel who sought to destroy Israel in a day with false Gods.

*Truth*: InitWare was conceived to satisfy personal interest, and after early
successes in the porting process, to prove that advanced service management is
viable on BSD platforms and to show how much of systemd's featureset could be
provided by a project of a differing philosophy.

#### Myth: *BSD is irrelevant and should be treated like a "dead dog"*

*Truth*: BSD platforms are prolific. BSD systems (both genetically by descent from
4.3 BSD via Mach 2.5 and practically by provision of a standard BSD environment)
called macOS and iOS have the 2nd greatest market share of desktop and mobile
operating systems respectively. Free-software BSD variants are also very popular,
appearing often in derivative form in embedded and specialised system, or serving
content over the web, as well as advancing the state of operating systems research.
They are of a distinguished lineage and have contributed to free software great
contributions dating back to the early 1980s.

#### Myth: *Systemd cannot be ported to other systems*

*Truth*: All things are possible in software, and as systemd ultimately did not
depend on many completely Linux-specific interfaces, the process of porting it
to the BSD systems was not terribly difficult. Most Linux interfaces on which
systemd really did depend had comparable alternatives available on BSD systems.
See the [Porting notes](https://github.com/InitWare/InitWare/wiki/Porting-Notes).

#### Myth: *InitWare's portability makes it less featureful than systemd*

*Truth*: The InitWare daemons, commands, and libraries, when built for GNU/Linux,
have the exact same functionality as their systemd counterparts. InitWare's portability
was achieved not by deleting features, but by abstracting them.

#### Myth: *InitWare has no `.device` units as it doesn't include udev*

*Truth*: InitWare can cooperate with udev, eudev, or even with other device
event systems to provide `.device` units which behave just like those of systemd.
Note also the next myth.

#### Myth: *As InitWare has less code than systemd, it's less powerful*

*Truth*: The opposite is true. InitWare adopts the principle of modularity,
which requires that functionality be analysed and split across multiple modules,
each to provide one functionality. Interfaces are defined between modules to
allow their interchange and enhance fault-tolerance. The modularity principle is
considered an essential feature of good software engineering. 

Modularity makes InitWare more powerful. For example, one ongoing project
(Delegated Restarters) will ultimately allow InitWare to connect to other
daemons that provide new classes of unit (e.g. network interfaces) so that they
may be depended on and managed the same way as the built-in classes of unit.
This kind of power is currently absent from systemd.
