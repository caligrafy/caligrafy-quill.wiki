Caligrafy Quill **2.35.0** teaches `doctor` to check your libraries for security advisories.

### Why this matters

A Caligrafy project is made of the framework and of the libraries in its `composer.lock`. Some of those libraries come with the framework, such as PHPMailer for email and Phug for Pug views. Others are ones your project added itself when it turned on a feature, such as web push with `php caligrafer.php add push`, payments, an AI SDK or passkeys.

`php caligrafer.php update` moves the framework forward, and it runs `composer update` for the packages whose requirement the release changes. A library your project added itself is not part of the release, so the update leaves it at the version in your `composer.lock`. When that library receives a security fix, nothing in the update tells you about it.

This happened in December 2026. Projects that use web push locked older versions of `web-token/jwt-library` and `spomky-labs/pki-framework`, which had 25 published advisories between them, while the framework itself was clean.

### The `packages` check

`php caligrafer.php doctor` now has a `packages` check. It runs `composer audit` on your `composer.lock` and asks Packagist which versions have known advisories.

```bash
php caligrafer.php doctor --only packages
```

When every library is clean, the check says so.

```text
 Packages
  OK    Security advisories: none in composer.lock
```

When a library has an advisory, the check names it, counts its advisories and gives the command that updates it.

```text
 Packages
  WARN  Security advisories: 25 in spomky-labs/pki-framework (12), web-token/jwt-library (13)
        -> composer update spomky-labs/pki-framework web-token/jwt-library --with-dependencies, then commit composer.lock and deploy (composer audit lists each advisory)
```

Run that command, check the pages that use the library, commit `composer.lock` and deploy. `composer audit` shows the details of each advisory if you want to read them.

The check needs composer and a connection to Packagist. When composer is not installed or Packagist does not answer within 30 seconds, it reports `SKIP` and the rest of `doctor` carries on. The `project` check stays offline, so `doctor --only project` is as fast as before.

The Claude Code plugin runs this check too. The update, deploy and ship skills look at it before they call a project up to date or put it online, and gotcha G193 explains the behavior.

### How to update

```bash
php caligrafer.php update
php caligrafer.php doctor --only packages
```

The framework's own tests also move to PHPUnit 12.5.48.

Claude Code plugin **1.47.0**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
