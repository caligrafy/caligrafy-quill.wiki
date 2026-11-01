Caligrafy Quill **2.9.1** is a fix release of [2.9.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.9.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#291---2026-11-01):

### Fixed
- `php caligrafer.php update` no longer adds the release's documents (`LICENSE`, `README.md`, `CHANGELOG.md`...) to a
  project that does not have them: a project's documents are its own, and the framework's `LICENSE` must not license
  it. They are still replaced when the project has an untouched copy.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
