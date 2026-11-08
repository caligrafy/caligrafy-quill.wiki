Caligrafy Quill **2.21.3** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **A session knows how it signed in.** `AuthRoutes::signedInBy()` answers `password` or `passkey` through `Route::auth`, or
  what you recorded with `AuthRoutes::signIn($user, null, 'face')` or `AuthRoutes::rememberSignIn('face')`.
+ **The face login recipe is safer.** A session opened with a face alone (a photo can pass) can no longer change the
  enrolled face or register a passkey.
+ The Claude Code plugin is 1.33.3.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

If you built face sign-in from the recipe, add its `mayChangeSignIn()` check to enrolment and to passkey registration.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
