Caligrafy Quill **2.36.2** is a fix release of [2.36.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.36.0). It fixes one way a client app could break after a release, and it brings the documentation up to date with everything released since 2.23.0.

### Client apps always load the current JS client

A client app made with `php caligrafer.php app` has a page, `public/<app>/index.php`, whose script loads the generated JS client, `public/js/capabilities.js`. Nothing gave that file a version in its address, so a browser could keep the copy of the previous release. When the new page script then used a capability that the old copy did not have, the page stopped with "does not provide an export named ...".

The Pug layouts solved this in 2.33.0 with the import map, which gives every script of `public/js` an address that changes with the file. The client app template now prints the same import map in its head. If you made a client app before this release, open its `index.php` and add this line after its `<title>`:

```php
<?php echo importmap(); ?>
```

The [JS client](https://github.com/caligrafy/caligrafy-quill/wiki/The-JS-Client) page explains the import map.

### The documentation covers every recent release

The wiki, the README and the Claude Code plugin now describe everything released since 2.23.0. Among the pages that changed:

+ [Security and upgrading](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading) lists what to do when you update from 2.25.0 to each release up to this one.
+ [Capability scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access) and the token pages say what 2.26.0 changed: a capability that changes data and has no scope needs, from a token, the scope named after it.
+ [Caligrafer](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer) describes the `add`, `optimize`, `async` and `mobile` commands and every check of `doctor`.
+ [The production image](https://github.com/caligrafy/caligrafy-quill/wiki/The-Production-Image) describes what the container does at start.
+ The password reset and sign-up recipes keep bots away with `human: true` and `=human()`, and [The audit log](https://github.com/caligrafy/caligrafy-quill/wiki/The-Audit-Log) explains the outcome `human`.

The Claude Code plugin's update skill now has the steps of every release since 2.24.0, and its reviewer checks the pitfalls G154 to G192.

### How to update

```bash
php caligrafer.php update
```

Then add the import map line to each client app made before this release, as shown above.

Claude Code plugin **1.48.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
