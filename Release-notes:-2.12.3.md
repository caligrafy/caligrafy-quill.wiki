Caligrafy Quill **2.12.3** is a fix release of [2.12.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.12.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2123---2026-11-01):

### Fixed
- `php caligrafer.php cloud account` and `cloud apps` show an unlimited Caligrafy Cloud account as such: "unlimited (no
  credits needed...)" instead of a credit count, and "(no end)" instead of the time left of its apps, which Caligrafy
  Cloud never pauses (`no_end` and `unlimited` in its answers).

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
