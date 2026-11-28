Caligrafy Quill **2.34.1** is a fix release of [2.34.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.34.0).

+ `Payment::createCheckout()` with `$paymentType` (a page offering cards only, `array('card')`) failed on current Stripe
  API versions, which refuse `payment_method_types` on Checkout. It is now sent as `allowed_payment_method_types`, like
  `createSetupCheckout()`. Without `$paymentType` nothing changes: the methods come from your Stripe dashboard (gotcha G191).

```bash
php caligrafer.php update
```

Claude Code plugin **1.46.1**.

See the [payments page](https://github.com/caligrafy/caligrafy-quill/wiki/9.2-Stripe-&-Cryptocurrency-Payment) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
