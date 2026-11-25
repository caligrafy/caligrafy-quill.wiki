Caligrafy Quill **2.28.0** lets an app speak several languages. Pages, form messages, numbers, dates and amounts follow
each visitor's language, and Arabic or Hebrew pages are laid out right to left.

+ **One file per language**: `application/lang/en.json`, `fr.json`, `ar.json`, listed in `APP_LOCALES=en,fr,ar`.
  Words can take variables (`Hello {name}`) and plural forms (`{count} table left|{count} tables left`).
+ **The visitor's language**, found by itself: `?lang=fr` in the address (remembered), then the visitor's earlier
  choice, then the browser's languages, then `APP_LOCALE`.
+ **In views**: `t('home.title')`, `lang_url('ar')` for a language menu, `lang_json('app')` for a page's script.
+ **Right to left**: every page gets `lang` and `dir`, and Caligrafy's stylesheets now mirror on their own.
+ **Form messages** in the visitor's language, and the app's own for languages the validator lacks, such as Arabic.
+ **Money, numbers and dates** in each language's way: `Lang::money(45, 'AED')`.
+ **`doctor`** says when a language's file is missing, broken or incomplete.
+ **Plugin 1.40.0**: the guide [Languages](https://github.com/caligrafy/caligrafy-quill/wiki/9.9.8-Languages).

## How to update

```bash
php caligrafer.php update
```

Nothing changes for an app without `APP_LOCALES`. A project made before 2.28.0 keeps its own `site.pug`: change
`html(lang="en")` to `html(lang=locale(), dir=lang_dir())` there to get right to left.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
