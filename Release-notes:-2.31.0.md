Caligrafy Quill **2.31.0** lets a phone app's consent page wear the site's own look.

When a person signs in to a phone app (Route::mobile), the site asks them, on its own page, to allow the phone. That
page used to be Caligrafy's, whatever the site looked like. Now Route::mobile takes a `view`:

```php
Route::mobile(['scheme' => 'com.example.books', 'view' => 'Auth/mobile']);
```

+ **The view**: a copy of `framework/views/mobile/authorize.pug` in `application/views/Auth/mobile.pug`, extending
  your layout. It gets the same `$mobile` (the app's name, the device, the form's action and fields) and `$user`.
+ **Keep the form**: `=csrf()`, the hidden `scheme`, `redirect`, `state`, `challenge` and `device`, and the two buttons
  named `decision` (`allow`, `deny`). Gotcha G188.
+ A name outside `application/views` (with `..` or an extension) is refused when the routes load.

```bash
php caligrafer.php update
```

Nothing changes until `view` is set. Claude Code plugin **1.43.0**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
