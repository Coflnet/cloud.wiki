For more security users can `sign` commands they send. This is currently done via the libsodium function [sign_bytes](https://libsodium.gitbook.io/doc/public-key_cryptography/public-key_signatures) 
the execution chain looks like this:
```
signature = sign_bytes(Concat(sId,rId,type,message));
```
The signature is part of the `MessageData` and should be validated. If there was a successful validation at least once the public key should be saved and no signature free commands should be accepted.

If the user/resource doesn't sign the message the server should.