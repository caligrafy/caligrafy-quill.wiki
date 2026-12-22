Caligrafy Quill **2.38.2** is a fix release of [2.38.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.38.0). Its plugin and documentation now describe free access on the marketplace.

### Free access to an app on the marketplace

Once an app is published on caligrafy.com, people who open it get a 15-minute trial, and that includes the people who already use it. You can now give anyone you choose free access instead. Open the app's page under **Listings** on caligrafy.com and use **Free access**: type their email and, if you like, the last day of their access. They get an email with a link to the app, and they use it with no time limit until that day or until you remove them. Someone who has no account yet gets access as soon as they sign up with that email.

Free access covers using the app online. Its prompt, its code and a copy managed for them stay paid.

The plugin (gotcha G172 and the marketplace skill) and the pages [Putting it online](https://github.com/caligrafy/caligrafy-quill/wiki/Putting-it-Online) and [Deploying to Caligrafy Cloud](https://github.com/caligrafy/caligrafy-quill/wiki/Deploying-to-Caligrafy-Cloud) now say so, so Claude points you to it when you offer an app that people already use.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.50.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
