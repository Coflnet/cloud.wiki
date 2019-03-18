The following image shows you how a message would be routed through the network if an user is offline
![routing_and_replication](uploads/64bfad512446103d6658d0eed99875f5/routing_and_replication.png)
* S is a Server
* U is an User


The three color coded stages are:
1.  * User A sends a message to User b, this might include another managing node. 
    * The managing node of User b receives the message and distributes it to all sibblings manager nodes, awaits receive and save convirmation of 51% of them and sends the confirmation back to the managing node of User a.
2. At some point User b connects and sends `getMessages` upon which the managing node will sent the MessageDatas.
3. The user confirms the receival of the messages and which is a `changing` command which internally is distributed to the cibblings managing nodes again that also delete the message.
