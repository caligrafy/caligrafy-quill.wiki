Caligrafy Quill **2.9.2** is a fix release of [2.9.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.9.0): nothing changes in how you use Caligrafy. Its [changelog entry](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md#292---2026-11-01):

### Fixed
- `.bin/caligrafer` passes the arguments of a command as typed. It passed only the first word after the command,
  lowercased, then `off` when no local server was running, so `.bin/caligrafer design use linear.app` selected a
  style named `off`, and `cloud deploy <name>`, `token create <name>`, `call`, `service` and the other commands with
  more than one argument lost theirs. `initialize` and `server` still get the word that says Docker serves the project.
- `initialize` no longer deletes a `.git` folder without being told: it asks in a terminal and keeps it otherwise;
  `initialize --yes` deletes it (`quickstart` passes it, after its own question). `.bin/caligrafer` never runs
  `initialize` on the way to another command any more: in a folder without `application/` it says to run
  `quickstart`. Before, any launcher command run in a clone of the framework initialized it and deleted its history.

Update a project with `php caligrafer.php update` (or `/caligrafy-quill:update` in Claude Code).
