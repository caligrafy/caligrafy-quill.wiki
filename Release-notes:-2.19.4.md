Caligrafy Quill **2.19.4** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **Sign-up speaks plainly too.** The sign-up page of `Route::auth` now says:

  | When | It says |
  |---|---|
  | the two passwords differ | The two passwords don't match. Type the same password in both fields. |
  | a field needs a fix | A few details need a fix: see the notes under the fields. |
  | the account already exists | An account already exists with these details. Sign in instead, or use other details. |
  | after signing up, on the sign-in page | Your account is ready. Sign in to start. |

  Each one is yours to change, like the sign-in words of [2.19.3](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.3):
  ```php
  Route::auth(['messages' => ['register_taken' => 'This email already has an account: sign in instead.']]);
  ```
  The keys: `invalid`, `locked`, `mismatch`, `register_invalid`, `register_taken`, `registered`. See
  [Sign-in, users and tokens](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#routeauth).
+ The Claude Code plugin (1.31.4) knows the new keys.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
