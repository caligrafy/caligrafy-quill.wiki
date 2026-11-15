Caligrafy Quill **2.24.0** shows every Snap card the way your app shows its data: your own page when there is one,
else a card designed for the data in your design system. A card is no longer a list of fields.

+ **Your page, in the card.** When a capability is the first data of a `Route::page`, its card shows that page: your
  view, its design, its scripts and its data, without the site's frame, sized to its height. `get_book` with `id` 7
  shows `/books/7`. It works with any layout, pages drawn by JavaScript included.
+ **A part of it.** `data-snap="<capability>"` on an element of a view shows that part alone. Without a mark, a card
  that only reads shows the page without the forms that change things: they are the card's own actions.
+ **Designed on the spot.** A capability without a page gets a card designed for its data in your design system
  (`DESIGN_STYLE`, else Caligrafy's look): a hero, badges with a tone, numbers, details, text and tags for a record;
  rows with a line under the name, short facts and a badge for a list. With `ANTHROPIC_API_KEY`, Claude designs it once
  per shape of data; without a key, rules do.
+ **Your choice.** The hints `view` (a page, or `false`) and `design` (the fields, labels, formats and tones) decide
  for a capability. Pages made to create or change something (`/new`, `/edit`, `/bulk`...) are never used.
+ **The server prints the ports you really use.** `server start`, `server rebuild`, `quickstart` and `.bin/server`
  follow a `docker-compose.override.yml` that moves the ports (`Hostname: http://localhost:8170`), and
  `php caligrafer.php server start` and `stop` work when run by hand. `doctor` names the real phpMyAdmin port.
+ The Claude Code plugin is 1.36.0: the `assistant` skill marks the parts of your views and writes `view` and `design`
  hints where they help.

See [how a card looks](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant#looks) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change: the cards of your capabilities show your pages from now on. To show only part of a page, add
`data-snap="<capability>"` to that part of the view.
