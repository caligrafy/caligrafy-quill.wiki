Caligrafy Quill **2.35.1** is a fix release of [2.35.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.35.0).

### The library check now runs in the Docker dev server

Caligrafy 2.35.0 taught `php caligrafer.php doctor` to check your libraries for security advisories with `composer audit`. The documentation tells you to run `doctor` inside the Docker dev server, but that image had no composer, so the new check always reported `SKIP` there.

The dev image in `docker/Dockerfile` now includes composer, the same way the production stage already did. Inside Docker, `doctor` can now tell you which libraries need an update.

### How to update

```bash
php caligrafer.php update
docker compose up -d --build dev-box
docker compose exec dev-box php caligrafer.php doctor --only packages
```

The second command rebuilds your dev server with composer in it. Your data stays in the MySQL volume, so nothing is lost. The last command should report `OK    Security advisories: none in composer.lock`.

Claude Code plugin **1.47.1**.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).
