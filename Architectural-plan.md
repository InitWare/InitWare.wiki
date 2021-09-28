One of the main goals of InitWare is to refactor systemd-the-service-manager (i.e. the PID 1 or per-user service manager; hereinafter called just "systemd" for brevity) into a properly modular system; to refactor the one monolithic, generalist daemon into a number of specialised helper binaries, libraries, and daemons, communicating over clearly-defined interfaces and with as much fault-tolerance as possible.

It's first important to understand what some of the current responsibilities of systemd-the-service-manager are:

- For `init` processes, early system setup (mounting 'API' filesystems etc.)
- Parsing of unit configuration files, which may be spread across "drop-ins" disparate over the filesystem.
- Storing unit configuration data in memory (sourced both from files and from transient, programmatic configuration)
- Service unit management:
  - Startup of processes with a variety of pre-execution hooks to be ran
  - Supervision of those processes
  - Maintaining the state machine for each `.service` unit
- Socket unit management:
  - Preopening sockets (and other resources representable as file descriptors) based on the contents of `.socket` unit configurations
  - Awaiting activity on those sockets and triggering appropriate units to start in response thereto, passing the FDs into the newly launched process.
  - Holding of sockets sent via the `FDSTORE` API of `sd_notify()`
- Timer unit management:
  - Starting timers as defined by the `.timer` unit configurations
  - Triggering actions in response to timer elapses, e.g. starting other units
- Automount unit management: starting and stopping `.mount` units based on requests from the kernel's AutoFS subsystem.
- Mount unit management:
  - Running `/sbin/mount` and `/sbin/umount` in response to start/stop requests
  - Supervision of those processes
  - Maintaining a state machine for these processes to handle e.g. requests to end those processes.
  - Monitoring `/proc/self/mountinfo` for updates to mount table
- Device unit management:
  - Enumerating the device tree to add units for each device
  - Listening to the udev daemon's NetLink connector for plug/unplug events to accordingly mark up or down these units
