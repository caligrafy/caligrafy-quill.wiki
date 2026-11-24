Caligrafy Quill **2.27.1** is a fix release of [2.27.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.27.0),
found while building the course's [lesson 18](https://github.com/caligrafy/caligrafy-quill-course/wiki/18-Bookshelf-in-the-Stores)
on an iPhone simulator and an Android emulator.

+ **`php caligrafer.php mobile` in the Docker server** no longer names the app `com.html.<name>`: the defaults use the
  project's database name when it is its own, and otherwise the command asks for `--id` and `--url`.
+ **Phone apps start at once**, on the session kept on the phone; the site confirms it in the background.
+ **Turning notifications on** asks the site first: without Apple's or Firebase's settings the app says so, instead of
  asking the person's permission for nothing.
+ **A new app's `npm run lint` passes**.
+ **Plugin 1.39.1**, and a *Phone and tablet apps* section in the README.

## How to update

```bash
php caligrafer.php update
```

An app made with 2.27.0 keeps its own `src/mobile/session.js` and `push.js`: copy them again from
`framework/librairies/mobile/src/mobile/` to get these fixes.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
