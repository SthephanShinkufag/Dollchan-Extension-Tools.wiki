[[Read in english](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation-en)]

## Поддерживаемые браузеры

### ![Firefox](http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17) Mozilla Firefox

**Требования**: версия 4 и выше.

**Установка**:

1. Установите расширение [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/), либо [Scriptish](https://addons.mozilla.org/firefox/addon/scriptish/). **Для альфа-версий**: для нормальной работы скрипта установите разрабатываемые версии [Scriptish](https://github.com/scriptish/scriptish-nightlies/downloads) или [Greasemonkey](https://arantius.com/misc/gm-nightly/greasemonkey-2012.09.17.nightly.xpi).

2. Установите скрипт, нажав по ссылке, либо скачайте и перетяните файл скрипта в браузер, после чего подтвердите.

**Удаление настроек**: удалить скрипт из Greasemonkey/Scriptish и установить заново. Либо, опционально, набрать в адресной строке `about:config`, сделать поиск по `DESU`, и сбросить найденные записи.
<hr>

### ![Opera](http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17) Opera

**Требования**: версия 11 и выше.

**Установка**:

1. Сохраните файл скрипта на жесткий диск.

2. Измените расширение скрипта с `.user.js` на `.js`.

3. Если вы еще не настроили папку с юзерскриптами: зайдите в настройки `(Ctrl + F12)` > `Расширенные` > `Содержимое` > выберите `Включить JavaScript` > `Настроить JavaScript`, укажите путь к папке.

4. Переместите файл со скриптом в эту папку.

5. Введите в адресной строке `opera:config#PersistentStorage|UserJSStorageQuota`, установите `User JS Storage Quota` равным `102400` и сохраните изменения.

6. Введите в адресной строке `opera:config#UserPrefs|UserJavaScriptonHTTPS`, включите `User JavaScript on HTTPS` и сохраните изменения.

**Удаление настроек**: введите в адресной строке `opera:webstorage`, и удалите записи для посещенных имиджордов.
<hr>

### ![Chrome](http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17) Google Chrome

**Требования**: версия 5.0 и выше.

**Установка**: 

1. Сохраните файл скрипта на жесткий диск.

2. Убедитесь, что скрипт имеет расширение `.user.js`. Расширение вида `.user(1).js` недопустимо.

3. Введите в адресной строке `chrome://chrome/extensions/`, переместите туда файл скрипта, подтвердите.

Также, можно вписать `--enable-easy-off-store-extension-install` в свойства ярлыка браузера.

**Удаление настроек**: Введите в адресной строке `chrome://chrome/extensions/`, удалите скрипт и установите заново. Либо опционально, `(Ctrl + Shift + I)` > `Resources` > удалить из `Local Storage` найденные `DESU` записи.

### ![Safari](http://rghost.net/38718425/image.png) Safari

**Установка**:

1. Установите расширение [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz).

2. Нажмите на появившуюся кнопку на панели инструментов.

3. Выберите `Scripts` > `Dollchan Extension Tools` если у вас уже есть старая версия скрипта, либо `Scripts` > `Add new script`.

4. Скопируйте содержимое скрипта в появившееся текстовое поле ввода, при необходимости заменив предыдущее содержимое.

5. Нажмите кнопку `Save`.

**Удаление настроек**: `(Option + Command + I)` > `Ресурсы` > удалить из `Локальная память` найденные `DESU` записи. 