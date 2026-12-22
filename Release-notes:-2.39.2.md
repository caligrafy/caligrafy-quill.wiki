Caligrafy Quill **2.39.2** is a fix release of [2.39.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.39.0).

### Fixed

With `Auth::accounts`, a `check` whose own code asks whether someone is signed in, for instance an API client that signs the person out when the other site refuses it, no longer starts the check again in a loop. While the check runs, `authorized()` does not start another one, so the other site is asked once.

### How to update

```bash
php caligrafer.php update
```

Claude Code plugin **1.51.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
