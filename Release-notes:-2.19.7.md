Caligrafy Quill **2.19.7** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ `update` and `upgrade` match the whole controller name in your routes. In 2.19.6, a route to a controller such as
  `FaceAuthController` or `ServicesAdminController` counted as a use of `AuthController` or `AdminController`, so those
  unused files were added back to the project.
+ The Claude Code plugin is 1.31.7.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

If 2.19.6 added `application/controllers/core/Auth/AuthController.php` or `AdminController.php` back to a project that
had removed them, delete them again: no route uses them, and 2.19.7 leaves them out.

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
