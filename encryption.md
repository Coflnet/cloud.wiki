Generally all nodes and devices connect via TLS directly.
## Command slugs
For additional privacy `Commands` content are encrypted with a `Signal like protocol` from one `Resource` to another.
To know if a Command is encrypted or not the command slug is part of the message sent. This also allows a server to apply additional logic to the message. If this is not needed the slug can be part of the encrypted payload. If the outside slug is emtpy/null it is asumed that the payload is encrypted and contains the actual slug.
## Signal 'like'
Since the best and lightest library we found for encryption was libsodium we tried to implement the [Signal protocol](https://signal.org/docs/) with it. 
Commands are transmitted in an encrypted form between resources if possible. 
The managing server and proxy servers may or may not have the encryption keys they won't attempt execution if they don't have.

