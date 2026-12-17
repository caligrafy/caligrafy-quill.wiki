This page shows how to build a **sign-up page of your own**. The page is for visitors only. It asks for a username and
a password typed twice, asks the visitor to accept the terms, creates the account with the `register_user` capability
that the authentication module ships, and signs the person in at once. It takes one `Route::page`, one `Route::form` and
a Pug view, and no controller. It works since 2.20.0 (`same`, `accepted`, `signsIn`, `visitorsOnly`).

`/register` of [`Route::auth`](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#routeauth) already
asks for a username and a password and sends the person to `/login`. This page is for when you want more.

<br/>

## With Claude

```text
"A sign-up page at /join with the password typed twice and a terms box; it signs people in and sends them to /books"
```

Claude writes the two routes and the view below.

**Check**

+ `/join` sends someone already signed in to `/books`.
+ Two different passwords and an empty box come back with a message under each, and the username stays.
+ A right form lands on `/books`, signed in.
+ A form posted without the fields of `=human()` is refused, and no account is created.

<br/>

## By hand

Before you start, set up the authentication module (`Auth::authentication('User', 'users');` and `Route::auth(...)` in
`web.php`).

1. **The routes.** Add them in `application/config/routing/web.php`, after `Route::auth(...)`:
    ```php
    Route::page('/join', 'Bookshelf/join', ['visitorsOnly' => '/books']);
    Route::form('/join', 'register_user', [
        'visitorsOnly' => '/books',
        'same' => ['confirmpasscode' => ['passcode', 'The two passwords are not the same']],
        'accepted' => ['terms' => 'Accept the terms of use to create an account'],
        'signsIn' => 'id',
        'success' => '/books',
        'back' => '/join',
        'flash' => 'Welcome to the Bookshelf',
    ]);
    ```
   `register_user` answers the new account, and `'signsIn' => 'id'` signs in the person whose id is in that field (a new
   session id and a new CSRF token, as for `Route::auth`).

   This page creates accounts for anyone who visits it, so keep bots off it (2.36.0). A bot that posts the form creates
   accounts in bulk, and when sign-up sends a welcome email, it makes your app email strangers. Add `human: true` to the
   attribute of `register_user` in your copy, `application/services/Users/CaligrafyRegisterUser.php`:
    ```php
    #[Capability(
        name: 'register_user',
        description: 'Creates an account that can sign in, with permissions 0. Used by the sign-up page.',
        scope: 'users:write',
        public: true,
        human: true     // 2.36.0: only a person who sent the page /join
    )]
    ```
   The view prints `=human()` next to `=csrf()`, as below ([public forms and bots](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading#bots)).
2. **The view.** Write `application/views/Bookshelf/join.pug`:
    ```pug
    extends ../default/master/site

    block content
      main.cq-auth
        h1 Join the Bookshelf
        if flash('error')
          .cq-alert.cq-alert--error(role='alert')= flash('error')
        form(method='POST', action=$home . 'join')
          =csrf()
          =human()
          .cq-field
            label(for='username') Username
            input#username.form-control(type='text', name='username', value=old('username'), required)
            if errors('username')
              p.cq-field-error= errors('username')
          .cq-field
            label(for='passcode') Password
            input#passcode.form-control(type='password', name='passcode', required, autocomplete='new-password', maxlength='72')
            if errors('passcode')
              p.cq-field-error= errors('passcode')
          .cq-field
            label(for='confirmpasscode') The same password again
            input#confirmpasscode.form-control(type='password', name='confirmpasscode', required, autocomplete='new-password', maxlength='72')
            if errors('confirmpasscode')
              p.cq-field-error= errors('confirmpasscode')
          .cq-field
            label
              input(type='checkbox', name='terms', value='1')
              |  I accept the terms of use
            if errors('terms')
              p.cq-field-error= errors('terms')
          button.btn.btn-primary(type='submit') Join
    ```
3. **Try it.** Sign out and open `http://localhost:8080/join`. Send two different passwords and leave the box empty.
   The page comes back with "Some of the inputs are invalid", "The two passwords are not the same" under the second
   password and "Accept the terms of use to create an account" under the box, and the username is still there. Then
   fill the form in correctly. You land on `/books`, signed in, with "Welcome to the Bookshelf" (when `books.pug` shows
   `flash('success')`). If you open `/join` again, you are sent to `/books`.

<br/>

## <a name="reference"></a>Reference

| Option of `Route::form` | Here |
|---|---|
| `visitorsOnly` | people already signed in go to `/books`, and the capability does not run |
| `same` | `confirmpasscode` must equal `passcode`. It is checked before the capability, and its message is in `errors('confirmpasscode')` |
| `accepted` | the box `terms` must be ticked |
| `signsIn` | the field of the answer that holds the id of the person to sign in. `signsInWith` says how (`'password'` by default, for `AuthRoutes::signedInBy()`) |
| `success`, `back`, `flash` | where a good form and a refused one go, and the message |
| `human: true` on `register_user`, `=human()` in the form | only a person who opened `/join` can create an account. A refused visitor sees `Human::message()` in `flash('error')` |

The checks run in this order: `visitorsOnly`, then (JSON with the session) the CSRF header, then `same` and `accepted`,
then the capability. [Declarative routes: `Route::form`](https://github.com/caligrafy/caligrafy-quill/wiki/Declarative-Routes#form) lists all the options.

`register_user` accepts usernames of letters and digits (up to 100) and passwords of 8 to 72 characters, gives
`permissions` 0, and is refused over REST and MCP, so nobody can create accounts in bulk.

<br/>

## Common mistakes

+ **A username with a dot or an `@`** is refused, because `register_user` takes letters and digits (G75). For an email, see
  [How to sign in with an email](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Sign-In-with-an-Email).
+ **The messages are gone on the next page** (G129). They last one request, so `back` and `success` must be the pages
  that show them.
+ **Declaring `confirmpasscode` in `$rules`** is not needed. `same` reads it from what was sent, so declare it only if
  the capability needs it.
+ **A field `register_user`'s `$rules` do not list** never reaches it (G133).
+ **`human: true` without `=human()` in the view**, or the reverse. With the attribute and no `=human()`, every visitor is
  refused. With `=human()` and no attribute, bots still sign up.

<br/>

## Related pages

+ [Sign-in, users and tokens](https://github.com/caligrafy/caligrafy-quill/wiki/9.1-Authentication#signupform)
+ [Declarative routes](https://github.com/caligrafy/caligrafy-quill/wiki/Declarative-Routes#form)
+ [How to sign in with an email](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Sign-In-with-an-Email)
+ [API: Caligrafy\Form](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#form) · [Caligrafy\AuthRoutes](https://github.com/caligrafy/caligrafy-quill/wiki/API-AuthRoutes)
