Caligrafy Quill **2.12.1** is a fix release of [2.12.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.12.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2121---2026-11-01):

### Fixed
- The last pages outside Caligrafy's look:
  - `public/offline.html` (shown by the service worker when a page cannot load): the top bar with the Caligrafy mark,
    one message and a black action, still self-contained.
  - `modules/messaging.pug` and `modules/social.pug` (pages of the older masters): the message is an `.alert` /
    `.cq-alert` that `look.css` styles; the share links are plain links (they needed an icon font no page loads).
- The bot template (`php caligrafer.php app <name>` of type bot) no longer calls `__bots__/<app>/undefined`, which
  answered 500, when the address has no `?botSkillId=`: it says so at once.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
