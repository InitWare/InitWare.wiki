The InitWare source tree is organised hierarchically:

* `cmd/`: Source code to executable programs.
  - `manager/`: Source code to the InitWare Manager Service, the centrepiece
    of the system
    - `linux/`: Linux-specific manager code.
    - `ptgroup/`: Process Tracking Groups and drivers therefor.
    - `rcng/`: Mewburn RC (or rcNG) compatibility.
* `common/`: Source files and headers used commonly by executables and libraries
  both.
* `doc/`: Documentation.
  - `archived/`: Archived documentation inherited from Systemd.
  - `manual/`: Manual pages.
* `head/`: Public headers.
  - `systemd/`: Headers for `libinitware`.
* `lib/`: Library sources.
  - `$libname/head/`:  Public headers of the library by that name. 
  - `compat/`: Compatibility implementations of functions missing on some
    platforms, and basic definitions.
  - `initware-rpc/`: A lightweight JSON-RPC implementation.
  - `libinitware-daemon/`: Functionality for InitWare-managed services to
    communicate with the Manager.
  - `libinitware-id128/`: UUID utilities library.
  - `shared/`: Shared functionality.
    - `kvm/`: Process state retrieval using the Kernel Virtual Memory interface
      on BSD systems.
    - `linprocfs/`: Process state retrieval using the GNU/Linux ProcFS interface.
* `share/`: Architecture-independent shared data.
  - `unitfiles/`: Unit description files.
* `src/`: Code inherited from systemd which has yet to be either integrated or
   disposed of.
* `test/`: Software tests.
* `vendor/`: External projects built as part of InitWare.