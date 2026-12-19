Caligrafy Quill **2.38.0** can hand out your public pages from memory, in front of Apache. The feature is experimental and off by default. The Docker images now run PHP 8.6.

### Why this matters

Caligrafy Quill is the open-source framework that bridges the server and the client. On Apache, each request starts the framework, makes the page and forgets everything. That keeps visitors apart, and it also means that the same page is made again for every visitor. A home page or a catalog that is the same for everyone does not need it.

### Choose your pages

Add the async server once, then say how many seconds a public page may be shared.

```bash
php caligrafer.php add async
```

```php
Route::page('/books', 'Books/index', ['data' => ['books' => 'list_books'], 'cache' => 10]);
```

Set `ASYNC=on` in the settings of your server. Apache makes the page, and a small server in front of it hands the finished page to the next visitors. An answer from memory has the header `X-Caligrafy: kept`.

On our benchmark machine (2 CPUs, PHP 8.6), Caligrafy answers 6,419 HTML pages a second on Apache, and 151,377 with the page kept in memory. Nuxt answers 4,144, and 24,886 with its own page cache. [Why Caligrafy](https://github.com/caligrafy/caligrafy-quill/wiki/Why-Caligrafy) has every measure.

### One visitor never gets another's page

The server in front runs none of your code for these pages, so nothing in it can carry a value from one visitor to the next. It keeps a copy that it asked for itself, with no cookie, address, browser or language of any visitor. A visitor with a cookie or a token always goes to Apache, and so does every signed-in person. A new test sends thousands of different visitors at once and looks for anyone's value in someone else's answer, before every release.

Use `cache` only on pages that are the same for everyone. [Public pages from memory](https://github.com/caligrafy/caligrafy-quill/wiki/Performance-and-Deployment#fast) explains the rules and the limits.

### One setting to check if you already use `ASYNC=on`

Until 2.37, `ASYNC=on` also ran your capabilities in processes that stay in memory. It is now a choice of its own. Add `ASYNC_CAPABILITIES=on` to keep it. The async server needs Workerman 5.2.4 or later, and `composer require workerman/workerman:^5.2.4` updates an older one.

### PHP 8.6

The development server and the production image run PHP 8.6. The next `php caligrafer.php server start` builds the new development image, and your next deploy builds the new production image. Caligrafy still runs on PHP 8.3 or later, so nothing forces your own server to change.

If you keep your own `Dockerfile`, add the extension `mbstring` when you move it to `php:8.6-apache`. That image no longer includes it.

```dockerfile
RUN docker-php-ext-configure mbstring --disable-mbregex && docker-php-ext-install mbstring
```

PHP 8.6 also makes session cookies stricter. They are sent as `SameSite=Lax`, so a form on another website that posts to yours arrives without the visitor's session.

### Also fixed

- A page's product data no longer tells search engines of a rating of 0 from 1 review when you gave none. `update` changes the template in your project unless you edited it.
- The async server replaces its processes without cutting off the visitors they are serving, and passes uploads on unchanged whatever they contain.
- With `ASYNC=on`, redirects no longer carry Apache's internal port `:8080`.
- A process that stays running opens its database connection again when the database closed it.
- A shared copy of a page in several languages is kept once per language.
- An address such as `/books?uri=login`, or a form field named `uri`, no longer changes which page answers. `/2024.0` no longer answers for `/2024`.

### How to update

```bash
php caligrafer.php update
```

Nothing in your own code changes, and nothing is faster or different until you turn the feature on. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.50.0**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
