# Caligrafy Quill 2.41.1

A fix release of [2.41.0](Release-notes:-2.41.0).

## Emails arrive as they were written

Pages and templates are UTF-8, but the mailer sent every email in an older encoding, the one PHPMailer picks when
nobody says otherwise. Mail apps then showed a curly apostrophe as `â€™` ("Karimâ€™s table"), and broke accents and
Arabic, in the subject and in the body. It touched every email an app sends: notifications, sign-up and password
emails, and anything sent with `sendMail()`. Emails are now UTF-8, so every character arrives as written (gotcha G207).

A browser hides the problem: open the HTML of an email in it and it looks right, because the page names its own
encoding. A mail app reads the message's header instead, so check an email by sending it to yourself.

## The button of an email, in either shape

`Notify::html()` draws an email in the app's look, with a button. It read the button as `[label, url]`, so an app that
wrote `['label' => 'Open the table', 'url' => $url]` got a colored button with no words and a blank "Or open this
address" line. Both shapes now work, and an empty label or address draws no button at all (gotcha G207).

## How to update

```bash
php caligrafer.php update 2.41.1
```

Then deploy the app again. Nothing else changes in the code.
