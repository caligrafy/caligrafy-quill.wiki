# Caligrafy Quill 2.40.4

A fix release of [2.40.0](Release-notes:-2.40.0).

## No more empty files from the response cache

The production image keeps the answers the app marks public in memory, so the next visitors get them without running
PHP. It also kept, by accident, the files Apache serves itself: stylesheets, scripts and images. Their copy lived for a
time Apache guessed from the file's date, and once it was stale, the next visit checked it again. That check answered
"not modified", and the cache stored an empty file in its place. Every visitor then got an empty stylesheet or script
until the copy expired again, which looked like a page that lost its style at random, more often right after a deploy.

The cache now keeps only the app's own answers, as it was always meant to. Files come straight from disk, which is as
fast, and a request for part of an answer never stores one (gotcha G205). The QA suite has a test for it,
`qa/tests/cache_tests.sh`, which runs the production image and asks for a file in every way a browser does, across
several expiries.

## Joining a game is free on Caligrafy Cloud

On the marketplace, an app is tried for 15 minutes. That limit is for hosting: the players' pages of a game, `/join`,
`/play` and `/results` with or without a code after them, now open for everyone, with no trial and no account
(gotcha G172).

## How to update

```bash
php caligrafer.php update 2.40.4
```

Then deploy the app again. Nothing else changes in the code.

The full list is in the [CHANGELOG](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
