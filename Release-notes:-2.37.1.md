Caligrafy Quill **2.37.1** is a fix release of [2.37.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.37.0). It closes a way an application could show internal details to visitors, and it adds a page that explains every error.

### Error messages stay private in production

The routes file of every project ends with a block that catches errors and answers them with `Errors::handle($e)`. Until this release, that block showed the message of any exception thrown while a request was routed, even with `APP_DEBUG=false`. A database that could not be reached could then print its host and its user on the page.

Now only the framework's own errors show their text, and a `ServiceError` answers with its own status and message. Any other exception answers `[ERROR 500] Internal Server Error`, and its real message appears only when `APP_DEBUG=true`, as it already did for errors no block caught. To show a message of your own, refuse with `ServiceError` in a capability.

### Every error, with its cause and its fix

The new [Errors](https://github.com/caligrafy/caligrafy-quill/wiki/Errors) page lists each framework code, each refusal of a capability and the messages people meet most often, with what causes them and how to fix them. The Claude Code plugin and `llms-medium.txt`, a new file with the core pages of the wiki for coding agents, include it.

### A token for a person, by name

`php caligrafer.php token create` now takes the person's username, such as an email, after `--user`, as well as their id. A script can then make a token for someone without looking the id up first:

```bash
php caligrafer.php token create "reading list" --scopes books:read --user ana@example.com
```

### How to update

```bash
php caligrafer.php update
```

Your `web.php` does not change: the fix is in the framework.

Claude Code plugin **1.49.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
