[[Read in english](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation-en)]

## Поддерживаемые браузеры

<h3 id="Firefox"><img alt="Firefox" src="http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17"></img> Mozilla Firefox</h3>

**Требования**: версия 8 и выше.

**Установка**:

1. Установите расширение [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/). **Для альфа-версий (Firefox Nightly)**: установите разрабатываемую версию [Greasemonkey](https://arantius.com/misc/gm-nightly/).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>

<h3 id="Chrome"><img alt="Chrome" src="http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17"></img> Google Chrome</h3>

**Установка**: 

Способ 1:

Установите [скрипт в виде расширения](https://chrome.google.com/webstore/detail/dollchan-extension-tools/ipnoalfffblkaodfmipjjgkfbgcfadad).

Способ 2:

1. Создайте папку `Chrome`.

2. Сохраните туда ваш файл [скрипта](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js) (расширение имени должно быть `.user.js`).

3. Сохраните туда файлы [manifest.json](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/manifest.json), [16.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/16.png), [32.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/32.png), [48.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/48.png), [128.png](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/Chrome/128.png).

4. Зайдите в браузере на страницу ваших расширений, набрав в адресной строке `chrome://extensions/`. Установите галочку `Режим разработчика`, нажмите кнопку `Загрузить распакованной расширение`, укажите путь к папке, подтвердите.

<hr>

<h3 id="Opera"><img alt="Opera" src="http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17"></img> Opera</h3>

**Установка**:

Способ 1:

Требования: версия 12 и выше.

1. Установите расширение [Violentmonkey](https://addons.opera.com/ru/extensions/details/violent-monkey/).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

Способ 2:

Требования: версия 11.6 и выше.

1. Сохраните файл скрипта на жесткий диск.

2. Измените расширение скрипта с `.user.js` на `.js`.

3. Если вы еще не настроили папку с юзерскриптами: зайдите в настройки `(Ctrl + F12)` > `Расширенные` > `Содержимое` > выберите `Включить JavaScript` > `Настроить JavaScript`, укажите путь к папке.

4. Переместите файл со скриптом в эту папку.

5. Введите в адресной строке `opera:config#PersistentStorage|UserJSStorageQuota`, установите `User JS Storage Quota` равным `102400` и сохраните изменения.

6. Введите в адресной строке `opera:config#UserPrefs|UserJavaScriptonHTTPS`, включите `User JavaScript on HTTPS` и сохраните изменения.
<hr>

<h3 id="Safari"><img alt="Safari" src="http://rghost.net/38718425/image.png"></img> Safari</h3>

**Установка**:

1. Установите расширение [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz).

2. Нажмите на появившуюся кнопку на панели инструментов.

3. Выберите `Scripts` > `Dollchan Extension Tools` если у вас уже есть старая версия скрипта, либо `Scripts` > `Add new script`.

4. Скопируйте содержимое скрипта в появившееся текстовое поле ввода, при необходимости заменив предыдущее содержимое.

5. Нажмите кнопку `Save`.