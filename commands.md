## Guidelines
A normal command consists of three parts the logic, settings, and an unique slug.

## Transit
A command can be serialized. Usually this is done via MessagePack, but that is hard to read so here we use json.
A serialized Command looks like this:
```
{
    "senderId":[1,5],
    "receiverId":[2,7],
    "slug":"msg",
    "data":"[encrypted] hi",
    "i":29
}
``` 
* the senderId is the one sending the message, he has to be authorized.
* the receiverId (SourceReference) is the one to who the message should be delivered
* slug is the unique indentifier 
* data is some payload
* i is a counter (may include the time)