Before you can apply [updates](Updates) to a `Resource` or read data from it, you first have to `clone` it. 
This is simply aproached by the `GetResourceCommand` wich is part of the `globalCommands`. It validates [access] to the resource (requires read) and returns a serialized representation of the `Resource`.  

```mermaid
graph LR;
USER-- clone<x> -->managingServer
managingServer-- return<x> -->USER

```
Keep in mind that it is also possible to [`subscribe`](subscribing) to also get updates.