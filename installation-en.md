[[Read in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation-ru)]

## Supported browsers

### ![Firefox](http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17) Mozilla Firefox

**Requirements**: version 4 and higher.

**Installation**:

1. Install [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/), or [Scriptish](https://addons.mozilla.org/firefox/addon/scriptish/) extension. **For alpha versions**: development versions of [Scriptish](https://github.com/scriptish/scriptish-nightlies/downloads) or [Greasemonkey](https://arantius.com/misc/gm-nightly/greasemonkey-2012.09.17.nightly.xpi).

2. Install the script by clicking on the link, or drag its file into your browser.

**Settings deleting**: remove the script from Greasemonkey/Scriptish and reinstall. Or paste `about:config` into the address bar, do a search on `DESU`, and reset what was found.
<hr>

### ![Opera](http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17) Opera

**Requirements**: version 11 and higher.

**Installation**:

1. Save the script file into your hard disk.

2. Rename file extension from `.user.js` to `.js`.

3. If you haven't set your user scripts folder: go to `(Ctrl + F12)` > `Advanced` > `Content` > set `Enable JavaScript` > `JavaScript Options ` > specify the path to the user scripts folder.

4. Move the script file into this folder.

5. Paste `opera:config#PersistentStorage|UserJSStorageQuota` into the address bar, set `User JavaScript on HTTPS` to `1024000`, and save your settings.

5. Paste `opera:config#UserPrefs|UserJavaScriptonHTTPS` into the address bar, enable `User JavaScript on HTTPS` and save your settings.

**Settings deleting**: Paste `opera:webstorage` into the address bar and remove all storage entries.
<hr>

### ![Chrome](http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17) Google Chrome

**Requirements**: version 5.0 and higher.

**Installation**:

1. Save the script file into your hard disk.

2. Make sure that the file has `.user.js` extension. The extension like `.user(1).js` is unacceptable.

3. Paste `chrome://chrome/extensions/` into the address bar, drag the file into this page.

Also you can set `--enable-easy-off-store-extension-install` in the browser shortcut properties.

**Settings deleting**: Paste `chrome://chrome/extensions/` into the address bar, remove the script and reinstall. Or optionally, `(Ctrl + Shift + I)` > `Resources` > remove from `Local Storage` all `DESU` entries.

### ![Safari](http://rghost.net/38718425/image.png) Safari

**Installation**:

1. Install [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz) extension.

2. Click the button that appears on the toolbar.

3. Set `Scripts` > `Dollchan Extension Tools` if you already have an older script version, or `Scripts` > `Add new script`.

4. Copy the script file contents into the text field. If necessary, replace the previous contents.

5. Click `Save`.

**Settings deleting**: `(Option + Command + I)` > `Resources` > remove from `Local memory` all `DESU` entries. 