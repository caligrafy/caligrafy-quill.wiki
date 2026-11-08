Caligrafy Quill **2.19.1** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).
Rewriting the documentation for 2.19, every example was run, and that found the bugs this release fixes.

**Security**
+ Client app pages (`views/Client/app.pug`) no longer print the session cookie or the `Authorization` header into
  the page: `env.request` is now `request()->forClient()` (the address, the method, the route and the query string).
+ The root `.htaccess` refuses `backups/`, where `update` and `upgrade` copy the files they replace.
+ The Vue single page application template (`php caligrafer.php create`) no longer builds an API key into its public
  bundle: it calls the application with the session and an `X-CSRF-Token` header, like the other client apps.
+ `.gitignore` ignores every `.env.*` file (`.env.testing`, `.env.production`...) except `.env.example`.

**Fixed**
+ The sign-out form of `Route::auth` (`POST /logout`) signs out and redirects; it answered `[ERROR 3000]`.
+ `required_file` (or `required|file`) makes a file input required on every channel, and in the schema agents see.
+ `POST /mcp` without a token answers MCP's 401 with `WWW-Authenticate: Bearer`, so agents start their sign-in.
+ `php caligrafer.php migrate --env .env.testing` works (and `migrate status --env ...`).
+ The single page application template builds to files that work from `public/<name>/dist/`: hash addresses,
  relative paths, and `dist/` is committed (the production image has no Node).

**Documentation.** The README, this wiki and the [course](https://github.com/caligrafy/caligrafy-quill-course) are
rewritten for 2.19: each topic with Claude and by hand, one prescriptive way, every example run. The Claude Code
plugin (1.31.1) has the gotchas G136-G141, the AI recipes as capabilities, and guards webhook capabilities.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Then check:
+ **Client app pages:** `update` replaces `application/views/Client/app.pug` when you never changed it. When you
  did, it writes `app.pug.caligrafy-new` next to it: in your copy, replace `'request' => request()` with
  `'request' => request()->forClient()`.
+ **A single page application made with an earlier `create`:** its bundle holds the key. Move it to the session
  calls of the new template (see
  [Setting up the Vue application](https://github.com/caligrafy/caligrafy-quill/wiki/9.8.1---Setting-up-the-Vue-application)),
  rebuild it, and create a new key (`php caligrafer.php generateapikey`) or turn the legacy key off
  (`LEGACY_API_KEY=false`).
+ **A capability behind `Route::webhook`:** start its `handle()` with
  `if ($context->actorType() !== 'webhook') throw ServiceError::forbidden('...');`, so REST and agents cannot send it
  made-up events ([Declarative routes](https://github.com/caligrafy/caligrafy-quill/wiki/Declarative-Routes#webhook)).

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
