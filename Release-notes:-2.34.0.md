Caligrafy Quill **2.34.0** lets a customer save a card once and be charged later in one tap.

`Caligrafy\Payment` took payments only while the customer was on a Stripe page. A marketplace that charges after the
fact (a meal approved once it is eaten, a renewal) needs the card kept by Stripe and charged without the customer
there. It now has saved cards:

```php
$payment = new Caligrafy\Payment();
$customer = $payment->createCustomer($email, $name, array('user_id' => (string) $userId))['data']->id;
// Stripe's page in setup mode: the card is saved, nothing is charged
$page = $payment->createSetupCheckout($customer, $home . 'card/saved?session={CHECKOUT_SESSION_ID}', $home . 'profile', 'usd', null, array(), array('card'));
// back from it: the card and its label ("Visa •••• 4242")
$card = $payment->savedCard($_GET['session']);
// later: charge it, with a marketplace's fee and the seller's share
$paid = $payment->chargeSavedCard(5600, 'usd', $customer, $card['data']['payment_method'], array('order' => '42'), 'Dinner',
    array('application_fee_amount' => 560, 'transfer_data' => array('destination' => 'acct_...')), 'order-42');
```

+ When the bank wants the cardholder to confirm a charge (3-D Secure), `chargeSavedCard()` answers
  `'requires_action' => true`: take that payment on a page with them (`createCheckout()`). A decline gives Stripe's
  `'code'`.
+ An idempotency key per order (and amount) means a double tap or a retry never charges twice.
+ `removeSavedCard()` detaches a card from its customer.
+ `new Payment($client)` takes a stand-in for Stripe's client, so a project's tests run without Stripe.
+ Current Stripe API versions refuse `payment_method_types` on Checkout: `createSetupCheckout()` sends
  `allowed_payment_method_types` (gotcha G191).

```bash
php caligrafer.php update
```

Claude Code plugin **1.46.0**.

See the [payments page](https://github.com/caligrafy/caligrafy-quill/wiki/9.2-Stripe-&-Cryptocurrency-Payment) and the
[changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
