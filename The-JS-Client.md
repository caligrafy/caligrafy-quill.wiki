The **JS client** is how JavaScript code reaches the capabilities you wrote in PHP. It is one ES module, with no
dependency, that `php caligrafer.php client` writes from your capabilities. It holds one async function per capability
(`create_book` becomes `createBook`), plus `call()`, `capabilities()`, `configure()` and `CapabilityError`. Vue apps, the
Vite SPA and Node scripts call the capabilities through it. In a page of the application it uses the session, and
anywhere else a token. It talks to `Route::capabilities()`. Since 2.1.0.

<br/>

## With Claude

```text
/caligrafy-quill:new-capability create_book books:write: add a book from the Bookshelf Vue app
```

Claude adds `Route::capabilities('/capabilities')` to `web.php`, runs `php caligrafer.php client` and calls `createBook`
from the app.

**Check** these points before you say OK:
+ every call of the app goes through a function of `capabilities.js`, with no `axios`, `fetch` or `Authorization` header
  written by hand for capabilities;
+ `capabilities.js` was generated again after the last capability change.

<br/>

## By hand

1. **The route.** Add it to `application/config/routing/web.php`, before `Route::run();`.
    ```php
    Route::capabilities('/capabilities');   // GET lists, POST /capabilities/{name} calls: the JS client uses it
    ```
2. **Generate the client.**
    ```bash
    docker compose exec dev-box php caligrafer.php client public/js/capabilities.js
    ```
    ```text
     public/js/capabilities.js written: 17 capabilities, calls /capabilities (Route::capabilities('/capabilities') in web.php)
     import { createBook, CapabilityError } from './capabilities.js'
    ```
    For a Vite SPA, write it in `public/<app>/src/capabilities.js`. For another prefix, run
    `php caligrafer.php client --prefix /api/capabilities` for `Route::capabilities('/api/capabilities')`.
3. **Use it in a Vue app.**
    ```js
    import { createBook, listBooks, CapabilityError } from './capabilities.js'

    try {
      const book = await createBook({ title: this.title, published_year: this.year, author_id: this.authorId })
      this.books = (await listBooks({ author_id: book.author_id })).data
    } catch (e) {
      if (e instanceof CapabilityError && e.code === 'invalid') this.errors = e.fields   // { published_year: '...' }
      else throw e
    }
    ```
    A Vue app loaded as a library imports it from the page with
    `this.api = await import(env.home + 'public/js/capabilities.js')`, then

    `this.api.configure({ baseUrl: env.home.replace(/\/$/, '') })`.
4. **From Node**, use a personal access token.
    ```js
    import { configure, listBooks } from './capabilities.mjs'

    configure({ baseUrl: 'http://localhost:8080', token: process.env.CALIGRAFY_TOKEN })
    const page = await listBooks({ page: 1 })
    ```
5. Run `client` again after you add or change a capability.

<br/>

## <a name="api"></a>What the module exports

| Export | What it does |
| --- | --- |
| one function per capability, `createBook(input = {})` | calls it and returns its result (the `data` of the answer) |
| `call(name, input = {})` | calls any capability by name with `POST <prefix>/<name>` |
| `capabilities()` | lists what the caller may call, with the input schemas, from `GET <prefix>` |
| `configure({ baseUrl, token, prefix, credentials })` | sets the application root (default this origin), a personal access token, the prefix and the `fetch` credentials (default `same-origin`) |
| `CapabilityError` | is thrown by a refused call, with `status`, `code` (`invalid`, `forbidden`...), `message` and `fields`. Since 2.28.1 a successful answer that is not JSON (often a PHP warning printed before it while you develop) throws `code` `not_json`, with the start of that text in `message` |

Each function carries a comment written from the capability. It gives the description, the flag (`read-only`,
`destructive` or `writes`), who may call it (`public`, the scope, or `signed in`) and the inputs, typed from the schema
(`number`, `boolean` or `string`, with `?` on optional ones).

**In a page of the application** the client uses the session. It sends the cookie, and the CSRF token it reads once from
`GET <prefix>` goes as `X-CSRF-Token` on every call that is not a `GET`. No key is ever in the bundle. **Elsewhere** (Node,
another origin) `configure({ token })` sends `Authorization: Bearer <token>` instead.

**A capability declared `human: true`** (2.36.0) checks a visitor's call for a person. Called from a page of the
application, it must receive the form's own fields with its inputs. These are `_human` and `cq_website`, which
`=human()` prints in the form, and `cf-turnstile-response` when Turnstile is set up. Send the whole form, as in
`createContact(Object.fromEntries(new FormData(form)))`, and the capability gets its inputs without those fields. A
signed-in person is not asked. A Vite SPA or a phone app has no page with `=human()`, so a visitor's call from it is
refused with the message "We could not check that a person sent this form".

The module leaves out [web-only capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/Web-Only-Capabilities)
and Snap's own capabilities (`snap_*`).

Reference: [`Client::generate()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Interfaces#client-generate),
[`Route::capabilities()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Route#route-capabilities).

<br/>

## Common mistakes

+ **Forgetting `php caligrafer.php client` after a change** leaves the Vue app calling the old functions.
+ **A page of your own layout importing the client without the import map** breaks after `client` writes a new `capabilities.js`. A browser that kept the old one stops the page's script with "does not provide an export named ...". Caligrafy's layouts print `!= importmap()` (2.33.0), so add it to the head of a layout of your own. Client app pages made with `php caligrafer.php app` print it too since 2.36.2, because their `scripts/main.js` imports `capabilities.js`. An app made earlier adds `<?php echo importmap(); ?>` to its `index.php`, right after its `<title>`.
+ **A write over the session without `X-CSRF-Token`** (G54) gets a 403. The client sends the token, and hand-written calls must send it too.
+ **A token or a key in a page or a Vue bundle** is a leak. Browser code uses the session, and tokens are for programs.
+ **The legacy API key in a client page** (G27, G50) is exposed while `LEGACY_API_KEY` is on, because client pages get
  the key. Call capabilities with the JS client and set `LEGACY_API_KEY=false`.


<br/>

## Related pages

+ [Vue: requests and capabilities](https://github.com/caligrafy/caligrafy-quill/wiki/9.7.3-Requests#capabilities)
+ [REST API](https://github.com/caligrafy/caligrafy-quill/wiki/REST-API) · [Personal access tokens](https://github.com/caligrafy/caligrafy-quill/wiki/Personal-Access-Tokens)
+ [Caligrafer: `client`](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer#client)
