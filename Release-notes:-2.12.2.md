Caligrafy Quill **2.12.2** is a fix release of [2.12.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.12.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#2122---2026-11-01):

### Added
- For contributors to the framework: the Claude Code skill `caligrafy-contributor`
  (`.claude/skills/caligrafy-contributor/SKILL.md`) carries every framework change to the plugin, the README, the wiki,
  the version, the changelog, QA and the release, then asks whether to review the course and whether to update and
  deploy caligrafy.com and Caligrafy Cloud.

### Fixed
- Contributor files stay out of projects: release archives leave out the skill and `.gitattributes`
  (`export-ignore`), `php caligrafer.php update` never adds them, and `php caligrafer.php initialize` deletes the
  skill from a clone.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
