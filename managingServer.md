The `managingServer` of a `Resource` is the server the Resource was created on, by default. If that server goes down for some reason there is a list of failovers that will  take its place:
1. The server the resource was created on
2. A sibbling node
3. Node apointed by the Resource
4. The server thr resource was created on (waiting until it comes online again for max 30 days)

All [commands](commands) will be sent to the managing Node for a `Resource` first. It then distributes the `Command` to all Sibbling nodes and Nodes/Other Resources [Subscribed](subscribing) to it.
A `Command` may not be executed when it doesn't come from the `managingNode` or its sibbling.