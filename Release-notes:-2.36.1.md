Caligrafy Quill **2.36.1** is a fix release of [2.36.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.36.0). It brings the libraries that come with the framework up to date. Nothing in your application changes.

### The client and mobile app templates

When you create a Vue app (`php caligrafer.php app`) or a phone app (`php caligrafer.php mobile`), Caligrafy copies a template whose `package-lock.json` decides which versions npm installs. Both templates now install vue-router 5.7.3 and vite 8.4.4, and the Vue template pinia 4.1.1. They stay on Capacitor 8.7.1.

The Vue template has no security advisory. The mobile template still reports four moderate advisories in css-what, which only `@capacitor/assets` uses. That tool draws the app icons on your computer, and it is not part of the app you ship. Its authors have not published a fixed version yet.

### PHP libraries

The test libraries get their latest patches: PHPUnit 12.5.50, php-code-coverage 12.5.10 and sebastian/complexity 5.0.1. They are used by `php caligrafer.php test` and are never installed online.

### Your own apps

An app created before this release keeps its own `package-lock.json`. To bring it up to date, run this in its folder:

```bash
cd public/<app>
npm update
npm audit
```

### How to update

```bash
php caligrafer.php update
php caligrafer.php doctor --only packages
```

Claude Code plugin **1.48.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
