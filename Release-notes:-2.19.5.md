Caligrafy Quill **2.19.5** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **Sign-in for some people only.** `Route::auth(['level' => 1])` lets only people at that permission level or above
  sign in: an operator's dashboard, an admin tool. Anyone below is refused exactly like a wrong password and counted
  toward the lock, so the page never says which accounts exist. See
  [Sign-in, users and tokens](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#routeauth).
+ **Exports keep their header row.** `Route::download('/visits.csv', 'export_visits', ['columns' => ['day', 'visits']])`
  writes that header row, in that order, even when there is nothing to export.
+ **A wrong input to an export answers 422** with what is wrong, as the REST API does (it answered 404). See
  [Downloads](https://github.com/caligrafy/caligrafy-quill/wiki/Declarative-Routes#download).
+ The Claude Code plugin (1.31.5) knows both options.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

A link that relied on a download answering `404` to a bad input now gets `422` and a JSON error.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
