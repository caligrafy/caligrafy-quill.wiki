Caligrafy Quill **2.35.2** is a fix release of [2.35.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.35.0). It brings the libraries that come with the framework up to date.

### The build tools of the client and mobile apps

When you create a Vue app (`php caligrafer.php app`) or a phone app (`php caligrafer.php mobile`), Caligrafy copies a template whose `package-lock.json` decides which build tools npm installs. Those locks carried security advisories in cross-spawn, tar and minimatch. They are tools that run while you build, on your computer or in CI, and none of them ends up inside the app you ship.

The locks now install the fixed versions. The mobile template moves to Capacitor 8.7.1, whose command line tool uses the fixed tar. Three moderate advisories remain in `@capacitor/assets`, the tool that draws the app icons, because no fixed version exists yet.

### PHP libraries

The development libraries get their latest patches: sebastian/comparator 7.1.9, symfony/var-dumper 7.4.26, symfony/deprecation-contracts 3.8.1 and symfony/polyfill-mbstring 1.44.1.

### Your own apps

An app created before this release keeps its own `package-lock.json`. To bring it up to date, run this in its folder:

```bash
cd public/<app>
npm update
npm audit
```

The same is true of PHP libraries that your project added itself. For example, `php caligrafer.php add ai` brings guzzle with the Groq library, and guzzle 7.17.4 fixes six advisories published in November and December 2026. `php caligrafer.php doctor --only packages` names every library of your `composer.lock` that has an advisory, with the command that updates it.

### How to update

```bash
php caligrafer.php update
php caligrafer.php doctor --only packages
```

Claude Code plugin **1.47.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
