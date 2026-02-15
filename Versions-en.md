[[Read in Russian](https://github.com/sthephanshinkufag/dollchan-extension-tools/wiki/versions)]

[Developed ESNext version](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js): Firefox 77+, Chrome 85+, Opera 71+.<br>
[Developed ES5 version](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js) : for old browsers (Firefox 23-76, Chrome <85, Opera 12-70).

* Support for YouTube Short links.
* Fixed imageboards with in-page Dollchan script. It's now blocked.
* The links "[Create thread]", "[Reply]", "[Get new posts]" have been converted to buttons.
* `2ch`: added new domains, fix for images-spoilers, fix for stickers, fix "Stretch posts to page width" option.
* Fixes for boards running the vichan engine, including fixes for `8kun.top`, `rf.dobrochan.net`, `nichan.net`, `deada.ch`, and `lainchan.org`. A bug with sending posts in Greasemonkey/Extension (referrer error) remains unresolved.
* `arhivach.vc`, `aoba.me`, `014chan.org`, `bulochka.org`, `ponyach.com`, `warosu.org`: fix for working.
* `4chan`: fix for thread updater.
* `2ch`, `4chan`: the hide menu now has an option "Hide by poster id". Added spell `#uid()` for hiding by poster id.
* Support for AVIF images files.
* When click the "Clear" button in Favorites, only 404 threads are now deleted (threads were deleted when there was a connection error).
* Fix for working with Violentmonkey.

[2024.9.16.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d2abe2255784d164b2d849d35de33b4a2988d275/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d2abe2255784d164b2d849d35de33b4a2988d275/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan_extension/versions/?page=1#version-24.9.16.0)

* `2ch.hk`: fix for captcha.
* `kohlchan.net`: fix for videos expanding.
* `4chan.org`: fix for flags in downloaded threads, replacing `is2.4chan.org` to `i.4cdn.org` in urls.
* `rf.dobrochan.net`: fix for videos playback.
* Support for `ivchan.net` (archive of old dobrochan).

[2023.9.19.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6290205a7df67343d0e54156b9d9fdf021f240a3/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6290205a7df67343d0e54156b9d9fdf021f240a3/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan_extension/versions/?page=1#version-23.9.19.0)

* `4chan.org`: fix for Tampermonkey.
* `8kun.top`: fix for posting without images.
* `dollchan.net`: fix for passcodes.
* `rf.dobrochan.net`: fix for captcha, submit button, markup buttons.
* `2ch.hk`: fix for stickers not clearing after post sending.
* `arhivach`: added new domain, fix for working in saved threads.
* `endchan`: added new domains, fix for posting.
* `ii.yakuji.moe`: Add support.
* Support for .mov, .jfif files.
* Fix for resizing of windows (Settings, Favorites, etc).
* Fix for spells on boards without names (like on arhivach.top). Example: #img[,54631].

[22.12.5.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e056733ce29371d25bcbf8bf12ed86221d175b71/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e056733ce29371d25bcbf8bf12ed86221d175b71/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-22.12.5.0)

* Favorites: the "Clear" button also updates posts counters now, fix for "Refresh" button in for infinite threads, fix for posts counters, fix for vertical scroll.
* Fix for images search in Google.
* Highlighting for buttons in panel.
* `4chan.org`: Fixed loading images by clicking on the namelink.
* `kohlchan.net`: Fixed attaching images in Firefox + Tampermonkey.

[22.11.8.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/70b488084eb9fbfc9a69f0d917b4a503f1a66247/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/70b488084eb9fbfc9a69f0d917b4a503f1a66247/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-22.11.8.0)

* New style - pink. `"Common"` > `"[Gradient pink] Dollchan style"`.
* Violentmonkey: fixed downloading the entire thread and all pictures, fix for images/videos preloading, fix for favicon on 4chan.
* `2ch.hk`: fix working (and styles) in saved threads, disabled native antiwipe hiding.
* `4chan.org`: posts were hidden after the report (fixed).
* The posters count (on 2ch.hk and 4chan.org) is now displayed immediately on the Dollchan panel, rather than after the thread update.

[2022.10.31.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8f689bf1672d3f67309d25a4a990093397ed258f/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8f689bf1672d3f67309d25a4a990093397ed258f/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-22.10.31.0)

* `2ch.hk`: Fixed captcha, added captcha timer, fix for native posts/images/posters counters.
* `4chan.org`: Added "Report a post" option to the quick reply button menu.
* `kohlchan.net`: Fix in-post images expanding.
* New option: `"Common"` > `"Boards folders in the Favorites window"`. Disabling removes headers with board names.
* New option: `"Images"` > `"max expansion size (px)"`. Limits the size when scaling.
* Now the percentage scale is displayed under the scaled image opened by center.
* Fixed Dollchan update in Violentmonkey.
* Fixed image search menu when preload is enabled.
* Fixed player embedding to vocaroo links.
* Fixed working on TinyIB engines (`spirech.org`, `cyber2ch.com`, etc).
* Fix for thread updater button on main panel, changed style for counters.

[2022.10.23.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3cf5bade60c693838884695bcc8cd8065a7da334/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3cf5bade60c693838884695bcc8cd8065a7da334/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-22.10.23.0)

* Fix for settings saving with multiple open tabs.
* Now the option `"Filters"` > `"Sort spells and remove duplicates"` sorts spells by boards and threads.
* Fixed `#ihash` spell. Past #ihash spells will be invalid, as hashes are generated differently now.
* Fixed 'Show only OP in threads list' option.
* Fixed the disappearance of the reply form when receiving a post error.
* Fix for Referrer error on vichan boards.
* `arhivach.ng`: fix crashing.
* `2ch.hk`: `2ch.life` mirror added, support for beta engine, fixed post previews in archived threads.
* `kohlchan.net`: fix for posting (including oekaki), fix for video thumbnails expanding, `kohlchan.top` mirror added.
* `4chan.org`: fixed posting with passcode, fixed flags, icons and colorID color in loaded posts, forced English captcha input, fixed ajax in Violentmonkey.
* `rfch.rocks`: fix for post form.
* Chrome: fix for files adding through `Ctrl+V` in text field. Not works in Firefox.
* Support for [FireMonkey](https://addons.mozilla.org/firefox/addon/firemonkey/) script manager.

[2021.7.6.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b289964b45ee985f9521bef73b6138f400252840/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b289964b45ee985f9521bef73b6138f400252840/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-21.7.6.0)

* `4chan.org`: support for new captcha.
* `2ch.hk`: support for new captcha.
* Ability to add comments in spells (also to temporary comment out unnecessary spells). [Usage](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/commit/b6c5ca66c8eaebe624f790a5fcd71227850f1f15#commitcomment-52779289).
* Extra newlines are deleted now when quoting.
* Showing the thread title in downloaded .tar archive.
* `kohlchan.net`: Fix for images names when preloading is enabled, fix for times in loaded posts, fix for unix-timestamp filenames.
* Now the images searching button gives download links with names: 1) with original name; 2) for webm - with the name obtained from the metadata (when enabled  `"Images"` > `"Load titles from WebM metadata"`); 3) with the number given by the board.
* Metadata loaded from webm is now highlighted in yellow.

[2021.4.1.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6f24df179aa6698a3524a765a961059e12dc000b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6f24df179aa6698a3524a765a961059e12dc000b/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-21.4.1.0)

* `kohlchan.net`: Fix for captcha when using proxy, built-in thread updater now disabled, fixed false thread creation when using quick reply, support for onion addresses, fix for markup buttons, fix for posts deleting.
* Correct parsing of titles in webm metadata.
* Clicking on the image sauce button calls up a quick reply and inserts the image name. 
* Support for .m4v files.
* `kurisa.ch` & mdash; catalog button added, use of fast ru captcha input.
* `arhivach.net` supports now.
* Quick reply no longer closes when clicking `[Get new posts]`.
* Spoiler images are no longer expanded with `Replace thumbnails with original images*` option.
* Fix for images sauce search via Yandex.
* `2ch.hk`: Fix for invisible captcha, fix for likes/dislikes, fix archived and deleted threads in "Favorites", using of regular (visible) recaptcha with enabled option `"Settings"` > `"Form"` > `"Use alternative captcha"`, built-in image sauce search buttons now hidden, built-in text markup buttons now hidden.

[2020.3.17.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/772b6ebed0c0b9e6e9bd5e63ab0498391f7fd3a4/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/772b6ebed0c0b9e6e9bd5e63ab0498391f7fd3a4/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-20.3.17.0)

* `arhivach.ng`: Fix for working.
* `2ch.hk`: Fix option `"Posts"` > `"Stretch posts to page width"`, fixed previews by >>links with arrows, , now the search field doesn't move to the top of page.
* `2ch.rip`: Fix for posts sending.
* "Expand all images", "NSFW mode", "Preload images" buttons now change color to green when active.
* `2channel.moe`: Fixed work on the imageboard.
* `410chan.org`: Fix for expanding of spoiler-images, removed the built-in post counter.
* `gensokyo.4otaku.org`: Fix for ajax.
* New option: `"Posts"` > `"Limit text width in posts messages (px)"`. Allows you to break extra long links and words.
* New option: `"Common"` > `"Remember the scroll position in threads"`. If enter the thread by clicking [Reply] with disabled option, then the scroll will not restored.
* `kohlchan.net`: Forced redirect to `nocsp.kohlchan.net` (disabled built-in thread updater), fix for title atributes to image links.
* `ernstchan.xyz`: Fix for posting of spoiler-images.
* `2channel.moe`: Fix for images in loaded threads and posts.
* [SthephanShinkufag/TinyIB](https://github.com/SthephanShinkufag/TinyIB) engine: Support for all boards (not only for `dscript.me`), catalog button is added.
* Lynxchan engine: Fix for subject detection in posts, fix for posts deletion.
* Dropped `8ch.net` and `brchan.org` support.

[2019.8.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bae139508f4dc501a0f888c005df3fdd2f3b4d62/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bae139508f4dc501a0f888c005df3fdd2f3b4d62/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.8.28.0)

* New option: `"Common"` > `"Always open the Favorites window"`.
* Support for WebP files.
* Post previews "from the depth of the thread" on threads list is lazy now and does not load all thread thumbnails.
* `2ch.rip`: Fix for posting.
* `dscript.me`: Ability to post multiple files.
* `4chan.org`: Fix for spoiler-images (filename detection).
* `animach.pw`: Initial support.
* `kohlchan.net`: Fix for expanding of images without file extension, fix for expanding of videos.
* Lynxchan boards: Fix for working in saved threads.
* An option `"Images"` > `"filenames"` now changed to `[Don't change][Original (trunc.)][Hide][Original (full)]`.
* Checkboxes of spoiler-images in the reply form are now cleared after sending.

[2019.6.16](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bf6a99102b959bd3b8206efd9d60d74bec0ec644/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bf6a99102b959bd3b8206efd9d60d74bec0ec644/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.6.16.0)

* Firefox extension: Removed code that calls third-party scripts (youtube API, recaptcha API), which is unacceptable for the Mozilla Add-ons Team.
* `2ch.hk`: fix for double line when full hiding of thread.
* Fix for "expand all images" button.

[2019.6.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3ec4ada977550b6a2a97e11fa4ba1578fb199770/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3ec4ada977550b6a2a97e11fa4ba1578fb199770/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.6.14.0)

* Chrome extension: Fix for sending of cross-domain requests (clearing 404-threads in Favorites, searching for webm frame sauce, uploading information to youtube and vimeo links, uploading previews to vimeo links, blinking favicon and posting on 4chan, if pictures are stored on another server: preloading / downloading threads / dragging into the response form / loading webm metadata / hiding by #ihash).
* Chrome: fix for videos zooming.
* Forced scroll when expanding/closing of original/expanded image if the upper border is above the screen.
* A new option to disable forced password changing: `"Form"` > `"Fixed password"` checkbox.
* Fetch requests in greasemonkey-like addons are no longer used (except for tinyboard/vichan imageboards).
* Removed `@ingect-into content` from metadata.
* The counter of images on the panel now does not take into deleted posts.
* New option: `"Common"` > `"[By number][By number (desc)][By adding][By adding (desc)] Sorting in Favorites"`.
* Violentmonkey: fix for working in frames.
* Fix for expanding of images that added by links in posts.
* Fix for infinity scrolling when an option "Posts" > "Show only OP in threads list*" is enabled.
* Fix for indication of file upload progress when posting.
* Fix for ajax in Firefox 57-62.
* `kohlchan.net` / new lynxchan engine: Initial support.
* `4chan.org`: Enabled [code] markup button for /g/.
* `2ch.hk`: Fix for old engine support, fix for working on `5.61.239.35` address, fix for images expanding, native image sauce buttons are removed, fix for icon selection in postform, removed [code] markup button, hidden tag field in postform.
* `iichan.hk`: Native answer buttons are hidden, fix for showing of posts previews.
* `2ch.rip / dva-ch.net`: Initial support.
* `crystal.cafe`: Initial support (without captcha mecanism).
* `410chan.org`: Fix top menu bar.
* `2channel.moe`: Fix for html of ajaxed posts, fix for displaying of images.
* `arhivach.ng`: Fix for working in empty threads, fix for post previews when dark theme enabled.

[2019.1.16](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/883c680fcb1381aca4c44b0667c29f14316d148c/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/883c680fcb1381aca4c44b0667c29f14316d148c/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.16.0)

* An options `"Posts"` > `"Show "Hide" buttons"` and `"Posts"` > `"Show "Quick reply" buttons"` are extended to selection `[Disable][With menu][No menu]`. Removed option `"Filters"` > `"Extra options for "Hide" buttons"`.
* The answer button now has a new added menu: `[Reply to thread]`, `[Report post]` (for `2ch.hk` now only), `[Mark post as mine]`. [Example](https://user-images.githubusercontent.com/1059874/51138171-0d84d880-1849-11e9-89a8-8353330f889b.jpg). Now you can mark and track "my posts" even on those imageboards where "my posts" were not tracked before.
* Hidden posts are no longer unhide when expanding the thread.
* The screen will no longer scroll somewhere randomly after replying to the thread.
* `Vichan` boards: Fix for "Invalid or no HTTP referer" bug in Greasemonkey and Firefox Extension. Fixed CSP conflicts in Violentmonkey.
* `4chan.org`: Fixed previews for >>links to archive threads.
* `2ch.hk`: The report button is removed, the native "arrow up" button is hidden, the ellipsis before posts previews is removed.
* Added `arhivach.gq` and `arhivach.ng` domains.

[2019.1.5](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1902d555febecec96bcd6b52852206f1dc4a804c/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1902d555febecec96bcd6b52852206f1dc4a804c/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.5.0)

* `WebExtension`: removed `"history" permission` (permission to read and change browsers history).
* Fixed support for timecodes in YouTube links.
* `2ch.hk`: removed duplicate YouTube icons.
* `desuchan.net`: working support.

[2019.1.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/fe681892596d439e9abac231b91367ca2c53da4b/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.3.0)

* Reduced code execution on all non-imageboard pages.
* [Firefox add-on](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/) is available.
* Chrome extension and Firefox add-on now loads in pages as quickly as in Violentmonkey and Greasemonkey. That is, at the `document.readyState === 'loading'` stage.
* Extension/addon is completely reworked. Added pop-up menu and settings page. In the extension/add-on settings you can set `includes/excludes` which limit the script launch scope. [Example](https://user-images.githubusercontent.com/1059874/50597368-e37a0080-0eaf-11e9-9ee8-b9ab32f7f797.png).
* Since all userscript managers and Dollchan add-on now can customize `includes/excludes`, the option `"Common"` > `"Prevent Dollchan launch on:"` is no longer needed. Option is removed.
* Fix for images expanding in threads that loaded with option `"Filters"` > `"Load threads from next pages instead of hidden"`.

[2018.12.29](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e138b67f89e2538e563a82915edeb7bc81cdb8e9/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-18.12.29.2)

* Added an option `"Filters"` > `"Load threads from next pages instead of hidden"`. If there are hidden threads on the first page, then the the same amount is loaded from the following pages (up to the fourth).
* Fix for loading in saved threads.
* `4chan`: Fix for recaptcha in chrome extension.
* `2ch.hk`: Dollchan now adds its own report buttons to posts. Native expansion of images/videos is disabled. Fix for sauce buttons.
* `2chan.net`: fix for reply form.
* `lolifox.org`: fix for posting with enabled option `"Form"` > `"[Clear] file names"`.
* `Vichan` boards: deleted `[Watch thread]` button

[2018.12.19](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/src/Dollchan_Extension_Tools.es6.user.js)

* File management icons in the reply form are redrawn in SVG.
* New feature: Button to edit the file name in the reply form. Renamed files take priority over the option `"Form"` > `"[Clear]/[Unixtime]/[Unixtime-random] file names"`, the option does not touch them. [Button example](https://user-images.githubusercontent.com/1059874/50059508-7caad680-0190-11e9-8161-cf65d9914690.jpg)
* New option: `"Form"`> `"[Unixtime-random] file names"`. Sets as a file name a time stamp chosen randomly up to 5 years in the past, as if you downloaded a picture from imageboards a long time ago. In contrast, `"[Unixtime] file names"` sets the Unix stamp of the current time.
* Fix for posting with disabled option `'Replace "Email" with Sage button'`.
* Menu of "Hide" buttons is now displayed for posts previews.
* `2ch.hk`: Fix for posting with passcode.

[2018.12.13](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bfbeb04e2aeda4463873a40fd4237cb17e57364f/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bfbeb04e2aeda4463873a40fd4237cb17e57364f/src/Dollchan_Extension_Tools.es6.user.js)

* Support for `mewch.net`.
* `2ch.hk`: reCaptcha is now checked only when you click on the `"Reply"` button, fix for threads hiding.
* `02ch.su`: captcha fix for WebExtension.
* `Vichan` boards, `410chan.org`: The floating top bar at the top of the screen will not break now.
* Smaler fonts, icons and indents in `Favorites`, ` Hidden` and `Video` windows. Actual with a large number of entries.
* `[Preview + player] for YouTube links*` option: video thumbnail can be located above the link, if there is not enough space below.
* Popup asking for donation will be displayed when installing form new commit.

[2018.11.25](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d1952121a45d3f3e3a846bba50e87609f7ddedd5/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d1952121a45d3f3e3a846bba50e87609f7ddedd5/src/Dollchan_Extension_Tools.es6.user.js)

* Support for `4channel.org`.
* Removed options `[Auto player]` and `[Only preview]` `for YouTube links*`. For the option `[Player on click]` a popup preview by hovering over the video link was implemented. [Example](https://user-images.githubusercontent.com/1059874/48832341-9b7c9f80-ed81-11e8-8d16-82d831e0683e.png).
* `2ch.hk`: fix for likes/dislikes, hiding of native post buttons, fix for YouTube links in truncated posts.
* Returned displaying of the new posts number < 10 in the tab title.
* Fix for loading in frames.
* Added `dobrochan.net`.
* `syn-ch.ru`: fix for infinite scrolling.

[2018.11.10](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/96fd4c96202dc57b1c3a34e60c4d95d6cf979cc2/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/96fd4c96202dc57b1c3a34e60c4d95d6cf979cc2/src/Dollchan_Extension_Tools.es6.user.js)

* Fix for support of `LynxChan` based boards.
* Support for `FoolFuuka` engine for archive boards: [archived.moe](https://archived.moe/), [rbt.asia](https://rbt.asia/), [thebarchive.com](https://thebarchive.com/), [archiveofsins.com](https://archiveofsins.com/), [boards.fireden.net](https://boards.fireden.net/), [desuarchive.org](https://desuarchive.org/), [archive.4plebs.org](https://archive.4plebs.org/), [archive.nyafuu.org](http://archive.nyafuu.org/). Image redirect tracking is implemented for `archived.moe`.
* New feature: Number of new posts less than 10 now will be displayed in a favicon as a circle with number, instead of old "plus" icon. [Example](https://user-images.githubusercontent.com/1059874/47675447-a7ca6e00-dbc2-11e8-90c8-4dcad3e14e9e.png)
* `Greasemonkey 4`: Fix for loading in frames.
* `Firefox Quantum`: Fix for moving and closing of expanded by center videos.
* New feature: Button to rotate expanded images / videos. [Example](https://user-images.githubusercontent.com/1059874/47271268-e1c2c100-d57f-11e8-850d-8e22d5b20558.png)
* Fix for the thread title in the header of the quick reply window when calling from a preview.
* `2ch.hk`: Fix for likes/dislikes, fix for sage on post reply sending.
* `whatanime.ga` images Search service is changed to `trace.moe`.
* `2channel.moe`: Initial support.
* `iichan.hk`: Removed native post counter.
* `4chan.org`: Fix for background color of the `Favorites` window.
* `arhivach.cf`: Fix for `/add` page, support for `arhivach.tk`.
* `ponyach.ru`: Fix for images detector.

[2018.8.9](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2970f2709c7ce5a9886591aa5183a6e1353fc189/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2970f2709c7ce5a9886591aa5183a6e1353fc189/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: invisible recaptcha is enabled by default. An option `"Form"` > `"Use alternative captcha"` is available (you can choose in case if digtital 2chaptcha will work).

[2018.6.25](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/41bc6c11c6cee49d0c60c4cdc96a1ca955748f8b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/41bc6c11c6cee49d0c60c4cdc96a1ca955748f8b/src/Dollchan_Extension_Tools.es6.user.js)

* An option `"Images"` > `"Resize large images to fit screen"` is replaced with `"Images"` > `"[Disable][By width][Width+Height] Fit to screen for expanding in post"`. Images that expanded in post will adjusted to screen only by width, or by width and height, respectively. Images that expanded by center are always adjusted to screen by width and height now.
* The number of replies to Your posts now will be displayed in desktop notifications, for example `"kohlchan.net/int/123456: 5 new posts. 2 replies to You."`. [Example](https://user-images.githubusercontent.com/1059874/41482240-a4dead78-70dd-11e8-9f2f-c71b2d96a098.png). An option `"Posts"` > `"Desktop notifications for new posts"` must be enabled.
* The `(You)` note for Your posts is now textual instead of css-pseudo-element, which makes it possible to search by the `(You)` word on a page. The color is changed to blue. [Example](https://user-images.githubusercontent.com/1059874/41459537-8a5097b4-7092-11e8-9e79-6163b2e73d6f.png). An option `"Links"` > `"Mark links to my posts with (You)"` must be enabled.
* Marking of posts that answers to Your posts with dotted lines at the left side. [Example](https://user-images.githubusercontent.com/1059874/41460738-52da1ebe-7096-11e8-9696-c3b680832984.png). An option `"Posts"` > `"Highlight my own posts"` must be enabled.
* Fix for info panel under expanded videos.
* `4chan.org`: fix for error detection of posts sending, fix for conflict with uBlock.
* Icons of search engines in image sauce menu now will not load from the third party side.
* Added a reverse search by frame for `webm/mp4`, ability to save a frame from `webm/mp4`. [Example](https://user-images.githubusercontent.com/1059874/41250317-3501f576-6dbf-11e8-8b03-93b5c1cc6956.png). An options `"Images"` > `"Show file name under expanded image"` and `"Images"` > `"Add "Search" buttons for images"` must be enabled.
* Added a sauce search button under the expanded images.
* Support for `ernstchan.xyz`.
* `2ch.hk`: fix for sage detector, horizontal scroll due to large posts is removed, thread updater is disabled by default in `/arch` threads.
* Fix for counter of replies to Your posts in `"Favorites"`.
* Fix for running on `2--ch.ru`.
* `arhivach.cf`: fix for `/favs` and `/auth` pages.

[2018.6.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3012eff64be1c7bf080746c86a355738044f1b27/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3012eff64be1c7bf080746c86a355738044f1b27/src/Dollchan_Extension_Tools.es6.user.js)

* `"Form"` > `"Clear file names"` option is replaced with `"Form"` > `"[Don't change][Clear][Unixtime] file names"`. `"[Clear]"` makes the file name empty. `"[Unixtime]"` replaces the file name with a timecode like `1527837521516.jpg`.
* The `"deleted"` mark for deleted posts is now textual instead of css-pseudo-element, which makes it possible to search by the "deleted" word on a page.
* Fixed sauce search for `webm/mp4` files, now it searches by their preview.
* `"Images"` > `"Hide filenames"` option is replaced with `"Images"` > `"[Don't change][Original][Hide] filenames"`. `"[Original]"` replaces the contents of link with original file name (if exists in post). Too long names will be shortened using the ellipsis: `Shinku_Rozen_Ma...png`. `"[Original]"` also adds the `download` attribute, so when you download a file by link, it will be saved with the original name. `"[Hide]"` acts the same as the old `"Hide filenames"` option, replacing the link contents with the file extension without a name, and also adds the `download` attribute with an original file name.
* Ability to post same GIFs with `"Form"` > `"Ability to post duplicate images"` enabled.
* *2ch.hk*: support for new experimental engine in `/test/` and `/d/`.
* *Opera 12*: fixed svg-icons for deleting entries in `"Favorites"`.
* *Palemoon*: fixed preloading images and rarjpeg recognition.
* Fixed Kusaba boards, including `410chan.org` and others.
* Removed support for `krautchan.net`, `0chan.hk`.
* Added support for `kohlchan.net`.
* *2ch.hk*: increased the captcha size, fix for duplicated posts for thread updater in chrome extension.

[2018.4.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/src/Dollchan_Extension_Tools.es6.user.js)
