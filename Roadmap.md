For the BSD ports:
* Support advanced process tracking by using the Proc filter for Kernel Queues.
* Make slices and scopes use the Proc filter, too. This adds one half of the CGroups functionality - the tracking of processes.
* On FreeBSD: let slices jail their member processes. 
* Possibly: a tool to convert Mewburn RC scripts to unitfiles?

In general:
* Decouple system manager mode from its intricate dependencies on Linux; make it possible to run some other program to do stage-1 initialisation of the lowest level before `exec()`'ing InitWare.
* Split out System V compatibility into a generator.
* Generally slim down the manager binary, e.g. by exporting parsing functionality elsewhere.
* Allow unit types to be implemented by external processes, e.g. by exporting the unit v-table (or something like it) over the D-Bus.