Caligrafy Quill **2.33.0** keeps a page's scripts on one release, so a release never leaves a page that does nothing.

A page loads its own script with `?v=<time>`, but what that script imports (`./app.js`, `../capabilities.js`) was
fetched at its plain address, where a browser may keep an old copy. After a release that added a capability, a page
script importing the new function from an old cached `capabilities.js` stopped at load with "does not provide an
export named ...": its tabs and buttons did nothing until a hard refresh.

Caligrafy's layouts now print an **import map** in their head: every `.js` under `public/js` is imported at an
address versioned by its modification time.

```pug
head
  meta(charset="UTF-8")
  != importmap()
```

+ **Caligrafy's layouts** (`site.pug`, `layoutblocks.pug`) have it: nothing to do.
+ **A layout of your own**: add `!= importmap()` to its head, before any `script(type='module')` (gotcha G190).
+ `node_modules`, `dist` and `vendor` folders are left out: they are built or versioned their own way.

```bash
php caligrafer.php update
```

Claude Code plugin **1.45.0**.

See the [views page](https://github.com/caligrafy/caligrafy-quill/wiki/7.-Views#templates) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
