The **audit log** records what your application's capabilities did. It keeps one row for every capability call that
changes data and for every call that is refused. Each row says when the call happened, through which channel, who made
it (a person, a token, the command line or a job), which capability was called and what the outcome was. Inputs are
never stored. `Capabilities::call()` writes the rows, so every channel appears in the log, which means pages, forms,
REST, the JS client, MCP, the command line, the queue and the scheduler. The audit log exists since 2.1.0.

<br/>

## By hand

1. **Create the table.** `docker compose exec dev-box php caligrafer.php platform install` creates `caligrafy_audit`.
   Without the table nothing is written, and nothing fails either.
2. **Read the log.**
    ```bash
    docker compose exec dev-box php caligrafer.php audit --capability create_book --limit 5
    ```
    ```text
     2026-11-07 23:18:39  mcp   token  1            create_book                  invalid  Some of the inputs are invalid
     2026-11-07 23:18:25  rest  token  1            create_book                  invalid  Some of the inputs are invalid
     2026-11-07 23:18:25  rest  token  1            create_book                  ok
     2026-11-07 23:18:25  rest  token  2            create_book                  forbidden  This needs the scope books:write
     2026-11-07 23:18:25  rest  guest  -            create_book                  unauthenticated  Sign in or send a personal access token
    ```
    `audit` on its own shows the latest 50 calls of every capability.

<br/>

## <a name="what"></a>What is written

| A call | Written |
| --- | --- |
| succeeds, and the capability is not `readOnly` | yes, outcome `ok` |
| succeeds, and the capability is `readOnly` | no |
| is refused with a `ServiceError` | yes, outcome its code (`invalid`, `unauthenticated`, `forbidden`, `not_found`, `conflict`) and its message |
| throws any other exception | yes, outcome `error`, detail the exception's class |
| is refused because a visitor's form failed the check of a capability declared `human: true` (2.36.0) | yes, outcome `human`, detail the reason: `trap`, `token`, `fast`, `expired`, `reused` or `challenge` |

A `human` refusal through `Capabilities::call` (a page, a form, an action, REST) writes two rows: `human` with its reason, then `invalid` with `Human::message()`. Through the sign-up of `Route::auth(['human' => true])` it writes only the `human` row, because the sign-up refuses before it calls the capability.

The reasons mean this. `trap` says the hidden field that people never see was filled. `token` says the signed token of `=human()` is missing or forged. `fast` says the form came back sooner than `HUMAN_MIN_SECONDS` (3), and `expired` later than `HUMAN_MAX_SECONDS` (7200). `reused` says the token already served three times. `challenge` says the Cloudflare Turnstile answer was missing or wrong, when Turnstile is set up.

The table `caligrafy_audit` has these columns:

| Column | Value |
| --- | --- |
| `occurred_at` | when (PHP's clock, `SERVER_TIMEZONE`) |
| `actor_type` | `user`, `token`, `key` (the legacy API key), `cli`, `guest`, or the system of a job or an event (`schedule`, `queue`, `webhook`) |
| `actor_id` | the token id or the user id, or the job's name; empty for the command line, the legacy key and guests |
| `channel` | `web`, `rest`, `mcp` or `cli` |
| `capability` | its name |
| `outcome` | `ok` or the refusal's code, `human` for a visitor the human check refused, or `error` |
| `detail` | a short note (the refusal's message), 500 characters at most |

A change confirmed in [Snap](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant) is also
written as `snap_confirm`, and its detail says what was confirmed.

<br/>

## <a name="php"></a>From PHP

```php
use Caligrafy\Audit;

$rows = Audit::latest(200, 'delete_book');   // newest first, 1 to 1000 rows; the capability is optional
```

`Audit::record($context, $capability, $outcome, $detail)` lets you write a row yourself. It returns `false` instead of
failing when the table is missing. To show the log to administrators, write a read-only capability of `level: 1` that
returns `Audit::latest()`.

The API reference covers [`Caligrafy\Audit`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#audit),
[`Audit::latest()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Capabilities#audit-latest) in full.

<br/>

## Common mistakes

+ **Looking for the successful reads.** A read-only capability is written only when it is refused.
+ **The audit time and the `created_at` of rows differ by hours** (G65). Before 2.3.0 the audit used PHP's clock, while
  the `DEFAULT CURRENT_TIMESTAMP` columns used MySQL's. Since 2.3.0 `Database::connect()` sets MySQL's session time zone
  to PHP's (`DB_TIMEZONE=server` keeps MySQL's). Rows written before the upgrade keep their old times.

<br/>

## Related pages

+ [Read-only and destructive capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/Read-Only-and-Destructive-Capabilities)
+ [The context](https://github.com/caligrafy/caligrafy-quill/wiki/The-Context) explains the actor types
+ [Caligrafer: `audit`](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer#audit)
