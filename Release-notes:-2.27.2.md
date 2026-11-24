Caligrafy Quill **2.27.2** is a fix release of [2.27.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.27.0),
found while turning Holiday Bingo into an iOS and Android app: one game hosted on an iPhone simulator and played on an
Android emulator.

+ **`Route::mobile` without accounts**: a project whose capabilities are public (a game, a catalog) can have a phone
  app. The line then only lets the project's apps call the site (CORS), with no sign-in addresses.
+ **Apps that use the JS client** (`public/js/capabilities.js`) can call the site: the browser's preflight now allows
  the `X-CSRF-Token` header the client sends.
+ **Plugin 1.39.2**: what the devices showed about a phone app made of the site's own pages (G183).

## How to update

```bash
php caligrafer.php update
```

Nothing changes for a project with accounts.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
