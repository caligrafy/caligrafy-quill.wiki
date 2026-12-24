Caligrafy Quill **2.41.0** gives an app one sign-in across its subdomains.

### Why this matters

Caligrafy Quill is the open-source framework that bridges the server and the client. Some apps live at more than one
address: a main site and a shop, or a site for everyone and a section of its own on a subdomain. They share one
database and one set of accounts, yet the browser kept a separate sign-in for each address, so people signed in twice.

### One setting

In the settings of the address that uses the subdomains, name the domain and give the session cookie a new name.

```
SESSION_DOMAIN=example.com
SESSION_NAME=shop_session
```

Signing in at `example.com` now also signs in at `shop.example.com`, and signing out leaves both. The new name signs
everyone out once, and it keeps an old cookie of one host from getting in the way (gotcha G206).

The setting is used only when the address of the request is that domain or one of its subdomains. A copy of the same
app on your computer (`localhost`) or on Caligrafy Cloud (`<app>.caligrafy.com`) keeps a sign-in of its own, so the code
and the settings file can be the same everywhere. `php caligrafer.php doctor` warns when the value is not a domain name.

### How to update

`php caligrafer.php update`, then redeploy. Nothing in a project has to change.
