![Caligrafy: Describe it. Approve it. Ship it.](https://github.com/caligrafy/caligrafy-quill/blob/master/public/images/resources/describe-approve-ship-banner.png)

Caligrafy Quill **2.16.3** is a release of [2.16.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.16.0).

<br/>

## Password-protected apps on Caligrafy Cloud

+ Until an app is offered to the marketplace, its owner can lock it with a password on its Caligrafy Cloud page
  (off by default). See [Putting it online](https://github.com/caligrafy/caligrafy-quill/wiki/Putting-it-Online#cloud).
+ `php caligrafer.php cloud apps`, `cloud status` and the end of `cloud deploy` print `[password protected]` for a
  locked app, never its password.

The Claude Code plugin (1.28.3) knows that a locked app answers a redirect to its password page, or `401` to an API
call, and that it is online (gotcha G114): `/caligrafy-quill:ship` and `/caligrafy-quill:deploy` no longer take it
for a failed deploy.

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
