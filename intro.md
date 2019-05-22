## What is it was does it huh?
This is a framework to simplify cloud syncing and sending of data. E.g. sending encrypted messages from user a to user b. Or having offline changes to settings/content/game and syncing them to other devices and server storage.

## How is it done?
In general there are two types of things, `Referenceable`s and `Command`s.
* `Referenceable`s have an unique [ids](https://git.coflnet.com/ekwav/cloud/blob/master/Core/Scripts/Data/References.cs#L14) with which they can be found in the cloud
* `Command`s contain logic with which `Referenceable`s are manipulated. They are bound to a `Referenceable` like methods on a class.

Then there are instances of the cloud generally called `Core`. There is `ServerCore`, `ClientCore` and `DevCore` they all derive of `CoflnetCore` which in itself is a `Referenceable`.

All of the `Referenceable`s are in managed by the [`ReferenceManager`](https://git.coflnet.com/ekwav/cloud/blob/master/Core/Scripts/Data/ReferenceManager.cs).

## But how is it done?
After choosing a core with the `Init()` method e.g. `ClientCore.Init()` you send commands like this 
```
CoflnetCore.Instance.SendCommand<CommandClass,DataClass>(receiver,data);
```
this will first look at the `CommandClass` find out if it should instantly apply it to the local [`ReferenceManager`](https://git.coflnet.com/ekwav/cloud/blob/master/Core/Scripts/Data/ReferenceManager.cs), if so it does.
Then it serializes the `data` as `DataClass` and tries to send it to the managing server, if it fails the serialized command is stored and sending is retried periodically.

When the server receives the command in searches for the `Referenceable` validates the comand makes sure the sender is allowed to execute the command executes it and may distribute it to other `Referenceables` eg `Device` to sync it.

