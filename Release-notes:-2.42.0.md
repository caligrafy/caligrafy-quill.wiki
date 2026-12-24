# Caligrafy Quill 2.42.0

## Every layout can be installed

A browser offers to install a site, and an iPhone adds it to the Home Screen as an app, only from a page that links its
web app manifest. Caligrafy's own layouts always did. A layout written for one app, such as a game's own page, often did
not, and nothing said so: its pages had no install icon, and on an iPhone its alerts could never be turned on.

The link now comes from one helper, `!= manifest_link()`, which prints it once per page. The shared module of the social
card, `../default/modules/metadata`, prints it too, so a layout of your own that includes it is ready with nothing more.
`php caligrafer.php check` warns about a layout that has neither (gotcha G208).

## Alerts on an iPhone, step by step

Apple lets a website send alerts only once it is on the Home Screen. `Notify.enable()` used to answer `install-needed`
and leave the rest to the page. It now shows the three steps itself: tap Share, choose Add to Home Screen, then open the
app from its new icon and turn alerts on again. `Notify.guide()` opens the same steps from anywhere, with your own words
if you want them, and `Notify.enable({ guide: false })` keeps a page's own message.

## How to update

```bash
php caligrafer.php update 2.42.0
```

Then run `php caligrafer.php check`. A `manifest-missing` warning names a layout to fix: add `!= manifest_link()` to its
head. A page that showed its own message for `install-needed`, or disabled its alerts button then, can let the new steps
show instead. Deploy the app again.
