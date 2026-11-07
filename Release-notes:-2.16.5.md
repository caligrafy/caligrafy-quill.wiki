![Caligrafy: Describe it. Approve it. Ship it.](https://github.com/caligrafy/caligrafy-quill/blob/master/public/images/resources/describe-approve-ship-banner.png)

Caligrafy Quill **2.16.5** is a release of [2.16.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.16.0).

<br/>

## Shipping from a Mac over SSH

+ `/caligrafy-quill:ship` on a Mac with an SSH key on GitHub: `github.sh push` stopped with no message and pushed
  nothing, and `github.sh publish` took an existing repository for a missing one and asked for the GitHub CLI. macOS's
  bash 3.2 treats an empty array as an unbound variable. Both now work.

The Claude Code plugin (1.28.5) carries the fix (gotcha G116).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

No template changes: nothing to merge. When the update ran in Docker, run `php caligrafer.php plugin` on your computer
in the project's folder, then restart `claude` there.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md) for every change.

<br/><br/>
>[Back to the documentation](https://github.com/caligrafy/caligrafy-quill/wiki)
