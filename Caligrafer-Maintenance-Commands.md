The **maintenance commands** of [Caligrafer](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer) check and
keep a project current. `doctor` checks its setup, `check` reads its code for the framework's rules, `design` picks its look, `update` and `upgrade` move it to a new release,
`plugin` connects its Claude Code plugin, and `snap` says what Snap Cards and the assistant need.

<br/>

## With Claude

| You want | Ask |
| --- | --- |
| the latest release, with your changes merged | `/caligrafy-quill:update` |
| another look for every page | `/caligrafy-quill:design linear.app` |
| card views for the assistant | `/caligrafy-quill:assistant` |
| to know what is wrong | "run doctor and fix what fails" |
| your code checked against the framework's rules | "run check and fix every error" |

**Check** before you say OK that `php caligrafer.php doctor` has no `FAIL`, that `php caligrafer.php check` reports no
error, and that no `.caligrafy-new` file is left after an update.

<br/>

## By hand

```bash
docker compose exec dev-box php caligrafer.php doctor
docker compose exec dev-box php caligrafer.php check
docker compose exec dev-box php caligrafer.php update --check
docker compose exec dev-box php caligrafer.php design list
```

Without Docker, drop `docker compose exec dev-box`. Run `doctor` first whenever something does not work.

<br/>

## <a name="doctor"></a>`doctor`

```text
doctor [--only openai,groq] [--json] [--env <file>]: read-only health check of the project and of the services configured in .env
```

```bash
php caligrafer.php doctor
php caligrafer.php doctor --only database,mail
php caligrafer.php doctor --env .env.production
php caligrafer.php doctor --json
```

```text
Caligrafy doctor (read-only): Caligrafy Quill 2.38.2

 Database
  OK    Database: connected to mysql://mysql:3306/caligrafy (server 8.4.13)
  OK    Framework tables: tokens, audit log, job runs, jobs, cache and migrations installed
  OK    Migrations: 1 ran, none pending

 3 OK, 0 WARN, 0 FAIL, 0 SKIP
```

+ **The groups** you can name with `--only`, separated by commas, are `project`, `database`, `packages`, `openai`, `groq`,
  `agent`, `stripe`, `coinbase`, `watson` and `mail`. An unknown name lists the valid ones.
+ **`project`** checks PHP (8.3 or later) and its extensions, `vendor/`, the keys (`APP_KEY`, `API_KEY`), `APP_DEBUG`,
  the legacy API key and the pages that still send it, the Claude Code plugin, `public/uploads`, the web app manifest and
  the service worker, the design style, forms without a method and Pug pitfalls in views, the schedule file,
  notifications, Snap's card views, changed framework files, and whether the templates of `application/` are up to
  date. Since 2.26.0 it also checks the production image's PHP processes (`PHP_PROCESSES`), a feature used without
  its SDK (Optional SDK, fixed with `php caligrafer.php add <feature>`), FaceDetect apps without their models, and the
  write capabilities declared without a scope (Token scopes). Since 2.26.2 it checks `SESSION_NAME` (Session cookie, and `SESSION_DOMAIN` since 2.41.0)
  and `GOOGLE_ANALYTICS_ID` (Google tag), since 2.27.0 each phone app of `public/` (Phone app), and since 2.28.0 the
  language files of `APP_LOCALES` (Languages). `doctor --only project` never goes online.
  **`database`** checks the connection, the framework tables, Snap's tables, the migrations, and since 2.26.0 whether
  MySQL allows enough connections for the PHP processes (Connections). **`packages`** (2.35.0) runs `composer audit` on `composer.lock`. It gives a
  `WARN` that names each library with a known security advisory and the `composer update` command that fixes it. It
  asks Packagist, so it is a `SKIP` when composer is not installed or there is no answer. The Docker dev server has
  composer since 2.35.1. The others check each service
  configured in `.env`, and a service that is not configured is `SKIP`.
+ **Each line** is `OK`, `WARN`, `FAIL` or `SKIP`, with `-> <fix>` under it when there is something to do.
+ **It is read-only.** It lists, reads or connects, and never creates, charges or sends anything (Watson only opens and
  closes a session when its assistants cannot be listed). It never creates `.env`.
+ **Secrets** are never printed. It shows at most a known prefix and the last 4 characters.
+ **Exit code** `1` when a check fails. `--json` prints the results for a script.
+ **With Docker**, run it in the container (`docker compose exec dev-box ...`) so that the host `mysql` resolves.

The class behind it is [`Caligrafy\Doctor`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Tooling#doctor).

<br/>

## <a name="check"></a>`check`

```
check [<path> ...] [--only <rules>] [--json] [--rules]: the framework's rules in the project's own code (2.37.0), read without running it
```
```bash
php caligrafer.php check                                  # application/ and the client apps of public/
php caligrafer.php check application/services/Books       # only these files or folders
php caligrafer.php check --only sql-from-request,human-missing
php caligrafer.php check --json                           # for a script, CI or a coding agent
php caligrafer.php check --rules                          # the rules, their level, gotcha and wiki page
```
```
Caligrafy check (reads the code, runs nothing): Caligrafy Quill 2.38.2

 ERROR application/services/Books/SearchBooks.php:9  $input is written into the SQL of Database::execute() [sql-from-request, G2]
       -> bind it: a ? in the SQL and the value in the bindings (Database::execute($sql, [$value])), or the query builder (Book::where('title', $input['title'])), which binds every value
```

`doctor` checks how the project is set up. `check` reads the code you wrote and reports what breaks the framework's rules, with the file, the line, the fix and the gotcha that explains it. Coding agents run it after they write code, and so can you before a commit or in CI.

+ **Errors** are request data written into SQL (G2), a model used in a view or in `web.php` (G52), a capability that renders, redirects or reads the session without `webOnly: true` (G52), a public form that sends email or a sign-up page without `human: true` (G194), a layout without the import map (G190), `+` between strings in Pug (G98), a key or a token in client code (G50), and PHP that does not compile.
+ **Warnings** are a query for each row of a loop (G165), `paginate()` in a capability without the page (G195), a layout of its own without the web app manifest (G208, 2.42.0), a model used in a controller and a controller of the project's own (G143). Existing controllers keep working, so these never fail the command.
+ **What it reads.** The PHP and Pug files of `application/` and the client apps of `public/`. Files the release wrote and the project never changed are left out, and so are `node_modules`, `dist`, `vendor` and the native folders of phone apps.
+ **It is read-only.** It never runs the code, never connects to the database and never creates `.env`.
+ **Exit code** `1` when there is an error, `0` otherwise, `2` for an unknown rule. `--json` prints `version`, the `findings` (rule, level, gotcha, doc, file, line, message, fix) and a `summary`.

The class behind it is `Caligrafy\Checker`.

<br/>

## <a name="design"></a>`design`

```text
 Usage: php caligrafer.php design <list [--json] | show <name> | use <name> | off | status>
```

| Command | What it does |
| --- | --- |
| `design list` | the styles of `application/design`, `framework/design/local` and `framework/design/vendor/*` (the first wins on a name clash): ` 85 styles (* selected, + stylesheet written)` |
| `design list --json` | `{"selected": ..., "styles": [...]}` |
| `design show <name>` | its source, description, `DESIGN.md` and stylesheet, and the copies a clash hides |
| `design use <name>` | `DESIGN_STYLE=<name>` in `.env` |
| `design off` | `DESIGN_STYLE=` in `.env`, for Caligrafy's own look, and the stylesheets are kept |
| `design status` | the selected style, and whether its stylesheet exists |

`use` changes nothing on the pages until `public/css/designs/<name>.css` exists (G92), and says so.
` DESIGN_STYLE=<name> in .env. Its stylesheet public/css/designs/<name>.css is not written yet: pages keep Caligrafy's own look until it is.`
`/caligrafy-quill:design` writes it. Learn more in [Design styles](https://github.com/caligrafy/caligrafy-quill/wiki/Design-Styles).

<br/>

## <a name="add"></a>`add`

```text
add [<payments | ai | push | passkeys | snap | async | facedetect> ...]: adds an optional feature
```

```bash
php caligrafer.php add                 # lists the features, and which are installed
php caligrafer.php add payments snap   # composer require of their SDKs, at the pinned versions
php caligrafer.php add facedetect      # downloads the FaceDetect models into public/resources/models
```

Since 2.26.0 the SDKs that only some applications use are not installed in every project. `add` runs
`composer require` for the feature's packages at the version Caligrafy pins, then prints ` Added <features>.` These are
`stripe/stripe-php` for `payments`, `lucianotonet/groq-php` for `ai` (the Groq agent), `minishlink/web-push` for
`push`, `lbuchs/webauthn` for `passkeys`, `anthropic-ai/sdk` for `snap` and `workerman/workerman` for `async`. A
feature already there prints `already installed`, and an unknown name lists the valid ones with exit code `1`.
`facedetect` downloads the face-api models instead, from a pinned source with each file's SHA-256 checked. A class
that needs a missing SDK stops with a message naming the `add` command, and `doctor` reports it under Optional SDK.
Commit `composer.json` and `composer.lock` afterwards.

<br/>

## <a name="update"></a>`update`

```text
update [<version>] [--check] [--yes] [--no-composer]: moves the project to another release of Caligrafy Quill (the latest by default) and applies everything
```

| Option | Effect |
| --- | --- |
| `<version>` | a release (`2.21.6` or `v2.21.6`), the latest by default. A lower version than the project's is refused |
| `--check` | says what it would replace, add and keep, and the new settings and packages, but writes nothing |
| `--yes` | goes on although git has uncommitted changes |
| `--no-composer` | prints the `composer update` command instead of running it |

On the latest release it prints ` Caligrafy Quill 2.38.2 is the latest: nothing to update. php caligrafer.php upgrade checks application/.`
What it replaces, keeps and merges, and how to finish an update, is in
[Updating Caligrafy](https://github.com/caligrafy/caligrafy-quill/wiki/Updating-Caligrafy).

<br/>

## <a name="upgrade"></a>`upgrade`

```text
upgrade [--apply] [--local] [--force <application/path>] [--keep <application/path>]: brings the project up to date (dry run by default)
```

| Option | Effect |
| --- | --- |
| (none) | a dry run, the same as `update --check` when a newer release is out, or else what it would change in `application/` |
| `--apply` | when a newer release is out, `update` to it, or else replace the files of `application/` you never changed |
| `--local` | compares `application/` with this release's templates only, without looking for a newer release |
| `--force <application/path>` | replaces one file you changed (a backup is kept) |
| `--keep <application/path>` | keeps an untouched template copy that is now yours (remembered in the manifest), and can be given more than once |

Each template file is reported as `missing`, `identical`, `outdated`, `customized`, `kept`, `held` or `routes`. The
states, and what to do with each, are in [Updating Caligrafy](https://github.com/caligrafy/caligrafy-quill/wiki/Updating-Caligrafy#upgrade).

<br/>

## <a name="plugin"></a>`plugin`

```text
plugin: gives this project's Claude Code plugin its own source name and says where Claude Code reads it (--framework: the framework's own repository keeps "caligrafy"; --if-needed: silent when all is right)
```

```text
 Plugin source: caligrafy-7df2, plugin caligrafy-quill@caligrafy-7df2
 Claude Code reads the plugin from /Users/me/www/bookshelf/claude-plugin: restart claude in this folder to load it
```

1. It renames the plugin source of `.claude-plugin/marketplace.json` and `.claude/settings.json` from the shared
   `caligrafy` to the project's own name (` (renamed from the shared "caligrafy")`). One name for every project gave
   them all the first one's plugin (G97).
2. When the `claude` command is on this computer, it registers the source (`claude plugin marketplace add`), installs
   `caligrafy-quill@<name>` for the project (`--scope project`), and, when Claude Code's copy of the plugin is older than
   the project's, refreshes it and prints ` Claude Code's copy of the plugin: <old>, now <new>`.
3. Without `claude` (in Docker) it says to run it on your computer.

`--if-needed` (2.40.1) does all of this only when something is wrong: the source is still named `caligrafy` outside the framework's own repository, Claude Code reads it from another folder, or its copy of the plugin is older. Otherwise it prints nothing. The plugin runs it each time Claude Code starts in a Caligrafy folder, so a fresh clone never keeps the framework's name ([A fresh clone](https://github.com/caligrafy/caligrafy-quill/wiki/10.-Claude-Code-Plugin#clone)).

`--framework` (2.40.1) marks the framework's own repository (`.caligrafy/framework-repository`, never in git), gives its source back the name `caligrafy` if it was renamed, and registers it. A folder with an `application/` is never marked: it prints ` Not a checkout of the framework (no qa/run.sh, or an application/): projects get their own source name`.

In a project with no `.claude-plugin/marketplace.json` it prints ` No .claude-plugin/marketplace.json: this project has no Claude Code plugin source (php caligrafer.php update brings it)`.
Run it when a `/caligrafy-quill:...` command is unknown, then restart `claude` in the folder. The class behind it is
[`Caligrafy\PluginSource`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Tooling#pluginsource).

<br/>

## <a name="snap"></a>`snap`

```text
 Usage: php caligrafer.php snap [install | status | views]
```

```bash
php caligrafer.php snap install   # Snap's tables, and application/config/snap.php when there is none
php caligrafer.php snap           # what is ready (snap status)
php caligrafer.php snap views     # how each card that shows data looks (2.25.0)
```

```text
 Snap Cards and the assistant
  [ok] Tables            caligrafy_snap_*
  [ok] Route             Route::snap(); in application/config/routing/web.php
  [ok] Card hints        application/config/snap.php (optional: cards work without it)
  [--] Assistant model   ANTHROPIC_API_KEY in .env (without it the assistant answers from the cards' names)

 Then open /assistant (signed in), and /snap for every card.
```

`snap views` lists every read-only capability's card.

```text
 Card views (application/views/snap/<capability>.pug)
  [ok] get_book                   from Bookshelf/book.pug
  [!!] list_books                 Bookshelf/books.pug changed since its card view was made: write it again
  [--] get_user                   no card view: a card designed from its data
  [??] old_report                 no read-only capability of that name: the file is not used
```

It exits with `1` when a card view is stale. `install` and `status` need the database. Learn more in
[Snap Cards and the assistant](https://github.com/caligrafy/caligrafy-quill/wiki/Snap-Cards-and-the-Assistant#looks),
[`Snap\Views`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap#snap-views) and
[`Snap\Setup`](https://github.com/caligrafy/caligrafy-quill/wiki/API-Snap#snap-setup).

<br/>

## Common mistakes

+ **`doctor | tail` says nothing failed** (G89), because a pipe hides the exit code. Read the summary line, or use
  `set -o pipefail`.
+ **A new skill is missing after an update** (G103), because Claude Code runs its own copy of the plugin. `php caligrafer.php plugin`
  on your computer refreshes it.
+ **`upgrade` says nothing changes on an old project** (G96), because before 2.10.0 it never looked for a newer release.
  Run `update`.
+ **`design use` and the pages look the same** (G92), because the style's stylesheet is not written yet.

<br/>

## Related pages

+ [Caligrafer, every command](https://github.com/caligrafy/caligrafy-quill/wiki/Caligrafer)

+ [Updating Caligrafy](https://github.com/caligrafy/caligrafy-quill/wiki/Updating-Caligrafy)
+ [Security and upgrading](https://github.com/caligrafy/caligrafy-quill/wiki/9.5-Security-and-Upgrading)
+ [Claude Code plugin](https://github.com/caligrafy/caligrafy-quill/wiki/10.-Claude-Code-Plugin)
+ [API reference: framework and tooling](https://github.com/caligrafy/caligrafy-quill/wiki/API-Tooling)

<br/><br/>
>[Back to the documentation](https://github.com/caligrafy/caligrafy-quill/wiki)
