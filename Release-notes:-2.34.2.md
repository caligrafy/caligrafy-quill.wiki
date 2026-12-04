Caligrafy Quill **2.34.2** is a documentation release of [2.34.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.34.0). No code of the framework changes, so updating is safe for every 2.34 project.

### The documentation teaches

The README, this wiki, caligrafy.com and Caligrafy Cloud have been rewritten in one voice. The pages now explain each idea in whole sentences before they show how to use it, and they no longer chain ideas with colons and dashes.

Each introduction also makes one point clear. Caligrafy Quill is a framework that bridges the server and the client. You write your tables, models and capabilities in PHP on the server. Caligrafy then carries each capability to the client side, so Pug pages, JavaScript and Vue code, iOS and Android apps, a REST API and AI agents all call the same feature under the same rules. Claude Code and Caligrafy Cloud are ways to build with the framework and to host what you build. They are not the framework itself.

Contributors will find this voice described in [CONTRIBUTING.md](https://github.com/caligrafy/caligrafy-quill/blob/master/CONTRIBUTING.md), in the section "Writing the documentation".

### Two payment details, now documented

`Payment::createCheckout()` merges `$payment_intent_data` at the top level of the Checkout Session. You can therefore pass `line_items` to show several lines, such as a bill and a tip, or `payment_intent_data` to set the fee and the receipt email of the payment. `Payment::chargeSavedCard()` merges `$transfer` into the PaymentIntent, so it can carry `receipt_email` as well as the Stripe Connect fields. The [API reference](https://github.com/caligrafy/caligrafy-quill/wiki/API-Payment) says so.

### A new gotcha for Pug views

In a Pug view, an arrow function such as `fn ($x) => $x` works only on a `-` code line. In `p= ...`, in an attribute or in `#{...}`, it stops the page with a misleading error, `unexpected token "isset"`. Compute the value on a code line first, or write `function ($x) { return $x; }`. The [Views page](https://github.com/caligrafy/caligrafy-quill/wiki/7.-Views) lists it with the other Pug pitfalls (gotcha G192).

### How to update

```bash
php caligrafer.php update
```

Claude Code plugin **1.46.2**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
