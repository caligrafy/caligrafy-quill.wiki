Caligrafy Quill **2.39.1** is a fix release of [2.39.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.39.0).

### Fixed

`update` no longer adds the users table script, the user capabilities, or the sign-in and user administration views and controllers back to a project with `Auth::accounts`, which keeps no users. The update lists them as `held`, and `--force` adds one anyway.

### How to update

```bash
php caligrafer.php update
```

Claude Code plugin **1.51.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
