Sometimes you have something, eg. a user, that has some public information, eg his profile. But the profile is a seperate object to who everybody has `read` `Access` and the user itself is not public. After all you don't want to share every private detail with the world. So how do we connect the profile to the user?
By implementing the `IHasPublicInfo` interface.

  