Caligrafy Quill **2.21.7** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **A route variable is never replaced by the query string,** in controllers and `$this->call()` too.
+ **`Route::form` with `signsIn` records how the person signed in** (`password`, or `signsInWith`), for `AuthRoutes::signedInBy()`.
+ **The SPA template no longer holds an API key.**
+ **The wiki, the README and the plugin were read in full against the code and corrected.**
+ The Claude Code plugin is 1.33.7.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change, unless a program sends a route variable through the query string on purpose.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
