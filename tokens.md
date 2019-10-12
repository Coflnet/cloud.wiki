To allow authorization to be passed on without sharing the private key we implemented tokens.

Tokens consist of a set of `claims` and are signed by the `issuer`. The standard Claims are:
* `iss` The `SourceReference` of the issuer that made the token
* `scopes` a komma seperated list of `ScopeSugls`. 
* `aud` The so called audience the token is made for aka the `SourceReference` that has to authenticate to be able to use the token.
* `sub` the subject of the token, can be used to limit to what the token allows access (single object)
* `exp` the unix timestamp when the token will become invalid.
* `id` an unique id assinged by the issuer, allows the token to be made invalid bevore it expires.


## Scopes
Scopes are a collection of `commandSlugs`, kind of a group of commands, that the `scope` allows to execute.
Example:
A token contains the scope `seeProfile`(`getProfileInfo`). Than sender will be allowed to invoke `getProfileInfo` only.