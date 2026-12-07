Caligrafy Quill **2.34.3** is a security release of [2.34.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.34.0). Every project should update to it.

### PHPMailer 7.4 or later

Caligrafy sends email through PHPMailer, the library behind `Caligrafy\Mail` and every notification that goes out by email. On 2026-12-04 the PHPMailer project published eight security advisories against versions before 7.4.0. They include header injection through the `Priority` property, the DKIM settings and an attachment's MIME type, address injection with SMTPUTF8 when mail is not sent over SMTP, data that could be read in the clear after STARTTLS, and a regular expression in `html2text()` that a long message could slow to a crawl.

Caligrafy now requires `phpmailer/phpmailer` `^7.4` and locks version 7.5.0. `Caligrafy\Mail` sends over SMTP as before, so your code does not change. The framework's own tests also move to PHPUnit 12.5.47.

### How to update

```bash
php caligrafer.php update
```

The update raises the PHPMailer requirement in your project's `composer.json` and runs `composer update phpmailer/phpmailer` for you. Commit `composer.json` and `composer.lock` afterwards, then deploy. You can check that nothing else is affected with `composer audit`, which should report no advisories.

Claude Code plugin **1.46.3**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
