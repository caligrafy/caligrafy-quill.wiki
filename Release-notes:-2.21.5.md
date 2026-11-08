Caligrafy Quill **2.21.5** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **A browser no longer keeps the scripts of the deploy before.** `loadVue()` adds a version to a client app's scripts,
  which changes at each deploy.
+ The Claude Code plugin is 1.33.5.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
