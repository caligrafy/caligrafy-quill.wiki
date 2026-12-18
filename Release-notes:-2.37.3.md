Caligrafy Quill **2.37.3** is a fix release of [2.37.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.37.0). The framework does not change. What changes is how Caligrafy describes itself, in the documentation and in the Claude Code plugin that every project carries.

### Caligrafy in plain words

Caligrafy is an AI-native framework that turns your idea into a real app for the web, phones and tablets, with code that is easy to learn, change and write yourself. You describe the app in your own words, approve the plan, and AI working with Caligrafy builds the complete app and puts it online. The code it writes stays plain and readable, so you can open it, change it, or write a whole app yourself without AI.

The README, the wiki, caligrafy.com, the course and the plugin now open with this message. They say who Caligrafy is for, whether you are new to coding, an entrepreneur or a developer, and why it helps, before they explain how it works.

### A smaller model builds with Caligrafy too

The agent eval ran a third round on Haiku 5.5, a smaller and cheaper model. All 5 runs with the plugin built the whole lending library and passed every check, against 4 of 5 without it, and the plugin's runs cost 14% less. The [agent eval](https://github.com/caligrafy/caligrafy-quill/blob/master/qa/agent-eval/README.md) has every number.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.49.3**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
