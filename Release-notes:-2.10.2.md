Caligrafy Quill **2.10.2** is a fix release of [2.10.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.10.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2102---2026-11-01):

### Fixed
- A new project opened in Claude Code before `quickstart` (the Quickstart with Claude: clone, `claude`, then
  `/caligrafy-quill:idea`) registers the shared `caligrafy` source from its folder. Once `quickstart` gives the project
  its own name, `php caligrafer.php plugin` (which `quickstart` runs) now removes that `caligrafy` registration when it
  points to this folder, so the next clone registers its own instead of loading this one's plugin.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
