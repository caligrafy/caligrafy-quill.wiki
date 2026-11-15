Caligrafy Quill **2.26.1** is a fix release of [2.26.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.26.0).

+ **Capability calls are 1.75 to 1.9 times faster** on the web server, with the same answers. Each call rebuilt the
  registry of every capability (sorting every class, reading every attribute); it now reads a cached copy kept next
  to the class map, out of date as soon as a file changes, and loads only the capability it calls. On the benchmark
  machine (2 CPUs): a capability returning 20 items went from 2,816 to 4,948 requests per second, 20 database rows
  from 2,319 to 4,398.
+ A second class reusing a capability's name outside `application/services/` now shows its error on the capabilities
  list, MCP and `doctor`, not on that one call (G171).
+ The Claude Code plugin is 1.38.1.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing else to change.
