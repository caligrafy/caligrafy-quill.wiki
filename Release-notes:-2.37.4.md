Caligrafy Quill **2.37.4** is a fix release of [2.37.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.37.0). The framework does not change. The Claude Code plugin helps people start without Docker.

### Start with what your computer has

Until this release, building an app with Claude and `/caligrafy-quill:idea` expected Docker Desktop. Docker is the hardest thing for a newcomer to install, so Claude now looks at the computer first. It uses Docker when it runs. Without Docker, it uses a local server such as MAMP, XAMPP or LAMP with PHP 8.3 or later, and it offers to move the project into that server's web folder. When Docker Desktop or MAMP is installed but not started, Claude asks you to start it. When there is neither, Claude explains that your app needs a place to run on your computer, offers Docker Desktop or MAMP, which is free, and opens the page of the one you pick so that you can install it.

### A shorter way in

The README, the wiki and the course now open with what Caligrafy is and why to pick it, in two short paragraphs, and then go straight to getting started.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.49.4**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
