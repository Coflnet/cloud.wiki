The system is composed of modules. Mostly represented by Manager or Controllers which each have an `Instance` Property that can be replaced by other implementations.

Key modules are:
* Resource and reference storage and persistencd, represented by the `ReferenceManager`
* Networking of commands to correct servers or clients, represented by `CoflnetSocket` 
* Paralel execution of commands, `ThreadController`
* Execution of commands (Permission checking, finding correct command) `CommandController`
* Analysis,statistincs and rate limiting `TrackingController`
