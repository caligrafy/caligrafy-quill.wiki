Caligrafy Quill **2.38.1** is a fix release of [2.38.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.38.0). It gives people who already use Claude Code another way in.

### Add Caligrafy to Claude Code once

You can still clone Caligrafy and open Claude Code in that folder. If you already use Claude Code, you can now add Caligrafy once for your whole computer instead:

```bash
claude plugin marketplace add caligrafy/caligrafy-quill
claude plugin install caligrafy-quill@caligrafy
```

Then open Claude Code in an empty folder and give it your idea with `/caligrafy-quill:idea`. Claude gets the framework into that folder first, then builds your app the usual way.

### One copy of the plugin in a project

Each project carries the plugin of its own release. Inside a project, the plugin added for the whole computer is now turned off, so Claude never loads the two side by side. `initialize`, `update` and `php caligrafer.php plugin` do this for you.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.50.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
