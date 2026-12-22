Three options of `#[Capability(...)]` say who may call a capability. They are `public`, `scope` and `level`, and they are checked
once, in `Capabilities::call()`, for every channel. A page, a form, REST, the JS client, an agent over MCP, the command
line and the jobs all get the same answer. Since 2.1.0.

**Since 2.26.0** an empty `scope` on a write capability (not `readOnly`, not `public`) means a token needs the scope named after the capability (`create_book`) or `*`, and `resource:*` does not cover it. Signed-in people and the command line are unchanged. `php caligrafer.php doctor` lists such capabilities, and `TOKEN_DEFAULT_SCOPES=false` (deprecated) restores the old rule.

<br/>

## With Claude

Say the scope and who may call it:

```text
/caligrafy-quill:new-capability list_books books:read read-only public: the catalog, 20 per page
/caligrafy-quill:new-capability delete_book books:write destructive: only administrators (level 1)
```

**Check** these before you say OK:
+ `php caligrafer.php capabilities` shows `public`, the scope, or `signed in` (no scope) in the second column;
+ `php caligrafer.php call <name> --guest` answers `unauthenticated` for a capability that is not public;
+ a token without the scope gets `403` over REST and does not see the tool in MCP `tools/list`.

<br/>

## By hand

```php
#[Capability(name: 'list_books', description: 'Lists the books of the catalog, 20 per page.', readOnly: true, public: true)]
#[Capability(name: 'create_book', description: 'Adds a book to the catalog and returns it.', scope: 'books:write')]
#[Capability(name: 'delete_book', description: 'Deletes a book for good. Returns its id.', scope: 'books:write', level: 1, destructive: true)]
```

Each class has one attribute. Then try each caller:

```bash
php caligrafer.php call create_book title=Dawn published_year=1987 author_id=2 --guest          # unauthenticated
php caligrafer.php token create "Reader" --scopes books:read
php caligrafer.php call create_book title=Dawn published_year=1987 author_id=2 --token cq_...   # forbidden
```

The second call answers `{"error":{"code":"forbidden","message":"This needs the scope books:write"}}`. With a `level`,
the message ends with `and permission level 1`.

<br/>

## <a name="order"></a>The checks, in order

`Capabilities::call()` runs these checks in turn:

1. **Find it.** An unknown name, or a `webOnly` capability reached by anything but `Route::action`, is `not_found`.
2. **A person, for `human: true`** (2.36.0). A guest's call, from any channel but the command line, must carry the
   fields of `=human()` from a page of the site, or it is `invalid` (422) with one message and the audit log records the
   outcome `human` ([public forms and bots](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading#bots)).
   Signed-in people and tokens skip this check.
3. **`public: true`** means no further check. Anyone may call it, visitors included.
4. **Someone must act.** A guest (nobody signed in, no token) is `unauthenticated` (401).
5. **`$context->allows($scope, $level)`** must be true, or the call is `forbidden` (403).
6. Then the inputs are validated and `handle()` runs. A capability can still refuse more itself, with
   `ServiceError::forbidden()` ([Refusing a call](https://github.com/caligrafy/caligrafy-quill/wiki/Refusing-a-Call-ServiceError)).

<br/>

## <a name="scope"></a>`scope` says what a token may do

A scope is written `<resource>:<action>`, with lowercase letters, digits, `_`, `.` and `-` on each side (`books:read`,
`books:write`). The scopes a token was given cover a required scope when one of them is:

+ the same scope (`books:write`);
+ `<resource>:*` (`books:*` covers `books:read` and `books:write`);
+ `*` (everything).

`scope: ''` on a write capability needs, since 2.26.0, the scope named after the capability (`create_book`), or `*`.
`Capabilities::scopeOf()` gives that scope. On a `readOnly` or `public` capability, `scope: ''` is met by **any** token, and
`TOKEN_DEFAULT_SCOPES=false` (deprecated) brings back the old rule where any token calls a write capability without a
scope. `php caligrafer.php doctor` lists those capabilities under Token scopes. Scopes apply to tokens only. A signed-in person has every scope, and is checked by
the level.

<br/>

## <a name="level"></a>`level` says how much a person may do

`level` is the minimum value of the users' `permissions` column (`Context::$levelAttribute`, `permissions` by default).
`0`, the default, means anyone signed in. `$context->level()` is the user's value, `0` without a user.

| Caller | What `allows($scope, $level)` checks |
| --- | --- |
| the command line, scripts and jobs (`Context::cli()`, `Context::system()`), the legacy API key | nothing, always allowed |
| a signed-in person | `permissions >= level` |
| a token with an owner (`token create ... --user 7`) | the scope, and the owner's `permissions >= level` |
| a token without an owner | the scope only, since the level does not apply |
| a token whose owner was deleted (with authentication on), or of a person with `Auth::accounts` and no `find` | refused |
| a guest | refused (only public capabilities) |

<br/>

## <a name="public"></a>`public` lets anyone call it

`public: true` skips the checks, so a visitor's page, a REST call without a token and any MCP token reach it. Use it for
what anyone may read (the catalog), or for what a visitor must do before having an account. A public capability may still
look at `$context` and refuse. For example, the framework's `register_user` is public but refuses every channel but web pages and the
command line (G81). A public capability that sends email or creates accounts also declares `human: true`, so that bots
cannot use it to email strangers (2.36.0).

<br/>

## <a name="lists"></a>What each caller sees

`Capabilities::available($context)` keeps the capabilities this caller may call (public, or allowed), web-only ones left
out. MCP `tools/list` and `GET /capabilities` show only those, so a token never sees a tool it may not call.

Reference: [`Context::allows()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#context-allows),
[`Tokens::allows()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#tokens-allows),
[`Capabilities::available()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#capabilities-available).

<br/>

## Common mistakes

+ **`service` without `--scope`** (G76) gives `scope: ''`. A token then needs the scope named after the capability, or `*` (2.26.0), and a
  `readOnly` one is open to any token. Give each capability its `resource:action` scope.
+ **Trusting the level with an application token** (G53) fails, because a token without `--user` passes any level. Create agent tokens
  with `--user <id>` when the level matters.
+ **The legacy API key and tokens without an owner never manage users** (G85). The user capabilities need a real
  administrator, so give an agent that manages users a token of an administrator.

<br/>

## Related pages

+ [Personal access tokens](https://github.com/caligrafy/caligrafy-quill/wiki/Personal-Access-Tokens) · [The context](https://github.com/caligrafy/caligrafy-quill/wiki/The-Context)
+ [Authentication, users and levels](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication)
+ [The capability attribute](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Attribute)
