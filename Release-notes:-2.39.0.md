Caligrafy Quill **2.39.0** lets a site sign people in with accounts that live on another site, without keeping a copy of anyone.

### Why this matters

Caligrafy Quill is the open-source framework that bridges the server and the client. Until now, a site that signed people in through another site, such as a site next to Caligrafy Cloud, had to keep its own row for each person. That copy could be deleted on its own while the real account lived on, and the person then signed in again as someone new. caligrafy.com met exactly this.

### One account, kept where it lives

In `web.php`, use `Auth::accounts` in place of `Auth::authentication`.

```php
Auth::accounts('User', ['check' => function ($user) { return Partner::stillThere($user); }]);
```

Your site keeps no users table. It signs in the account the other site gives, and every 5 minutes it asks that site whether the account still exists. An account deleted there is signed out here at its next page. Your pages keep `signedIn`, `level` and `comeBack` as they are. [Keeping no copy of the accounts](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#accounts) shows the whole sign-in.

### On caligrafy.com

caligrafy.com now keeps its accounts on Caligrafy Cloud only. Deleting someone on its Users page asks for a confirmation, then deletes their account everywhere, and they can no longer sign in to either site.

### How to update

```bash
php caligrafer.php update
```

Nothing changes for a site that keeps its own users with `Auth::authentication`. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.51.0**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
