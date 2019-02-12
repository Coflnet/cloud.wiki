How a user would update its self. There are two options.
a) User instructs the server with a command to the server to update the resource
b) The user instructs the server with a command to its own id

It is kind of weired that a user updates itself but that is the method we went with. The user instructs the server with a command like 
```
{
  "sId":"FFFF",
  "rId":"FFFF",
  "type":"setName",
  "m":"Ben123",
  "sig":"signature"
}
```
Which results in the username being updated, this command can also be distributed to other subscribed resources with only the rId changing.

In the following image you can get an idea how the update is distributed
![update_distribution](uploads/0879240a50557d04b1207e753afbce90/update_distribution.png)