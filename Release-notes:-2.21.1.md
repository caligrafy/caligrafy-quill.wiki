Caligrafy Quill **2.21.1** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **`Route::action` checks every JSON call.** It needs the page's `X-CSRF-Token` or an API token, signed in or not, as on a
  controller route (`[ERROR 1004]`, 401). In 2.21.0 only signed-in calls that were not `GET` were checked.
+ The Claude Code plugin is 1.33.1.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change if your pages send `X-CSRF-Token` (`apiHeaders()` of `public/js/services/app.js` does).

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
