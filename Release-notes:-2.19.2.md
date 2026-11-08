Caligrafy Quill **2.19.2** is a fix release of [2.19.0](https://github.com/caligrafy/caligrafy-quill/wiki/Release-notes:-2.19.0).

+ **Face detection drawings stay on the faces.** `FaceDetector` sized its drawing canvas from the `<video>`'s
  `width` and `height` (640 x 480), while most cameras send a 16:9 picture (1280 x 720). The boxes, landmarks and
  labels came out about 25% too narrow and slid off the face away from the center of the screen. The canvas now
  takes the size of the picture the camera sends (`detector.mediaSize()`), follows the camera if it changes
  resolution, and is fitted on the page the same way as the video.
+ The FaceDetect scaffold loads `detect.js` with its file time in the address, so browsers that kept the old script
  get the new one.
+ The Claude Code plugin (1.31.2) has the gotcha G142: an overlay drawn over a camera takes the camera's picture size,
  never the size of the `<video>` element.

See the [changelog](https://github.com/caligrafy/caligrafy-quill/blob/master/CHANGELOG.md).

<br/>

## Updating a project

```bash
php caligrafer.php update
```

`detect.js` is a framework file: `update` replaces it. A client app made with
`php caligrafer.php facedetect <name>` keeps its own `public/<name>/index.php`: change its `detect.js` script so that
browsers fetch the new file:

```php
<script src="<?php echo APP_SERVICE_ROOT.'detect.js?v='.@filemtime(PUBLIC_PATH.'js'.DS.'services'.DS.'detect.js'); ?>"></script>
```

When the update ran in Docker, run `php caligrafer.php plugin` on your computer in the project's folder, then restart
`claude` there.
