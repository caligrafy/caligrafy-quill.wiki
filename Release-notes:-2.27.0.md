Caligrafy Quill **2.27.0** gives every project its own **iOS and Android app**. It shares the project's capabilities,
accounts and notifications, and goes to the App Store and Google Play.

+ **`php caligrafer.php mobile <name>`** creates `public/<name>`: a Vue app that Capacitor 8 turns into an Xcode and an
  Android Studio project, in Caligrafy's look (and your design style), working offline. `npm run dev` runs it in a
  browser, `npm run ios` and `npm run android` on a simulator or a phone.
+ **`Route::mobile(['scheme' => '<app id>'])`**: people sign in to the app through your site's own sign-in page.
  The app opens it in the phone's browser, the person allows the device, and the app receives a personal access
  token of that person (PKCE: a one-time code, useless to anyone else). The app then calls your capabilities with that
  token, under the same rules as your pages, REST and AI agents. Signing out revokes it.
+ **Notifications on phones**: `Notify::user()` now reaches iPhones and iPads (Apple Push Notification service) and
  Android phones (Firebase Cloud Messaging) as well as browsers and email, with no new dependency. The app turns them on
  with `enablePush()`.
+ **Store builds**: each app gets fastlane lanes and a GitHub workflow. iOS goes to TestFlight, signed by Xcode with an
  App Store Connect API key (no certificate to keep), and Android to Google Play's internal testing track.
+ **With Claude Code** (plugin 1.39.0): `/caligrafy-quill:mobile` builds the app, checks it in a browser and a
  simulator, sets up notifications, and walks you through the Apple and Google accounts, keys and secrets.
  `/caligrafy-quill:ship` sends the store builds.

Read [Phone and tablet apps](https://github.com/caligrafy/caligrafy-quill/wiki/9.9.7-Phone-and-Tablet-Apps).

## How to update

```bash
php caligrafer.php update
php caligrafer.php platform install
```

The second command creates the two new tables locally; online, the deploy step creates them. Nothing changes for a
project without `Route::mobile`.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
