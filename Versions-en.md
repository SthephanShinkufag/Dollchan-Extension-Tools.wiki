[[Read in Russian](https://github.com/sthephanshinkufag/dollchan-extension-tools/wiki/versions)]

[Developed ES5 version](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js)  &mdash; for all browsers (Firefox 23+, Opera 12+).

[Developed ESNext version](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js) &mdash; Firefox 52+, Chrome 55+, Opera 42+.

>
* `"Form"` > `"Clear file names"` option is replaced with `"Form"` > `"[Don't change][Clear][Unixtime] file names"`. `[Clear]` makes the file name empty. `[Unixtime]` replaces the file name with a timecode like `1527837521516.jpg`.
* The `"deleted"` mark for deleted posts is now textual instead of css-pseudo-element, which makes it possible to search by the "deleted" word on a page.
* Fixed sauce search for `webm/mp4` files, now it searches by their preview.
* Removed option `"Images"` > `"Hide filenames"`. New option: `"Images"` > `"[Don't change][Original][Hide] filenames"`. `[Don't change]` does not apply any changes. `[Original]` replaces the contents of links with the original (if exists). Too long names are shortened using the ellipsis: `Shinku_Rozen_Ma...png`. `[Original]` Also adds the `download` attribute with the original filename, so when you download by this link, file will be saved with the original name. `[Hide]` acts the same as the old option `"Hide image names"`, replacing the link contents with the file extension without a filename, and also adds the `download` attribute with the original filename.
The ability to post the same GIF when the op is turned on
* Ability to post same GIFs with `"Form"` > `"Ability to post duplicate images"` enabled.
* *2ch.hk* &mdash; support for new experimental engine in `/test/` and `/d/`.
* *Opera 12* &mdash; fixed svg-icons for deleting entries in `"Favorites"`.
* *Palemoon* &mdash; fixed preloading images and rarjpeg recognition.
* Fixed Kusaba boards, including `410chan.org` and others.
* Removed support for `krautchan.net`, `0chan.hk`.
* Added support for `kohlchan.net`.
* *2ch.hk* &mdash; increased the captcha size, fix for duplicated posts for thread updater in chrome extension.

[2018.4.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/src/Dollchan_Extension_Tools.es6.user.js)
