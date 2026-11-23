Caligrafy Quill **2.26.3** is a fix release of [2.26.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.26.0).

+ **Dependencies brought up to date.** vlucas/phpdotenv 5.8.1 reads `.env` faster (nested variables and multi-line
  values), with the same values; PHPUnit 12.5.45 fixes its baselines and its JUnit output; symfony/polyfill-mbstring
  1.43.3 comes with them. `composer audit` finds no advisory.
+ The Claude Code plugin is 1.38.3.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing else to change.
