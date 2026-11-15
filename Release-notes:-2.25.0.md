Caligrafy Quill **2.25.0** gives Snap cards **card views**: each card that shows data looks like your app, at the size
of a card, instead of a page squeezed into it.

+ **Card views.** `application/views/snap/<capability>.pug` is a small Pug view made for the card, in your app's own
  markup and classes, rendered by the server inside the card. It keeps what the card needs (a list's rows, a record's
  header and summary) and leaves the page's title, tabs, filters and forms on the page; the card's own actions follow it.
  A link with `data-snap-open` opens another card in the conversation.
+ **Claude writes them.** `/caligrafy-quill:assistant` reads your pages and the scripts that draw them and writes a
  card view for each main list and record, with your classes only.
+ **They stay in step.** Each card view names the page it came from and that page's fingerprint:
  `php caligrafer.php snap views` and `doctor` say when a page changed and its card view should be written again.
+ **Never a whole page.** Without a card view, a card shows the part of a page marked `data-snap`, else a card designed
  from its data. The hint `card` gives a capability another card view (a search shows the catalog's rows) or none.
+ A card is named by its record's own name or code before the people around it. The Claude Code plugin is 1.37.0.

See [how a card looks](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant#looks) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Then give your main cards card views: `/caligrafy-quill:assistant` in Claude Code writes them in
`application/views/snap/`, and `php caligrafer.php snap views` lists them. Until then, cards that showed a page on 2.24
are designed from their data.
