[[Read in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation)]

## Supported browsers

<h3 id="Firefox">Mozilla Firefox</h3>

**Requirements**: version 19 and higher.

1. Install Greasemonkey extension for:
>
[Firefox 29 and newer](https://addons.mozilla.org/firefox/addon/greasemonkey/)<br>
[Firefox 28 and older](https://addons.mozilla.org/firefox/addon/greasemonkey/versions/)<br>
[Firefox Nightly](https://arantius.com/misc/gm-nightly/)

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>

<h3 id="Chrome">Google Chrome</h3>

**Method 1**:

1. Just install [script as extension](https://chrome.google.com/webstore/detail/dollchan-extension-tools/ipnoalfffblkaodfmipjjgkfbgcfadad).

**Method 2**:

1. Install [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) extension. For Beta, Dev and Canary Chrome releases install [Tampermonkey BETA](https://chrome.google.com/webstore/detail/tampermonkey-beta/gcalenpjmijncebpfijmoaglllgpjagf)

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 3**:

1. Create new `Chrome` directory at your local disc.

2. Save [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js) file (with extension `.user.js`) into that directory.

3.  Save [manifest.json](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/manifest.json), [16.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/16.png), [32.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/32.png), [48.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/48.png), [128.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/128.png) files into that directory.

4. Go to extensions page by typing `chrome://extensions/` in address bar of your browser.

5. Set `Developer's mode` checkbox, press `Load unpacked extension` button, set path to your directory and apply.

**If Сhrome freezes at animation of previews / new posts**

1. Go to `chrome://flags`.

2. Press `ctrl+F`.

3. Enter a search by `#ignore-gpu-blacklist`.

4. Press `Enable` button.
<hr>

<h3 id="Opera">Opera</h3>

**Requirements**: version 12.10 and higher.

**Method 1 &mdash; Opera 33 and higher**:

1. Install [Tampermonkey Beta](https://addons.opera.com/en/extensions/details/tampermonkey-beta/) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 2 &mdash; Opera 12...33**:

1. Install [Violentmonkey](https://addons.opera.com/en/extensions/details/violent-monkey/) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 3 &mdash; Opera 12 only**:

1. Save the script file into your hard disk.

2. Rename file extension from `.user.js` to `.js`.

3. If you haven't set your user scripts folder: go to `(Ctrl + F12)` > `Advanced` > `Content` > set `Enable JavaScript` > `JavaScript Options ` > specify the path to the user scripts folder.

4. Move the script file into this folder.

5. Paste `opera:config#PersistentStorage|UserJSStorageQuota` into the address bar, set `User JavaScript on HTTPS` to `1024000`, and save your settings.

6. Paste `opera:config#UserPrefs|UserJavaScriptonHTTPS` into the address bar, enable `User JavaScript on HTTPS` and save your settings.
<hr>

<h3 id="Safari">Safari</h3>

**Method 1**:

1. Install [Tampermonkey](https://safari.tampermonkey.net/tampermonkey.safariextz) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Method 2**:

1. Install [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz) extension.

2. Click the button that appears on the toolbar.

3. Set `Scripts` > `Dollchan Extension Tools` if you already have an older script version, or `Scripts` > `Add new script`.

4. Copy the script file contents into the text field. If necessary, replace the previous contents.

5. Click `Save`.
<hr>

<h3 id="Maxthon">Maxthon</h3>

1. Install [Violentmonkey](http://extension.maxthon.com/detail/index.php?view_id=1680&category_id=#) extension.

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>

<h3 id="PaleMoon">Pale Moon</h3>

1. Install [Greasemonkey](https://addons.mozilla.org/firefox/downloads/file/477129/greasemonkey-3.9beta2-fx.xpi) extension. Install from this link, not from official site!

2. Install the [script](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).