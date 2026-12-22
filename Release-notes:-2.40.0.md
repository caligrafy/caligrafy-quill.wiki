Caligrafy Quill **2.40.0** gives every list of records the same search, quick filters and pages, once it passes 20.

### Why this matters

Caligrafy Quill is the open-source framework that bridges the server and the client. A page that lists records used to show all of them, or the first 20 with a pager written by hand. On caligrafy.com, Explore had a search and filters and the other pages did not. Now every list gets them from the framework: the capability says what the list holds, and the page shows it with one line.

### One list, everywhere

In the page's capability, return the list.

```php
return DataList::of(Book::query()->latest(), $input, ['search' => ['title', 'author'], 'noun' => ['book', 'books']]);
```

In its view, wrap the rows.

```pug
include ../default/modules/datalist
+datalist($books, $home . 'books')
    ul.cq-rows
        each $book in $books['rows']
            li.cq-row= $book->title
```

Up to 20 records the page looks as before. Past 20 it has a search that follows the typing, quick filters with their counts, and pages of 20. [Lists of records](https://github.com/caligrafy/caligrafy-quill/wiki/Lists-of-Records) shows every option.

### On caligrafy.com

Explore, Ideas, Listings, Library, Tasks, Orders, Payouts and Users now share this list. The Users page also says each account's level, and whether it is blocked or not confirmed.

### How to update

```bash
php caligrafer.php update
```

It adds `datalist.pug` to your views, `datalist.js` and the new styles. Nothing changes on your pages until you use it. Restart `claude` in the project folder afterwards, so that it loads the new plugin.

Claude Code plugin **1.52.0**.
