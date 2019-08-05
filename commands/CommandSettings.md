The `CommandSettings` are part of every [command](commands).
They define how `Commands` are executed and distributed.

Folowing options are available:
* ThreadSave
* Changing
* encrypted
* localPropagation

Which are doing the following:
## ThreadSave
Definses if the command may have raceconditions in it.  If set to `ture` the command and all others for the same resource will always be executed on the same thread.

## Changing
Wherether or not the `Command` changes/writes something on the resource and has to be distributed to all other servers holding a copy.

## Encrypted
If the command should be sent through an end to end encrypted signal protocoll channel.

## localPropagation
If the command should be executed also if the direction is to the managing node.