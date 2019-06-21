We generally follow the signal protocol to establish and maintain encrypted channels. 
But the specification doesn't some things eg. how long to wait for something.
This is an attempt to gather and set recomendations that are used on client implementations. Keep in mind that noone is bound to these.

## Timeouts
* Generall timeout is 28 days bevore a message is dropped

## Counts
* A given ratchet key is only ratcheted forward if the message with the next ratched number is received, or the next message index is `30` higher then the last received

