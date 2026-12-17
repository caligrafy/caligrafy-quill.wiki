Caligrafy Quill **2.37.0** makes the framework easier for every coding agent to work in. A new command reads your code for the framework's rules, and Codex, Cursor, GitHub Copilot and Gemini now find the same instructions as Claude Code.

### `php caligrafer.php check`

Caligrafy has rules that keep an application safe and the same on every channel: only capabilities touch models, request data never goes into SQL, a public form that sends email checks that a person sent it. Until now a person or the `caligrafy-reviewer` agent had to remember them. `check` reads the project's own code and reports each place that breaks one, with the file, the line, the fix and the gotcha that explains it.

```bash
php caligrafer.php check
php caligrafer.php check --json
```

It never runs the code and never connects to the database, so it is safe anywhere, in CI too: it exits with `1` when it finds an error. `doctor` still checks how the project is set up, and `check` checks the code you wrote. The [Caligrafer](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer#check) page lists its rules.

Coding agents now run it after they write code. The Claude Code plugin's skills run it before their review, and the `caligrafy-reviewer` agent starts from its findings.

### Instructions for every coding agent

`AGENTS.md` and the Claude Code plugin were already the framework's instructions. A project now also has the files that other agents look for, written from them:

+ `.agents/skills/caligrafy-quill*/SKILL.md`, the Agent Skills that Codex, Cursor and GitHub Copilot read: the framework's knowledge and each procedure of the plugin (a new capability, a resource, an app, an update).
+ `.cursor/rules/caligrafy.mdc` for Cursor, `.github/copilot-instructions.md` for GitHub Copilot and `GEMINI.md` for Gemini CLI.

So an agent other than Claude Code follows the same rules and the same steps.

### What the framework says about itself

The package's description on Packagist now says what Caligrafy Quill is made for, with its home page, support links and keywords, and the README and `llms.txt` say when to choose it and how a coding agent works in it.

### How to update

```bash
php caligrafer.php update
php caligrafer.php check
```

`update` adds `.agents/skills`, `.cursor/rules/caligrafy.mdc` and `GEMINI.md` to your project. It adds `.github/copilot-instructions.md` only in the updates made from 2.37.0 on, so take that file once with `curl -fsSL https://raw.githubusercontent.com/caligrafy/caligrafy-quill/v2.37.0/.github/copilot-instructions.md -o .github/copilot-instructions.md`. Then run `check` and fix each error it reports. Its warnings, such as a query for each row of a loop, are worth fixing too.

For contributors, `qa/agent-eval` measures how well a coding agent builds a small application from a spec with no human help, so a change to the framework, the plugin or the agent files can be judged by its numbers.

Claude Code plugin **1.49.0**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
