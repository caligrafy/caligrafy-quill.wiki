Caligrafy Quill **2.18.2** is a fix release of [2.18.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.18.0).

+ `php caligrafer.php doctor` checks every framework table, so a project updated to 2.18 without
  `php caligrafer.php platform install` is told that the background jobs, the cache and the migrations need it.
+ The documentation says what 2.17 and 2.18 changed everywhere it applies: classes load when used, `tests/` holds your
  tests, a change to a table that has data is a migration, and the new commands and tables are in every list.
+ The Claude Code plugin (1.30.2) uses migrations, tests and background jobs in every skill that touches them, and its
  reviewer checks them.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
php caligrafer.php platform install
```

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
