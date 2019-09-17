This document describes what happenens when `Device` first installs an `App`.

1. The `Device` selects one of the `Server`s in its managing server list. On first start this usually only is the serverId of the `App`.
2. It registers itself on that server and receives an `Id`.
3. It creates and registers as installation of the `App`
4. After the user accepts the privacy policy an `User`-Account is created  or the user logs in
5. `AppData` is created or loaded
6. The App can use the cloud :)