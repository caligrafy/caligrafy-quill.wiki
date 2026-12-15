Caligrafy Quill **2.36.0** keeps bots off the public forms that send email or create accounts.

### Why this matters

Caligrafy Quill is the open-source framework that bridges the server and the client. You write a capability once in
PHP, and Caligrafy carries it to Pug pages, JavaScript and Vue code, phone apps, a REST API and AI agents. Some of those
capabilities answer visitors who have not signed in, such as the sign-up page, "forgot your password" or a waitlist,
and they send an email.

Bots were filling these forms on a live app with real people's email addresses, so the app sent email to strangers who
never asked for it. This is called email bombing or subscription bombing. It can also reach phones, because some
email addresses deliver text messages. The people who receive the mail report it as spam, and the mail provider can
block the whole app. The CSRF token of `=csrf()` does not stop it, because a program can open the page and read the
token first.

### A person, not a program

A capability declared `human: true` now answers a visitor only when a person sent it from a page of your site. In the
form, `=human()` goes next to `=csrf()`.

```php
#[Capability(name: 'join_waitlist', description: 'Adds an email address to the waitlist.', public: true, human: true)]
```

```pug
form(method='POST', action=$home . 'waitlist')
  =csrf()
  =human()
```

For the sign-up page, `Route::auth` takes the same check as an option. The `Auth/register.pug` template of 2.36.0
already prints `=human()`.

```php
Route::auth(['home' => '/books', 'human' => true]);
```

`=human()` prints a token signed with `APP_KEY` that records when the page was shown, and a hidden trap field that
people never see. A call is refused when the trap is filled, or when the token is missing, forged, younger than
`HUMAN_MIN_SECONDS` (3), older than `HUMAN_MAX_SECONDS` (7200) or already used three times. Three uses let a person
correct a field and send the form again. A page that prints `=human()` is never kept by a shared cache, because its
token belongs to one visitor (`HttpCache::keepPrivate()`).

Only visitors are checked. Signed-in people, personal access tokens, the command line, jobs and queues are never asked.
A visitor who calls a `human: true` capability through REST or MCP has no page, so that call is refused. The options
`human` and `cache` cannot be combined.

A refused visitor reads one message, whatever failed, so a program learns nothing from it. Your language files can
change it with the key `human.refused`. The audit log records each refusal with the outcome `human` and the reason,
which is `trap`, `token`, `fast`, `expired`, `reused` or `challenge`.

### One email per address

`Human::once($scope, $email, $seconds)` is true the first time an address is seen in a scope within the window and
false after. Put it around the email itself, so that one address receives one email per hour whichever form asks.

```php
if (Human::once('password-reset', $input['email'], 3600)) {
    // send the email
}
```

### Browsers driven by programs

The token and the trap stop programs that post the form directly. A real browser that a program or an AI agent drives
can wait a few seconds and send the form like a person, so it passes them. Cloudflare Turnstile is the layer that stops
it. Create a Turnstile widget for your site in Cloudflare and set its two keys in `.env`.

```ini
TURNSTILE_SITE_KEY=
TURNSTILE_SECRET_KEY=
```

With both keys set, `=human()` shows the Turnstile widget and the server checks its answer with Cloudflare. A Turnstile
answer serves only once, so a page that sends the form with JavaScript calls `turnstile.reset()` after each answer.

The checks never depend on the visitor's address, because behind a proxy every visitor has the proxy's address.

### How to update and turn it on

```bash
php caligrafer.php update
```

Nothing changes until you turn the check on.

1. For the sign-up page, add `'human' => true` to `Route::auth`. An `Auth/register.pug` you never changed gets
   `=human()` from the update. A register view you changed gets a `register.pug.caligrafy-new` next to it, so copy its
   `=human()` line into your view, or every sign-up is refused.
2. For every other public form that sends email or creates accounts, add `human: true` to its `#[Capability]` and
   `=human()` next to `=csrf()` in its form. Put `Human::once()` around the email it sends.
3. Online, set `TURNSTILE_SITE_KEY` and `TURNSTILE_SECRET_KEY` (on Caligrafy Cloud, with
   `php caligrafer.php cloud secret set`).
4. Check it. A `curl` post to the form without its page is refused, and `php caligrafer.php audit` shows the outcome
   `human`. The form sent from its page after a few seconds still works.

[Public forms and bots](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading#bots) explains
the whole feature.

Claude Code plugin **1.48.0** adds gotcha G194. The idea and new-capability skills add the check to the forms they
write, the update skill offers to turn it on, and the `caligrafy-reviewer` agent flags a public form that sends email
without it.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
