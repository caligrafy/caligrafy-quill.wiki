Caligrafy Quill **2.23.0** turns every capability into a card a person can use, and adds an assistant that answers
with those cards, in one line: `Route::snap();`.

+ **Snap Cards**: each capability a person may use is a card, built from what it declares. Five families and nine types:
  an **Ask card** (Form, Choice, Confirm), a **Show card** (Answer, List), a **Go card** (Shortcut), a **Track card**
  (Task) and an **Offer card** (Suggestion, Routine). `/snap` shows them all; `/snap/c/<capability>` one at its address.
+ **Home** (`/assistant`) orchestrates what to concentrate on: what needs you on a line of its own, numbers that come
  with the action they call for, things to browse (more like what you looked at, new, available), work in progress,
  just done, your shortcuts. Each kind of card has its own shape, and every row is full.
+ **The assistant** keeps the conversation's context ("who wrote it?", "lend it to Sam for a week", "delete it"),
  always says what comes next, turns empty answers into ways out, reads attached pictures, PDFs and text, and works from
  the keyboard (⌥K / Alt+K, ⌥M / Alt+M). It uses Claude when `ANTHROPIC_API_KEY` is set; without it, it answers the
  names of your cards and shortcuts.
+ **Safe by construction**: a change only ever runs from its **Ask card: Confirm**, with a one-time token the model never
  sees; Undo right after when it can be undone.
+ **`#[Capability(..., async: true)]`**: a slow capability runs in the background as a **Track card: Task**, as the
  person, and tells them when it is done.
+ **Noticing** (opt-in, per person) offers an **Offer card: Suggestion** at the moment you usually do something, and an
  **Offer card: Routine** to do it for you.
+ `php caligrafer.php snap [install | status]`, hints in `application/config/snap.php`, and 23 `snap_*` capabilities that
  ship with the framework (none an MCP tool).
+ Fixed: the class map no longer stops every request when a file it loads at start was deleted.
+ The Claude Code plugin is 1.35.0, with `/caligrafy-quill:assistant`; the course has a new lesson, *The assistant*.

See [Snap Cards and the assistant](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant) and
the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
php caligrafer.php platform install
```

`update` adds `anthropic-ai/sdk` to `composer.json` and installs it; `platform install` adds Snap's tables (a deploy
does it too). Nothing changes until you add `Route::snap();` to `web.php`: see
[By hand, in three steps](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant#start).

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
