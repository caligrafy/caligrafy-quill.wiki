Caligrafy Quill **2.19.6** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **A limit per username, from any address.** `Route::auth(['attemptsPerUser' => 20])` locks a username after that many
  failed sign-ins, wherever they come from, against guessing spread over many machines. It is off by default: anyone
  who knows a username could use it to lock that account, so keep it high. See
  [Sign-in, users and tokens](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#routeauth).
+ **No link to a sign-up page that does not exist.** With `Route::auth(['register' => false])`, the sign-in page and the
  top bar no longer show *Create account*.
+ **Removed controllers stay removed.** A project that deleted `AuthController` or `AdminController` and whose routes
  do not use them no longer gets them back from `update` or `upgrade`, whatever its sign-in.
+ The Claude Code plugin (1.31.6) knows all three.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

`update` replaces `views/default/master/site.pug` and `views/Auth/login.pug` when you never changed them. When you did,
and your app has no sign-up, remove the *Create account* link from your copy.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
