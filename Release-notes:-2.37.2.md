Caligrafy Quill **2.37.2** is a fix release of [2.37.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.37.0). The framework does not change. The Claude Code plugin and the instructions that coding agents read do.

### Skills that every agent reads the same way

The front matter of a skill is YAML, and a description with `: ` or ` #` in it reads differently from one parser to the next. Claude Code read them well, but other tools cut them short or skipped the skill. The descriptions that need it are now quoted, so Codex, Cursor, skills.sh and Anthropic's plugin directory read each skill in full.

### Caligrafy's skills outside a project

`npx skills add caligrafy/caligrafy-quill` installs the 14 Caligrafy skills for an agent outside a Caligrafy project. It offers each skill once, and the README names the command.

### Found by more agents

Context7 indexes the framework's reference, and Anthropic's Claude plugin directory reads a directory edition of the plugin. Every project still has the full plugin, with its reference pages and scripts, in its own `claude-plugin/` folder.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.49.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
