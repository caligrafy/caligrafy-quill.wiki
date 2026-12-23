Caligrafy Quill **2.40.1** is a fix release of [2.40.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.40.0).

### Fixed

A fresh clone of the framework no longer takes the Claude Code plugin source of the framework's own repository. A clone has the same files, including the source named `caligrafy`, and opening it in Claude Code pointed that name at the clone. The framework's repository, and a plugin added from GitHub, were then read from the clone until it was set up or deleted.

Now the plugin checks each time Claude Code starts. In a clone it gives the source the folder's own name, `caligrafy-<folder>-<4 letters>`, gives `caligrafy` back and says so in one line. When everything is right it says nothing. The framework's own repository is marked once with `php caligrafer.php plugin --framework` (the QA suite marks it too), and `doctor` warns there when its plugin is read from another folder. Learn more in [A fresh clone and the framework's own repository](https://github.com/caligrafy/caligrafy-quill/wiki/10.-Claude-Code-Plugin#clone).

Projects that were set up with `quickstart` or `initialize` already had their own name and change nothing.

### How to update

```bash
php caligrafer.php update
```

Contributors run `php caligrafer.php plugin --framework` once in their checkout of the framework.

Claude Code plugin **1.52.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
