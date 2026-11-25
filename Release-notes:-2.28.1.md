Caligrafy Quill **2.28.1** is a fix release of [2.28.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.28.0),
found while building an app in English, French and Arabic.

+ **One `APP_LOCALE`** in the `.env` template, `en` by default. A value with a region, such as `en_US`, is read as its
  language.
+ **Sign-up in every language**: the message under the password field, when the two passwords differ, is the app's own
  `mismatch` message of `Route::auth`.
+ **Clearer errors in the JS client**: an answer that is not JSON, such as a PHP warning printed before it while
  developing, becomes an error that shows its start, instead of *Cannot read properties of null*. Run
  `php caligrafer.php client` to get the new client.
+ **Plugin 1.40.1**.

## How to update

```bash
php caligrafer.php update
php caligrafer.php client
```

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
