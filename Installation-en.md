[[Read in Russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation)]

## ESNext and ES5 versions

What is the difference? Functionally, the ESNext version of Dollchan is no different from ES5.

ESNext means using a new standards of the JavaScript language, in which many useful features were implemented. Dollchan is developed using these new standards and specifications.

The ES5 version of Dollchan is obtained by compiling from ESNext, using [babel](https://babeljs.io/) to support older browsers.
It is expected that the ESNext version will work a little faster in new browsers because they support new language standards natively, and do not need the babel-emulation that is used in the compiled ES5 version.

## Supported browsers

<h3 id="Firefox">Mozilla Firefox</h3>

**Method 1 &mdash; version 56 and higher**:

1. Just install the [Firefox add-on](https://addons.mozilla.org/firefox/addon/dollchan_extension/).

**Method 2 &mdash; version 23 and higher**:

1. Install the Greasemonkey add-on for:

* [Firefox 57 and newer](https://addons.mozilla.org/firefox/addon/greasemonkey/)<br>
* [Firefox 56 and older](https://web.archive.org/web/20170925132124/https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/versions/)

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 3 &mdash; version 42 and higher**:

1. Install the [Violentmonkey](https://addons.mozilla.org/firefox/addon/violentmonkey/) add-on.

2. Click on the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js) link.

3. Press "Install" button.

**Method 3 &mdash; version 46 and higher**:

1. Install the [Tampermonkey](https://addons.mozilla.org/firefox/addon/tampermonkey/) add-on.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Chrome">Google Chrome</h3>

**Method 1**:

1. Install the [Violentmonkey](https://chrome.google.com/webstore/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag) add-on.

2. Click on the [script](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.user.js) link.

3. Press "Install" button.

**Method 2**:

1. Install the Tampermonkey extension for:

* [Stable Chrome releases](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
* [Beta/Dev/Canary Chrome releases](https://chrome.google.com/webstore/detail/tampermonkey-beta/gcalenpjmijncebpfijmoaglllgpjagf)

2. Install the [script](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js).

**Method 3**:

1. Download the [repository archive](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/archive/master.zip) and unpack it.

2. Go to the extensions page by typing `chrome://extensions/` in your browser's address bar.

3. Set the `"Developer's mode"` checkbox, press the `"Load unpacked extension"` button, set the path to `/extension/v3/` directory in unpacked archive and apply.

**If Сhrome freezes at animation of previews / new posts**

1. Go to `chrome://flags`.

2. Press `Ctrl+F`.

3. Search for the `#ignore-gpu-blacklist` string.

4. Press `Enable` button.
<hr>


<h3 id="Opera">Opera</h3>

**Requirements**: version 12.10 and higher.

**Method 1 &mdash; Opera 33 and higher**:

1. Install the [Tampermonkey Beta](https://addons.opera.com/en/extensions/details/tampermonkey-beta/) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 2 &mdash; Opera 12 and higher**:

1. Install the [Violentmonkey](https://addons.opera.com/en/extensions/details/violent-monkey/) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js). For Opera 12 use Dollchan script versions released before 2026. Opera 12 support has been discontinued in newer versions.

**Method 3 &mdash; Opera 12 only** (use Dollchan versions before 2026):

1. Save the script file to your hard disk.

2. Change file extension from `.user.js` to `.js`.

3. If you haven't already set your userscripts folder, go to `(Ctrl+F12)` > `Advanced` > `Content` > set `Enable JavaScript` > `JavaScript Options ` > specify the path to the userscripts folder.

4. Move the script file to that folder.

5. Paste `opera:config#PersistentStorage|UserJSStorageQuota` into the address bar, set `User JavaScript on HTTPS` to `1024000` and save your settings.

6. Paste `opera:config#UserPrefs|UserJavaScriptonHTTPS` into the address bar, enable `User JavaScript on HTTPS` and save your settings.

**Method 4**:

1. Download the [repository archive](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/archive/master.zip) and unpack it.

2. Go to the extensions page by pressing `Ctrl+Shift+E`.

3. Set the `"Developer's mode"` checkbox, press the `"Load unpacked extension"` button, set the path to `/extension/v3/` directory in unpacked archive and apply.
<hr>


<h3 id="Edge">Microsoft Edge</h3>

**Requirements**: version 14 and higher.

1. Install the [Tampermonkey](https://www.microsoft.com/store/apps/9NBLGGH5162S) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Safari">Safari</h3>

1. Install the [Tampermonkey](https://safari.tampermonkey.net/tampermonkey.safariextz) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Maxthon">Maxthon</h3>

1. Install the [Violentmonkey](http://extension.maxthon.com/detail/index.php?view_id=1680&category_id=#) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="PaleMoon">Pale Moon</h3>

1. Install the [Greasemonkey](https://github.com/janekptacijarabaci/greasemonkey/releases) add-on. Install from this link, not from the official site!

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="TorBrowser">Tor Browser</h3>

**Requirements**: version 7 and higher.

1. Install the [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/) add-on.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

3. Go to browser settings by typing `about:config`.

4. Set `browser.privatebrowsing.autostart = false`.