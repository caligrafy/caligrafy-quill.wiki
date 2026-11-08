Caligrafy Quill **2.21.2** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **A route variable is never replaced by the query string.** On a `GET`, `Route::action` and `Route::capability` now keep
  it: `/books/3?id=9` is the book 3.
+ **A passkey sign-in follows `Route::auth`'s `level`.**
+ `php caligrafer.php client` leaves out web-only capabilities.
+ The wiki, the README and the Claude Code plugin (1.33.2) now teach every request as a declared route.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change, unless a program passes a route variable through the query string on purpose.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
