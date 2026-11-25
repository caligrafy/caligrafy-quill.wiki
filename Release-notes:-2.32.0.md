Caligrafy Quill **2.32.0** keeps every notification inside your app, for a bell and a list.

`Notify::user()` already reached a person's browsers, phones and email. Now each message is also kept for them to
read inside the app, whatever channels they turned on: what a bell with a count needs.

```php
Caligrafy\Notify::user($userId, ['title' => 'Your table is held', 'body' => 'Show the code YUM-4K7PQ.', 'url' => '/me']);
Caligrafy\Notify::inbox($userId);          // items, newest first, and the unread count
Caligrafy\Notify::read($userId, [42]);     // marks it read
```

+ **From a page**: `Notify.inbox()` and `Notify.read()` in `notify.js`, or the `notify_inbox` and `notify_read`
  capabilities (REST, the JS client, a phone app). Your page draws the bell and the list in its own look.
+ **Kept**: the newest 200 messages per user, for 90 days. A message sent with `'inbox' => false` is not kept.
+ **The result** of `Notify::user()` has a fourth key, `inbox` (gotcha G189).

```bash
php caligrafer.php update
php caligrafer.php platform install
```

The deploy step creates the table on Caligrafy Cloud. Claude Code plugin **1.44.0**.

See the [notifications page](https://github.com/caligrafy/caligrafy-quill/wiki/Notifications#inbox) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
