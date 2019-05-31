When offline/on the client we are unable to assign global unique ids to objects. 

Before register the client assigns an internal id to created users. These ids have the serverId 0 idicating it has not been set. When registering this id is passed along with the registerUserRequst and returned in the response. This allows for multiple users to be registered and for them to take basic actions before a network connection is established again.

```mermaid
graph LR;

Client-- createUser 0.1 --> Client
Client-- setUserName 0.1 --> Client
Client-- createUser 0.2 --> Client
Client-- addFriend 0.2 0.1 --> Client

```
Network established again
```mermaid
graph LR;

Client-- createUser 0.1 --> Server
Client-- setUserName 0.1 --> Server
Client-- createUser 0.2 --> Server
Client-- addFriend 0.2 0.1 --> Server

```

The addFriend would fail because the id is not known by the server anymore when the command comes in.