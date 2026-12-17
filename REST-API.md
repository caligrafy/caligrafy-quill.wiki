The **REST API** of a Caligrafy application is made of its capabilities, answered in JSON. One line maps a route to a
capability (`Route::capability`), or one line serves them all by name (`Route::capabilities`). Programs send a personal
access token, and the pages of the application send the session and its CSRF token. Since 2.1.0.

<br/>

## With Claude

```text
/caligrafy-quill:new-capability create_book books:write: add a book and return it; serve it as POST /api/books
```

Claude adds the `Route::capability` line to `web.php` and checks it with `curl` three times. It calls without a token,
with a token that lacks the scope, and with a good one.

**Check** before you say OK that the calls answer `401`, `403` and `201` as below.

<br/>

## By hand

1. **The routes.** In `application/config/routing/web.php`, before `Route::run();`:
    ```php
    // BOOKSHELF: REST
    Route::capability('GET', '/api/books', 'list_books');
    Route::capability('GET', '/api/books/{id}', 'get_book');
    Route::capability('POST', '/api/books', 'create_book');
    Route::capability('DELETE', '/api/books/{id}', 'delete_book');
    ```
    The method is `GET`, `POST`, `PUT` or `DELETE`. The route variables (`{id}`) become inputs.
2. **A token.** Create one for the program with `php caligrafer.php token create "Bookshelf agent" --scopes books:read,books:write`
   ([Personal access tokens](https://github.com/caligrafy/caligrafy-quill/wiki/Personal-Access-Tokens)).
3. **Call it.**
    ```bash
    curl -s http://localhost:8080/api/books/3
    # {"data":{"id":3,"title":"Kindred","published_year":1979,...}}            200: get_book is public

    curl -s -X POST -H "Content-Type: application/json" -H "Accept: application/json" -d '{"title": "Dune"}' http://localhost:8080/api/books
    # {"error":{"code":"unauthenticated","message":"Sign in or send a personal access token"}}   401

    curl -s -X POST -H "Content-Type: application/json" -H "Authorization: Bearer $TOKEN" \
         -d '{"title": "The Lathe of Heaven", "published_year": 1971, "author_id": 1}' http://localhost:8080/api/books
    # {"data":{"id":7,"title":"The Lathe of Heaven",...}}   201
    ```
    A `POST` with neither a token nor `Accept: application/json` is taken for a form and answers `403` `[ERROR 3000]`.

<br/>

## <a name="all"></a>Every capability by name with `Route::capabilities`

```php
Route::capabilities('/capabilities');   // GET lists, POST /capabilities/{name} calls, GET /capabilities/{name} reads
```

+ `GET /capabilities` answers what the caller may call, with the input schemas, and the session's CSRF token, as
  `{"data": [{"name", "description", "scope", "level", "readOnly", "destructive", "public", "input"}, ...], "csrf": "..."}`.
  Web-only capabilities are left out.
+ `POST /capabilities/get_book` with `{"id": 3}` calls `get_book`. The
  [JS client](https://github.com/caligrafy/caligrafy-quill/wiki/The-JS-Client) uses these two routes.
+ `GET /capabilities/list_books?page=2` calls a read-only capability with its inputs in the query string (2.26.0). A
  public one declared with `cache` can then be kept by shared caches. A `GET` of a capability that changes data answers
  `405` with "Changing data needs a POST".

<br/>

## <a name="reference"></a>Requests and responses

**Who calls.** `Context::fromRequest` looks first for `Authorization: Bearer cq_...` (a token), then for the legacy API
key, then for the session of a signed-in person. Anyone else is a visitor.

**Inputs.** The inputs come from the JSON body, the form fields, or the query string for `GET`. The route variables are
added next, and they win (`/api/books/3?id=9` is the book 3). `_token`, `_method` and `uri` are never inputs. Of the inputs, the capability keeps
only those of its `$rules`.

**Files.** A capability with a `file` input takes a multipart upload. The file is saved once the caller is allowed, and
deleted again when the call fails.

**CSRF.** A call that is made with the session cookie and is not read-only needs the session's CSRF token in an
`X-CSRF-Token` header (or `_token`). Without it, the answer is `403` "Missing or invalid CSRF token: send the X-CSRF-Token header". A token or the legacy key
is not a cookie, so it needs none.

**Responses.** Each answer has one of these statuses:

| Status | Body | When |
| --- | --- | --- |
| `200` | `{"data": ...}` | a success |
| `201` | `{"data": ...}` | a `POST` to a capability that is not read-only |
| `401` | `{"error": {"code": "unauthenticated", "message": ...}}`, and `WWW-Authenticate: Bearer` | nobody, or an unknown, revoked or expired token |
| `403` | `{"error": {"code": "forbidden", ...}}` | the scope or the level is missing, or the CSRF token |
| `404` | `{"error": {"code": "not_found", ...}}` | no such capability, or the thing does not exist |
| `409` | `{"error": {"code": "conflict", ...}}` | it clashes with the current state |
| `422` | `{"error": {"code": "invalid", "message": ..., "fields": {...}}}` | an input is wrong, a message per field |

The data is plain, so models become arrays of their columns. Every refusal is described in
[Refusing a call](https://github.com/caligrafy/caligrafy-quill/wiki/Refusing-a-Call-ServiceError).

Reference: [`Route::capability()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Route#route-capability),
[`Route::capabilities()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Route#route-capabilities),
[`Rest`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Interfaces#rest).

<br/>

## Common mistakes

+ **A write over the session without `X-CSRF-Token`** (G54) answers 403. Use the JS client, or send the `csrf` of `GET /capabilities`.
+ **A JSON call from a page without `Accept: application/json`** (G1) is taken for a form and fails CSRF with `[ERROR 3000]`.
+ **`register_user` over REST** (G81) is refused, because people sign up on the sign-up page.
+ **A closure route for JSON** (G51) such as `Route::post('/x', function () {...})` is not protected for JSON. Use a capability route.

<br/>

## Related pages

+ [The JS client](https://github.com/caligrafy/caligrafy-quill/wiki/The-JS-Client) · [Personal access tokens](https://github.com/caligrafy/caligrafy-quill/wiki/Personal-Access-Tokens)
+ [Services, capabilities and MCP, the REST section](https://github.com/caligrafy/caligrafy-quill/wiki/11.-Build-Once:-Services,-Capabilities-and-MCP#rest)
+ [Controller APIs](https://github.com/caligrafy/caligrafy-quill/wiki/9.-Helpers-,-Forms-&-REST-API#restapi) shows the older way
