Caligrafy Quill **2.29.0** lets an app pay the people it works with through Stripe Connect: a transfer sends money
from the platform's Stripe balance to a connected account, such as a monthly commission share.

+ **`createTransfer()`**: the amount in the smallest currency unit (`1250` is 12.50), the connected account
  (`acct_...`), your own metadata, a transfer group and a description.
+ **Safe to run again**: give each transfer an idempotency key made of the run and the account
  (`'commission-2026-11-' . $id`); a retry returns the first transfer instead of paying twice.
+ **`retrieveTransfer()`** reads a transfer back, **`reverseTransfer()`** takes all or part of it back.
+ **Plugin 1.41.0**: the API reference and the page
  [Stripe & Cryptocurrency Payment](https://github.com/caligrafy/caligrafy-quill/wiki/9.2-Stripe-&-Cryptocurrency-Payment).

```php
$result = (new Caligrafy\Payment())->createTransfer(1250, 'usd', 'acct_...', array('month' => '2026-11'),
    'commission-2026-11', 'November commission', 'commission-2026-11-42');
```

## How to update

```bash
php caligrafer.php update
```

Nothing changes for an app that does not call the new methods. Transfers need the Stripe SDK
(`php caligrafer.php add payments`).

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
