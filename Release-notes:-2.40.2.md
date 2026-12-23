# Caligrafy Quill 2.40.2

A fix release of [2.40.0](Release-notes:-2.40.0).

## A trial that ends while an app is open says so

Caligrafy Cloud lets people try an app of its marketplace for 15 minutes. Its gate sees every request, and when a trial
ended while a page was open, a game for example, the page's calls were refused without a word: the game simply
stopped, and its host could no longer start a new round.

Every page that Caligrafy renders now starts with a small script. When a call of the page is refused with a `401` that
carries the header `X-Caligrafy-Location`, the page goes to that address. Caligrafy Cloud names its own trial page,
which renews the pass of an owner, a maker or a buyer, and shows everyone else the app's page on caligrafy.com with its
Buy panel open. A `401` without that header is left to the page, as before (gotcha G203).

Caligrafy Cloud changed with this release too. Someone signed in on caligrafy.com whose session on Caligrafy Cloud had
ended was counted as a visitor, so an owner could get a 15-minute trial of their own app. **Try the app** now asks them to
sign in again first, and a sign-in on caligrafy.com and Caligrafy Cloud lasts 7 days without a visit.

## How to update

```bash
php caligrafer.php update 2.40.2
```

Then deploy the app again. An app on the marketplace needs this release for its pages to say when a trial ends.

The full list is in the [CHANGELOG](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
