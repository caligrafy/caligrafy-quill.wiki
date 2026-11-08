Caligrafy Quill **2.19.3** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **Sign-in speaks plainly.** A wrong password answers *We couldn't sign you in with those details. Check them and try
  again.*, and too many tries *Too many tries in a row. For your security, wait 15 minutes, then try again.* The
  username (or email) the person typed stays in its field: only the password is typed again. Your own words:
  ```php
  Route::auth(['messages' => ['invalid' => 'That email and password do not match an account.']]);
  ```
  See [Sign-in, users and tokens](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#routeauth).
+ **The user capabilities use the query builder.** Sign up, list, get, update and delete a user
  (`application/services/Users`) read and write with `User::find()`, `User::where()` and `User::insert()`, every value
  bound, as the [query builder](https://github.com/caligrafy/caligrafy-quill/wiki/Queries) teaches.
+ **No old sign-in controller coming back.** A project whose routes sign people in with `Route::auth` can delete
  `application/controllers/core/Auth/AuthController.php`: `update` and `upgrade` no longer add it back.
+ The Claude Code plugin (1.31.3) knows all three.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

`update` replaces the user capabilities and the sign-in page you never changed. When you changed them, it writes the
new version next to yours as `<file>.caligrafy-new`: compare the two and keep what you need. To keep what was typed on
your own sign-in page, give its field `value=$user->username ?? ''` (or the field of your identifier).

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
