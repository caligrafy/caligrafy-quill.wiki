Caligrafy Quill **2.21.9** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0), from putting the course online on a throwaway account.

+ **`cloud create` finds your repository in Docker.** The `dev-box` has no `git`, so `create` now reads the `origin` remote from `.git/config`. With no GitHub remote it says what is missing instead of printing only `Usage:`.
+ **`cloud extend` on an account with no limit** says the app has no end date and no credit was spent, instead of a date in 1969.
+ **The secret check now prints nothing on a clean project.** The check in `ship`, `deploy` and the docs leaves out the two templates of `framework/settings/`, which hold no secret.
+ **Job history says `running`.** On Caligrafy Cloud a run that has not ended no longer shows `error`; `skipped` means the same job was still going.
+ The Claude Code plugin is 1.33.9.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```
