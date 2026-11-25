Caligrafy Quill **2.30.0** caps the emails an app sends in an hour. Every email goes through `Mail::sendMail()`:
sign-up confirmations, password resets, notifications and an app's own emails.

+ **`MAIL_RATE_PER_HOUR`**: empty or 0 (the default) changes nothing. A number is the most emails per clock hour,
  counted in the cache, shared by the web server, the queue and the scheduler. Over it nothing is sent, the server
  log says so and `sendMail()` returns `false`.
+ **`Mail::limited()`** says the last email was held back; **`Mail::rate()`** and **`Mail::sentThisHour()`** read the
  limit and the count. Notifications report such an email as `rate-limited`, and still send the push.
+ **On Caligrafy Cloud**, every app without its own `MAIL_HOST` sends through Cloud's mail, from
  `<name>-app@caligrafy.com`, and Cloud sets this limit with it: one app's loop, or a bot at a sign-up form, cannot
  stop email for the others.
+ **Fixed**: `new Mail()` in a command, a job or a test that did not load the settings reads `MAIL_*` from the
  environment instead of stopping.

```bash
php caligrafer.php update
```

Nothing changes until `MAIL_RATE_PER_HOUR` is set. Claude Code plugin **1.42.0**: gotchas G186 (a sign-in page shows
a waiting message once) and G187 (the hourly limit holds emails back, it never queues them).

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
