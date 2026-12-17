A **capability** is a class of `application/services/` that extends `Caligrafy\Service` and carries the attribute
`#[Capability(...)]`. The attribute says what the capability is called, what it does, who may call it and how the
channels treat it. This page lists every option, and each one has a page of its own. Since 2.1.0 (`webOnly` 2.21.0,
`async` 2.23.0).

**Since 2.26.0**, `cache: <seconds>` lets shared caches keep a visitor's answer, with `readOnly: true` and `public: true` (see [performance](https://github.com/caligrafy/caligrafy-quill/wiki/Performance-and-Deployment)). Also since 2.26.0, an empty `scope` on a write capability means a token needs the scope named after the capability, or `*`.

<br/>

## With Claude

```text
/caligrafy-quill:new-capability delete_book books:write destructive: only administrators (level 1)
```

Claude runs `php caligrafer.php service <Folder>/<Name> --scope <scope>` and writes the attribute. It gives a `description`
written for an AI agent, the scope, and `readOnly`, `destructive`, `level` or `public` from what you asked.

**Check** before you say OK. `php caligrafer.php capabilities` lists it with the scope (or `public`) and the flag you
expect (`read`, `writes`, `destroys`).

<br/>

## By hand

`php caligrafer.php service Bookshelf/DeleteBook --scope books:write` writes the class with its name in snake_case
(`DeleteBook` becomes `delete_book`). Then complete the attribute:

```php
<?php

use Caligrafy\Capability;
use Caligrafy\Context;
use Caligrafy\Service;
use Caligrafy\ServiceError;

#[Capability(
    name: 'delete_book',
    description: 'Deletes a book of the catalog for good, with its loans and its tags. Returns the id of the deleted book.',
    scope: 'books:write',
    level: 1,
    destructive: true
)]
class DeleteBook extends Service
{
    public $rules = array('id' => 'required|integer');

    public $descriptions = array('id' => 'The id of the book to delete');

    public function handle(array $input, Context $context)
    {
        if (Book::where('id', $input['id'])->delete() === 0) {
            throw ServiceError::notFound('There is no book #' . $input['id']);
        }
        return array('deleted' => (int) $input['id']);
    }
}
```

<br/>

## <a name="options"></a>Every option

The arguments of the attribute's constructor, in their order (`framework/core/Capability.php`):

| Option | Type, default | What it does | Learn more |
| --- | --- | --- | --- |
| `name` | `string`, required | snake_case, a letter then letters, digits and `_`, 64 characters at most, unique in the application. How REST, MCP, the JS client, the command line and the routes name it. Any other name throws `InvalidArgumentException` | [Calling a capability from code](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Call-a-Capability-from-Code) |
| `description` | `string`, `''` | one or two sentences that say what it does and what it returns. Agents read it as the tool description | [MCP for AI agents](https://github.com/caligrafy/caligrafy-quill/wiki/MCP-for-AI-Agents) |
| `scope` | `string`, `''` | the token scope it needs, `resource:action` (`books:write`). `''` on a write capability means, since 2.26.0, the scope named after the capability (`create_book`) or `*`. On a `readOnly` or `public` one it means any token | [Scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access) |
| `level` | `int`, `0` | the minimum value of the users' `permissions` column. `0` means anyone signed in | [Scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access#level) |
| `readOnly` | `bool`, `false` | it changes nothing, so it is not audited when it succeeds, can be page data and a download, `readOnlyHint` for agents | [Read-only and destructive](https://github.com/caligrafy/caligrafy-quill/wiki/Read-Only-and-Destructive-Capabilities) |
| `destructive` | `bool`, `false` | it deletes or overwrites data, so agents get `destructiveHint` and ask the user first | [Read-only and destructive](https://github.com/caligrafy/caligrafy-quill/wiki/Read-Only-and-Destructive-Capabilities#destructive) |
| `public` | `bool`, `false` | anyone may call it, without signing in or a token | [Scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access#public) |
| `mcp` | `bool`, `true` | `false` keeps it out of the MCP tools (one only a browser can use, such as a push subscription). REST still reaches it | [MCP for AI agents](https://github.com/caligrafy/caligrafy-quill/wiki/MCP-for-AI-Agents#mcpfalse) |
| `webOnly` | `bool`, `false` | `true` (2.21.0) means only `Route::action()` reaches it, and it may read the session and sign people in | [Web-only capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/Web-Only-Capabilities) |
| `async` | `bool`, `false` | `true` (2.23.0) marks a slow capability. Snap runs it in the background as a Track card: Task. Other channels call it as before | [Async capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/Async-Capabilities) |
| `cache` | `int`, `0` | seconds (2.26.0, at most 86400, `HttpCache::MAX`) that shared caches (the production image's own cache, a CDN) may keep the answer to a REST `GET` by a visitor without a session cookie or a token. It needs `readOnly: true` and `public: true`, cannot be `webOnly`, and cannot be combined with `human`. Any other value throws `InvalidArgumentException` | [Performance and deployment](https://github.com/caligrafy/caligrafy-quill/wiki/Performance-and-Deployment) |
| `human` | `bool`, `false` | `true` (2.36.0) answers a visitor only when a person sent the form from a page of the site, with `=human()` next to `=csrf()`. Signed-in people, tokens and the command line are not asked, and REST or MCP visitors are refused. Use it on public forms that send email or create accounts. It cannot be combined with `cache` | [Public forms and bots](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading#bots) |

The class itself declares the inputs (`$rules`, `$filters`, `$descriptions`) and `handle()`, as
[Capability inputs](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Inputs) explains. Its constructor gets what it
uses from the [container](https://github.com/caligrafy/caligrafy-quill/wiki/Dependency-Injection).

`php caligrafer.php service <Folder>/<Name> [--scope <scope>] [--read-only]` writes `scope` and `readOnly`. There is no
flag for `destructive`, `level`, `public`, `mcp`, `webOnly`, `async`, `cache` or `human`, so write them in the attribute.

<br/>

## <a name="registry"></a>How the attribute is found

`Caligrafy\Capabilities::all()` builds the registry once per request. It loads the files of `application/services/`
that mention `#[Capability]` (with the class map, 2.18.0) and the framework's own capabilities of `framework/services/`,
then keeps every class that extends `Service`, is not abstract and carries the attribute. Two classes that declare the
same name stop the registry with a `LogicException` naming both. A class outside `application/services/` (a package, a
test) is added with `Capabilities::register(MyService::class)`.

Since 2.26.1, with the class map, the registry is also kept in a file next to the class map (in the system's
temporary folder). A call by name (REST, MCP, the JS client, `Capabilities::call()`) reads it and loads only the file
of the capability it calls, instead of finding and reading every service on every request. It is out of date as soon
as the class map is (a file of `application/` added, removed or edited, found at once while you develop, within a
minute with `APP_ENV=production`) or a file of `framework/services/` changes. A name it does not have (a class
declared elsewhere, registered by hand) builds the registry as before, and `CLASS_MAP=false` keeps no file.

The reference is in [`Capability`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#capability),
[`Capabilities::all()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#capabilities-all),
[`Capabilities::register()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#capabilities-register).

<br/>

## Common mistakes

+ **`service` without `--scope`** (G76). It writes `scope: ''`. Since 2.26.0 a token then needs the scope named after the
  capability (`create_book`) or `*`, which few tokens are given, and a `readOnly` one is open to any token. Give a scope, or
  write it in the attribute right away.
+ **`webOnly: true` on a feature agents or programs need** (G143). They get "There is no capability". Keep the work in a
  plain capability and let the web-only one call it with `$this->capability()`.

<br/>

## Related pages

+ [Services, capabilities and MCP](https://github.com/caligrafy/caligrafy-quill/wiki/11.-Build-Once:-Services,-Capabilities-and-MCP), the whole chapter
+ [Your first capability](https://github.com/caligrafy/caligrafy-quill/wiki/Your-First-Capability), the short tour
+ [Capability inputs](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Inputs) · [Refusing a call](https://github.com/caligrafy/caligrafy-quill/wiki/Refusing-a-Call-ServiceError) · [The context](https://github.com/caligrafy/caligrafy-quill/wiki/The-Context)
+ [API reference: services and capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities)
