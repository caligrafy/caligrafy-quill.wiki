Caligrafy Quill **2.12.4** is a fix release of [2.12.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.12.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2124---2026-11-01):

### Fixed
- The top bar of the masters (`site.pug`, and `layout.pug` under `layoutblocks.pug`) showed Sign in and Create account
  to a signed-in person on every page whose controller did not pass `$authorized` (the payment page, for example). It
  now asks the session (`$authorized || authorized()`).

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code): `upgrade` replaces the masters you did not change, and writes the new version next to the ones you did.
