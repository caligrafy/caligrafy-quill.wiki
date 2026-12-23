# Caligrafy Quill 2.40.3

A fix release of [2.40.0](Release-notes:-2.40.0).

## Every visitor has their own address again, also behind a proxy

Caligrafy Cloud, Coolify and most hosts put a proxy in front of the app. The app then saw every request come from the
proxy, so every visitor had the same address. Any limit counted per address treated all of them as one person: a game
that allows a number of seats or new rounds per address in a few minutes stopped everyone at once, and the count of
failed sign-ins was shared by the whole site.

The production image now asks Apache to take the visitor's address from the header the proxy adds, and only when the
connection comes from a private network, where the proxy runs. A visitor who reaches the app directly cannot choose
their address that way. `REMOTE_ADDR`, `$context->ip` and `AuthRoutes::ip()` are the visitor's address again, and no
code changes (gotcha G204).

## How to update

```bash
php caligrafer.php update 2.40.3
```

Then deploy the app again. A project whose `Dockerfile` was changed by hand gets `Dockerfile.caligrafy-new` next to it:
add `remoteip` to its `a2enmod` line and copy the two lines that install `docker/production/remoteip.conf`.

The full list is in the [CHANGELOG](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
