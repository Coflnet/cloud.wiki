To protect from Spam and abuse every `Device`, `Installation` and `User` is limited to a certain amount of `Commands` that it can send in a day.
Furthermore users need to solve a `Captcha` to register new Devices and or an `Installation`.
If a `User` record exists the limit is higher.

Current Limits
* `Device`:`500`
* `Installation`:`300`
* `User`:`10000`

All of these limits can be reset with another Captcha.

One `Command` may reduce the limit by one or more, depending on the computation needed.

`Captchas` may be image clasification or computential intensive ones.
To not stop users it is recomended to use computential challenges most of the time.