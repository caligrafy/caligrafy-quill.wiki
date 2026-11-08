Caligrafy Quill **2.19.8** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **The session cookie is out of reach of JavaScript.** It is now `HttpOnly`, so a script injected in a page cannot read
  the session, and `Secure` when the site is on HTTPS, directly or behind a load balancer that sends
  `X-Forwarded-Proto: https`.
+ The Claude Code plugin is 1.31.8.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change, unless JavaScript of yours read the session cookie: send `X-CSRF-Token` with the session instead.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
