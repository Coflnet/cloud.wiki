A sharded resource is a resource that isn't completely present on any server.
This might be useful for 
* Loadbalancing
* Storing larger objects than one server could
* Map reduce

You can think of it like a list
A sharded resource implements the following Methods:

// executes a command for all elements in the list
Foreach(MessageData data)

// adds a reference to the list ( decides itself on what server it will land)
Add(Reference<Referenceable> reference)

// finds and removes a reference
Remove(Reference<Referenceable> reference)

It might consist of A managing resource


class ShardedResource : Referenceable
{
    // more resources that contain more of the list
    List<SubSharedResources> subresources;

    List<Referenceable> elements;
}

