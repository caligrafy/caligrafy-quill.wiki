![Caligrafy: Describe it. Approve it. Ship it.](https://github.com/caligrafy/caligrafy-quill/blob/master/public/images/resources/describe-approve-ship-banner.png)

Caligrafy Quill **2.16.4** is a release of [2.16.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.16.0).

<br/>

## Going live with Stripe

+ With `APP_ENV=production`, payments use the live keys. Stripe keeps one list of webhook endpoints per mode, each
  with its own signing secret: an app that added a webhook creates it again in live mode with the live secret, and
  disables the test-mode one left on the production address. Otherwise Stripe's test events fail with `400` and Stripe
  emails about them. See [Going live](https://github.com/caligrafy/caligrafy-quill/wiki/9.2-Stripe-&-Cryptocurrency-Payment#going-live).
+ The framework's own checkout methods use no webhook: nothing changes for them.

The Claude Code plugin (1.28.4) knows it (gotcha G115), and `/caligrafy-quill:deploy` checks the payment keys and
webhooks before going live.

<br/>

## Updating a project

```bash
php caligrafer.php update
```

No template changes: nothing to merge. When the update ran in Docker, run `php caligrafer.php plugin` on your computer
in the project's folder, then restart `claude` there.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md) for every change.

<br/><br/>
>[Back to the documentation](https://github.com/caligrafy/caligrafy-quill/wiki)
