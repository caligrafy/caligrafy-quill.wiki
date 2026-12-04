# Downloads with `Route::download`

`Route::download($route, $capability, $options)` answers a `GET` with the result of a **read-only** capability as a
file. The file can be a CSV, a JSON file, or one ZIP holding the files the capability lists. The capability itself
still returns plain data, so the same list also reaches REST, the JS client and agents. `Route::download` exists since
2.19.0, `columns` since 2.19.5 and ZIP since 2.22.0.

```php
Route::download('/authors.csv', 'list_authors', ['filename' => 'authors.csv']);
Route::download('/books.json', 'list_books', ['as' => 'json']);   // a page of list_books, ?page=2 for the next
Route::download('/photos.zip', 'list_photo_files', ['as' => 'zip', 'root' => 'public/uploads/photos']);
```

<br/>

## With Claude

```text
"Let people export the authors as CSV from a link on the authors page."
```

**Check** these points before you say OK:
+ The route names a read-only capability.
+ The export returns arrays with the columns it means to show. Models would carry every property.
+ A ZIP's `root` is the folder that holds the files, relative to the project.

[How to export a list as CSV](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Export-a-List-as-CSV) walks through a CSV export step by step.

<br/>

## <a name="options"></a>Options

| Option | Default | What it does |
|---|---|---|
| `as` | `'csv'` | `'csv'`, `'json'` (pretty-printed) or `'zip'` (the files the capability lists, 2.22.0). Anything else stops with an error when `web.php` runs |
| `root` | `'public/uploads'` | for `zip`, the folder of the project the files are read from. A file outside it is never sent. A `root` with `..` stops with an error when `web.php` runs |
| `columns` | the first row's keys | the header row and its order, written even when there is no row, such as `['title', 'year']` (2.19.5) |
| `filename` | `<capability>.<as>` | a name, or `function ($result, $input) { return 'books-' . date('Y-m-d') . '.csv'; }` |
| `bom` | `false` | `true` starts the CSV with a UTF-8 BOM (Excel) |
| `formulas` | `false` | `true` keeps cells that start with `=`, `+`, `-`, `@` as they are |
| `signIn` | `'/login'` | where a visitor goes when the capability needs someone |

<br/>

## <a name="inputs"></a>Inputs and refusals

+ The capability must be read-only, because opening a link must not change data.
+ It gets the query string and the route variables (`/books.csv?author_id=2`) as the person who opens the link. When
  both hold the same name, the route variable wins.
+ Refusals are those of `Route::page`. A visitor goes to sign in, `forbidden` is `403` and nothing found is `404`. An
  input to fix (`?author_id=abc`) answers `422` with the capability's error as JSON, as REST does. This is so since
  2.19.5, and before it answered `404`.
+ The answer carries `Cache-Control: private, no-store` and `X-Content-Type-Options: nosniff`.

<br/>

## <a name="csv"></a>CSV

+ The header row comes from `columns`, or else from the first row's keys. In that case an empty result is an empty file.
+ Values are quoted where needed (RFC 4180, lines end with CRLF), UTF-8.
+ A text cell that starts with `=`, `+`, `-`, `@` or a tab gets a `'` first, so a spreadsheet does not run it as a
  formula (`formulas` turns that off).
+ Arrays in a cell are written as JSON, booleans as `true` / `false`. A related row (`with('author')`) is one cell, in
  JSON.
+ Each row of the list is a line. A `paginate()` page exports that page only, so return `get()` to export every row. A
  single record gives one line.
+ **The columns are the keys of the first row.** A model carries every one of its properties, so
  `Book::query()->select('id', 'title')->get()` exports `id`, `title` and every other column of `Book`, empty. Return
  arrays for a narrow export, with `Database::table('books')->select('id', 'title')->get()` or
  `Book::query()->select('id', 'title')->arrays()->get()`.

<br/>

## <a name="zip"></a>Many files as one ZIP (2.22.0)

The capability lists the files, and `Route::download` puts them in one archive and sends it.

```php
#[Capability(name: 'list_photo_files', description: 'The files of the photos, oldest first', scope: 'photos:read', level: 1, readOnly: true)]
class ListPhotoFiles extends Service
{
    public function handle(array $input, Context $context)
    {
        return array_map(fn ($photo) => [
            'file' => $photo['image'],                                        // relative to 'root'
            'name' => 'pictures/' . date('Y-m-d_H-i-s', strtotime($photo['created_at'])) . '.jpg',   // in the archive
        ], Photo::query()->arrays()->select('image', 'created_at')->orderBy('created_at')->get());
    }
}
```

```php
Route::download('/photos.zip', 'list_photo_files', ['as' => 'zip', 'root' => 'public/uploads/photos',
    'filename' => fn ($files, $input) => 'photos-' . date('Y-m-d') . '.zip']);
```

+ **Each item** is a path (the file keeps its own name) or `['file' => path, 'name' => 'folder/name.jpg']`. Paths are
  relative to `root`, and a `paginate()` page gives its rows.
+ **Only files under `root` go in.** A path that leaves it (`../../.env`), a folder, or a missing file is left out
  without an error. Names are cleaned (no `..`, no leading `/`), and a name used twice becomes `name (2).jpg`.
+ **No file at all answers `404`.** Hide the link when there is nothing to download, or throw
  `ServiceError::notFound('No photo yet')` in the capability.
+ Images, video, audio and archives are stored as they are, and other files are compressed. The archive is written to a
  temporary file, sent with its `Content-Length`, then removed.
+ It needs PHP's **zip** extension, which Caligrafy's Docker images and Caligrafy Cloud have.
+ In a test, `Download::archive($files, ['root' => ...])` builds the same archive and returns `['path', 'count', 'names']`.
  Remove `path` afterwards.

<br/>

## Reference

+ [`Route::download()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Route#route-download)
+ [`Caligrafy\Download`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#download):
  [`archive()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#download-archive),
  [`csv()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#download-csv),
  [`rows()`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Routing#download-rows)

<br/>

## Common mistakes

+ **A download of a capability that writes.** `Route::download` refuses it when the link is opened.
+ **A model query for a narrow export.** Every column of the model is in the file. Return arrays.
+ **A ZIP whose files live outside `root`.** They are left out, and an empty list answers `404`. Give the folder that
  holds them, relative to the project (`public/uploads/photos`), and paths relative to it.
+ **A web-only capability that streams its own ZIP** (before 2.22.0). Return the list and use `'as' => 'zip'` instead.

## Related pages

+ [How to export a list as CSV](https://github.com/caligrafy/caligrafy-quill/wiki/How-To-Export-a-List-as-CSV)
+ [Queries](https://github.com/caligrafy/caligrafy-quill/wiki/Queries) covers `select()`, `arrays()` and `paginate()`
+ [Pages: `Route::page`](https://github.com/caligrafy/caligrafy-quill/wiki/Route-Page) has the same refusals
+ [Declarative routes](https://github.com/caligrafy/caligrafy-quill/wiki/Declarative-Routes#download)
