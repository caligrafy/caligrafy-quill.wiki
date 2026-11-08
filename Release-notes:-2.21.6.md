Caligrafy Quill **2.21.6** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0).

+ **New client apps load `app.js` with a version.** Without it, a browser holding the old `app.js` never received the script
  versions of 2.21.5.
+ The Claude Code plugin is 1.33.6.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

In a client app made earlier, change the `app.js` line of its pages:

```php
<script src="<?php echo APP_SERVICE_ROOT.'app.js?v='.@filemtime(PUBLIC_PATH.'js/services/app.js'); ?>"></script>
```

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
