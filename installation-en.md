## Supported browsers

### ![Firefox](http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17) Mozilla Firefox

**Requirements**: version 4 and higher.

**Installation**:

1. Install [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/), or [Scriptish](https://addons.mozilla.org/firefox/addon/scriptish/). **For alpha versions**: development versions of [Scriptish](https://github.com/scriptish/scriptish-nightlies/downloads) or [Greasemonkey](https://arantius.com/misc/gm-nightly/greasemonkey-2012.09.17.nightly.xpi)

2. Install Dollchan Extension by clicking on the link, or drag it into browser.

**Settings deleting**: remove the script from Greasemonkey/Scriptish and reinstall. Or type `about:config` in the address bar, do a search on `DESU`, and reset what was found.
<hr>

### ![Opera](http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17) Opera

**Requirements**: version 11 and higher.

**Installation**:

1. Save the script file to your hard disk.

2. Rename file extension from `.user.js` to `.js`.

3. If you haven't set your userscripts folder: go to `(Ctrl + F12)` > `Advanced` > `Content` > set `Enable JavaScript` > `JavaScript Options ` > specify the path to userscripts folder.

4. Move the script file into this folder.

5. Set `1024000` in [User JS Storage Quota](opera:config#PersistentStorage|UserJSStorageQuota) and save your settings.

5. Enable [User JavaScript on HTTPS](opera:config#UserPrefs|UserJavaScriptonHTTPS) and save your settings.

**Settings deleting**: go to [opera:webstorage](opera:webstorage) and remove all entries.
<hr>
### ![Chrome](http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17) Google Chrome

**Требования**: версия 5.0 и выше.

**Установка**: 

1. Сохраните файл скрипта на жесткий диск.

2. Убедитесь, что скрипт имеет расширение `.user.js`. Расширение вида `.user(1).js` недопустимо.

3. Зайдите на страницу ваших расширений, введя  в адресной строке `chrome://chrome/extensions/`

4. Переместите файл скрипта на страницу, подтвердите.

Так же, можно вписать в свойства ярлыка браузера `--enable-easy-off-store-extension-install`

**Удаление настроек**: просто удалить скрипт из списка расширений – `Инструменты` > `Расширения`. Либо опционально, `(Ctrl + Shift + I)` > `Resources` > удалить из Local Storage найденные DESU записи.

### ![Safari](http://rghost.net/38718425/image.png) Safari

**Установка**:

1. Установите расширение [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz).

2. Нажмите на появившуюся кнопку на панели инструментов.

3. Выберите `Scripts` > `Dollchan Extension Tools` если у вас уже есть старая версия скрипта, либо `Scripts` > `Add new script`.

4. Скопируйте содержимое скрипта в появившееся текстовое поле ввода, при необходимости заменив предыдущее содержимое.

5. Нажмите кнопку `Save`.

**Удаление настроек**: `(Option + Command + I)` > `Ресурсы` > удалить из `Локальная память` найденные DESU записи. 