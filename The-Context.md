Every capability receives a `Caligrafy\Context` as the second argument of `handle()`. The context says **who calls,
through which channel and with which rights**. The caller may be a signed-in person, a token, the command line, a job or
a visitor. Each channel (a page, REST, MCP or the command line) builds the context, and the capability reads it instead
of the request, the session or the headers. This is why the same code works for every caller. The context exists since
2.1.0.

<br/>

## With Claude

Tell Claude what depends on the caller, as in this example:

```text
/caligrafy-quill:new-capability my_loans loans:read read-only: the loans of the person who asks, newest first
```

Claude reads `$context->userId()` in `handle()` and refuses with `ServiceError::unauthenticated()` when there is none.

**Check** two things before you say OK. `php caligrafer.php call my_loans --guest` is refused, and two people each see
only their own rows.

<br/>

## By hand

```php
#[Capability(name: 'my_loans', description: 'Lists the loans of the person who asks, newest first.', scope: 'loans:read', readOnly: true)]
class MyLoans extends Service
{
    public function handle(array $input, Context $context)
    {
        if (!$context->userId()) {
            throw ServiceError::unauthenticated();
        }
        return Loan::where('user_id', $context->userId())->latest()->get();
    }
}
```

A job runs with full access. A capability that only a job may run therefore refuses everyone else by the actor type:

```php
if (!in_array($context->actorType(), array('queue', 'cli'), true)) {
    throw ServiceError::forbidden();
}
```

<br/>

## <a name="members"></a>What it holds

| Member | Meaning |
| --- | --- |
| `$context->channel` | `web`, `rest`, `mcp` or `cli` |
| `$context->user` | the user model of the signed-in person or of the token's owner (`null` otherwise) |
| `$context->token` | the token row (`id`, `name`, `scopes`, `user_id`...), or `null` |
| `$context->ip` | the address of the request (`REMOTE_ADDR`: the visitor's, also behind a proxy in the production image since 2.40.3), or `''` outside a request (2.36.0) |
| `$context->human` | the fields of `=human()` a visitor's request sent (`_human`, `cq_website`, `cf-turnstile-response`), read for a capability declared `human: true`, or `null` (2.36.0) |
| `$context->humanChecked` | `true` once those fields were checked for this call (the sign-up of `Route::auth` with `'human' => true` does it), so a token counts once (2.36.0) |
| `$context->viaAction` | `true` when the call comes from `Route::action` (2.21.0), which is the only way to reach a [web-only capability](https://github.com/caligrafy/caligrafy-quill/wiki/Web-Only-Capabilities) |
| `$context->authenticated()` | anyone but a guest |
| `$context->allows('books:write', 1)` | whether this caller has that scope and level ([Scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access)) |
| `$context->userId()` | the user's id, signed in or owner of the token |
| `$context->level()` | the user's `permissions` column (`Context::$levelAttribute`), `0` without a user |
| `$context->actorType()` | `user`, `token`, `key`, `cli`, `guest`, or the system of a job or an event (`schedule`, `queue`, `webhook`), as written to the audit log |
| `$context->actorId()` | the token id or the user id as a string, or the job's name; `null` for the command line, the legacy key and guests |

<br/>

## <a name="who"></a>Who the channels say calls

| Caller | How the context is made | Rights |
| --- | --- | --- |
| a request with `Authorization: Bearer cq_...` | `Context::fromRequest($request, $channel)` with the token, and its owner when it has one and authentication is on | the token's scopes (an unknown, revoked or expired token is a guest) |
| a request with the legacy API key | `fromRequest` makes a full-access context | everything (actor `key`) |
| a signed-in person (the session) | `fromRequest` with the user | their level |
| nobody | `Context::guest($channel)` | public capabilities only |
| the command line and scripts | `Context::cli()` | everything (actor `cli`) |
| `php caligrafer.php mcp` without a token | `Context::local('mcp')` | everything (actor `cli`) |
| a scheduled job or another system task | `Context::system('schedule', $jobName)` | everything; the audit log records the type and the name |
| a personal access token in code | `Context::forToken($tokenRow, $channel)` | the token's scopes |

`fromRequest()` looks for a token first, then the legacy key, then the session, and otherwise makes a guest. The context
is made once, before the capability runs. So when a [web-only capability](https://github.com/caligrafy/caligrafy-quill/wiki/Web-Only-Capabilities#signin)
signs someone in, it builds a new one with `Context::fromRequest(request(), 'web')` to call as that person.

The API reference describes [`Caligrafy\Context`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#context) in full.

<br/>

## Common mistakes

+ **Reading the session or the request in a capability** (G52). The channel does that, and `$context` says who calls.
  Only a web-only capability may read them.
+ **A job capability that anyone may call.** It runs with full access, so check `actorType()`
  ([Background jobs](https://github.com/caligrafy/caligrafy-quill/wiki/Background-Jobs)).
+ **Trusting the level with an application token** (G53). A token without an owner passes any level.

<br/>

## Related pages

+ [Scopes and access](https://github.com/caligrafy/caligrafy-quill/wiki/Capability-Scopes-and-Access) · [Personal access tokens](https://github.com/caligrafy/caligrafy-quill/wiki/Personal-Access-Tokens)
+ [Calling a capability from code](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Call-a-Capability-from-Code)
+ [The audit log](https://github.com/caligrafy/caligrafy-quill/wiki/The-Audit-Log)
