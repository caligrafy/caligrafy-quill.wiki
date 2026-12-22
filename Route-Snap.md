# Snap Cards and the assistant with `Route::snap`

`Route::snap($options)` turns every capability of the app into a card and adds an assistant that answers with those
cards, all in one line of `web.php`. It exists since 2.23.0. This page covers the declaration. What people get, the card
types, the card views and the hints are described in [Snap Cards and the assistant](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant).

```php
Auth::authentication('User', 'users');
Route::snap();
```

<br/>

## With Claude

```text
"Add Snap Cards and the assistant to the app."
```

**Check** these points before you say OK:
+ `Route::snap();` is below `Auth::authentication(...)`.
+ `php caligrafer.php snap install` was run, which creates the `caligrafy_snap_*` tables.
+ `/assistant` opens for a signed-in person and `/snap` lists the cards.

<br/>

## By hand

1. **Add one line** to `application/config/routing/web.php`, after `Auth::authentication(...)`:

   ```php
   Route::snap();
   ```

2. **Create its tables and a starter hints file.**

   ```bash
   php caligrafer.php snap install
   ```

   It creates the `caligrafy_snap_*` tables and `application/config/snap.php`, then prints what is ready. The tables
   also come with `php caligrafer.php platform install` and with every deploy.

3. **Open `/assistant`.** Everything else is optional. The `queue_work` job runs background tasks, the
   `snap_routines_due` job runs routines, and `ANTHROPIC_API_KEY` in `.env` gives the assistant its model. Without the
   key, the assistant answers from the cards' names.

<br/>

## <a name="routes"></a>What it declares

| Address | What it is |
|---|---|
| `GET /assistant` | Home (what needs you, insights, things to browse, shortcuts) and the task space; signed-in people only (`comeBack`) |
| `POST /assistant/ask` | what the person typed, said, attached or clicked (`snap_ask`, a `Route::action`) |
| `GET /assistant/noticed` | what the assistant noticed, and the person's routines (a settings page); signed-in people only |
| `GET /snap` | every card the person may use (a gallery); visitors see the public capabilities |
| `GET /snap/c/{capability}` | one card at its own address |
| `POST /snap/run` | a card sent (`snap_run`, a `Route::action`) |
| `POST /snap/call/{name}` | the `snap_*` capabilities the pages call, and only them, as the signed-in person |

A change only ever runs when the person clicks Confirm.

<br/>

## <a name="options"></a>Options

| Option | Default | What it does |
|---|---|---|
| `assistant` | `'/assistant'` | the path of the assistant and its pages |
| `cards` | `'/snap'` | the path of the cards and their routes |

```php
Route::snap(['assistant' => '/help', 'cards' => '/cards']);
```

<br/>

## Reference

+ [`Route::snap()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Route#route-snap)
+ [Snap in the API reference](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap):
  [`Snap\Cards`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap-Cards#snap-cards),
  [`Snap\Consent`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap#snap-consent),
  [`Snap\Setup`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap#snap-setup)

<br/>

## Common mistakes

+ **"Snap is almost ready" (503) on every Snap page.** The `caligrafy_snap_*` tables are missing. Run
  `php caligrafer.php snap install` or `platform install`. After an `update` to 2.23.0, run one of them locally.
+ **`Route::snap()` without `Auth::authentication(...)` or `Auth::accounts(...)` above it.** `/assistant` and `/assistant/noticed` are signed-in
  pages, so opening them stops with "'signedIn', 'level' and 'visitorsOnly' need Auth::authentication(...) or Auth::accounts(...) in web.php".
+ **Expecting `async: true` to change REST or MCP.** `#[Capability(..., async: true)]` changes only Snap, where the
  card runs in the background as a Track: Task card.

## Related pages

+ [Snap Cards and the assistant](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant)
+ [Background jobs](https://github.com/caligrafy/caligrafy-quill/wiki/Background-Jobs)
+ [Scheduled jobs](https://github.com/caligrafy/caligrafy-quill/wiki/Scheduled-Jobs)
+ [Release notes 2.23.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.23.0)
