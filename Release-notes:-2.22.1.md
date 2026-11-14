Caligrafy Quill **2.22.1** is a fix release of [2.22.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.22.0).

+ **Cleaner, shorter builds.** Every production build used to end its library step with `Installation failed after 3
  tries`: a Composer plugin that comes with Pug tried to install a Node tool that no page uses. The build now runs
  Composer without plugins, so the log shows only real failures.
+ **`update` carries the release's Composer plugin settings** (`allow-plugins`) from now on, for a plugin the project
  left as the release before had it.
+ The Claude Code plugin is 1.34.1.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change for builds: the new `Dockerfile` reaches the project and skips Composer plugins.

To turn it off for `composer install` on your computer too, set `"nodejs-php-fallback/nodejs-php-fallback": false` in `composer.json` (under `config.allow-plugins`): `update` does not change it for you, because it runs the updater of the release you come from and keeps a value the project already has.
