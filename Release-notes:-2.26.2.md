Caligrafy Quill **2.26.2** is a fix release of [2.26.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.26.0).

+ **Two apps on one computer no longer sign each other out.** Browsers share cookies between the ports of a host, and
  every app named its session cookie `PHPSESSID`: with two apps on `localhost`, signing in to one replaced the other's
  session. Give each its own name in `.env`, for example `SESSION_NAME=shop_session`. Empty keeps `PHPSESSID`, so
  nothing changes for a project that does not set it (G173).
+ **`doctor` warns about settings that silently do nothing**: a `SESSION_NAME` PHP refuses, an old Universal
  Analytics id (`UA-`) in `GOOGLE_ANALYTICS_ID`, and a `GOOGLE_ANALYTICS_ID` set while `APP_ENV` is not `production`,
  where the Google tag is never printed (G174).
+ **Apps on the marketplace give their visitors 15-minute trials** on Caligrafy Cloud, the app's own users included;
  its owner, its maker, its buyers and the administrators are never limited. Think about it before offering an app
  people already use ([Selling your app](https://github.com/caligrafy/caligrafy-quill/wiki/Putting-it-Online#marketplace), G172).
+ The Claude Code plugin is 1.38.2.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing else to change. To run two apps side by side on your computer, give each its own `SESSION_NAME`.
