Caligrafy Quill **2.24.1** is a fix release of [2.24.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.24.0).

+ **Tests that fake the assistant's model pass again.** On 2.24.0 the designer of Snap cards also sent its requests to
  `Snap\Planner::$transport`, so a test's fake received them. The designer has its own fake,
  `Snap\Designer::$transport`, and otherwise asks Claude only when `ANTHROPIC_API_KEY` is set.
+ The Claude Code plugin is 1.36.1.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change in your project.
