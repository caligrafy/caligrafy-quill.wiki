Caligrafy Quill **2.33.1** is a fix release of [2.33.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.33.0): one import map per page.

A page that already mapped a name of its own (a library it bundles, such as `three`) got a second import map from
`importmap()`, and browsers that do not merge import maps ignore the second: the library was not found. Give those
entries to `importmap()` and remove the page's own `script(type='importmap')`:

```pug
!= importmap(['three' => $home . 'public/js/vendor/three/three.module.js'])
```

```bash
php caligrafer.php update
```

Claude Code plugin **1.45.1**. See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
