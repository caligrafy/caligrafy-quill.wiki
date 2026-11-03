![Caligrafy: Describe it. Approve it. Ship it.](https://github.com/caligrafy/caligrafy-quill/blob/master/public/images/resources/describe-approve-ship-banner.png)

Caligrafy Quill **2.16.2** is a release of [2.16.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.16.0).

<br/>

## A social card on every page

+ Every page built on `site.pug` shows the app's card when its address is shared on Facebook, LinkedIn, X, Slack or
  iMessage: its title, description and a 1200x630 image, set once with `metadata()` in
  `application/config/config.php`. Each page's card links to that page. See
  [Metadata and social cards](https://github.com/caligrafy/caligrafy-quill/wiki/9.3-Metadata-&-Social-Rich-Cards).
+ Fixed: the card had a type Facebook refuses (`og:product`), a 600x317 image and placeholder values, and only pages
  that passed `'metadata' => metadata()` showed it.

## The footer stays put

+ The footer of `site.pug` always starts one screen down: on a short page it waits just below the screen, on a long one
  it follows the content. It no longer moves up and down with the length of the page.

## Black icons

+ New apps start with Caligrafy's black logo as their browser tab, home screen and app icons. Replace them with your
  own, keeping the file names: pages link them with their modification time, so browsers fetch a new icon again.

The Claude Code plugin (1.28.2) knows all three (gotchas G112 and G113), and `/caligrafy-quill:idea` writes the card of
every new app.

<br/>

## Updating a project

```bash
php caligrafer.php update
```

A project that changed `site.pug` or `modules/metadata.pug` gets the new versions as `.caligrafy-new` files next to
its own: merge them (the `update` skill of the plugin does it). When the update ran in Docker, run
`php caligrafer.php plugin` on your computer in the project's folder, then restart `claude` there.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md) for every change.

<br/><br/>
>[Back to the documentation](https://github.com/caligrafy/caligrafy-quill/wiki)
