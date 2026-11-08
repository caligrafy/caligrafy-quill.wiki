Caligrafy Quill **2.21.8** is a fix release of [2.21.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.21.0), from walking the whole course on a fresh project.

+ **`quickstart` stops when it fails,** instead of leaving a project still tied to the framework's own repository.
+ **`app`, `create`, `bot`, `ml` and `facedetect` refuse a folder that already exists.**
+ **A number field refuses a list or true/false** (422), and a JSON body that is not an object or a list counts as no input.
+ `token create --user` refuses a user that does not exist; `upgrade --local` prints the matching `--apply`.
+ `quickstart` and `server start` print the port of your `docker-compose.yaml`.
+ A signed-in person on `/notAuthorized` sees the refusal; the `app` template no longer flashes an empty message.
+ The Claude Code plugin is 1.33.8.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

Nothing to change.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
