Caligrafy Quill **2.10.1** is a fix release of [2.10.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.10.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2101---2026-11-01):

### Fixed
- Each project's Claude Code plugin source gets the project's own name (`Caligrafy\PluginSource`). Every project
  named it `caligrafy`, and Claude Code keeps one source per name for the whole computer: the first project opened
  won, every other project got that project's plugin (an older one, without the newer skills such as `design`), and
  none got any once that folder was deleted. `initialize` renames it to `caligrafy-<folder>-<4 hex>` in
  `.claude/settings.json` and `.claude-plugin/marketplace.json`; `update` does it for existing projects (and no longer
  compares those two files with the release's).

### Added
- `php caligrafer.php plugin`: gives the project's plugin source its own name, registers it with Claude Code
  (`claude plugin marketplace add`, replacing a registration from another folder) and installs the plugin for the
  project, when the `claude` command is on the computer. `.bin/caligrafer quickstart` does it after the quickstart,
  also for a project served by Docker (the container has no `claude`).
- `doctor` reports the plugin: a source still named `caligrafy`, or read from another folder, is a warning.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
