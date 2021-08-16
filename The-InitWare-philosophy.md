Most forks spring from philosophical differences between the origin project and
the fork instigators. InitWare's philosophy differs from that of systemd by the
Three Shoulds:

1. **InitWare should be  highly portable**. It runs on all major BSDs (except
   macOS) as well as GNU/Linux. Ports to other Unix platforms (e.g. Illumos) are
   a future goal.
2. **InitWare should be modular** to a significantly greater degree than systemd.
   This is in terms both of software architecture and functionality; note for
   example that InitWare doesn't have to be run as the init system.
3. **InitWare should have a clearly-defined scope**, concerning itself only with
   system, service, and session management, and matters ancillary to these, such
   as event log management.