[[Read in English](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation-en)]

## ESNext и ES5 версии

В чем же отличие? Функционально ESNext-версия Dollchan ничем не отличается от ES5.

ESNext обозначает использование новой версии языка JavaScript, в которой было реализовано множество полезных особенностей. Dollchan разрабатывается с учётом этих новых стандартов и спецификаций.

ES5-версия Dollchan получается путем компиляции из ESNext, с использованием [babel](https://babeljs.io/) для поддержки старых браузеров.
Ожидаемо, что ESNext-версия в новых браузерах будет работать чуть быстрее из-за того, что новые браузеры поддерживают новые языковые стандарты, и не нуждаются в babel-эмуляции, которая используется в скомпилированной ES5-версии.

## Поддерживаемые браузеры

<h3 id="Firefox">Mozilla Firefox</h3>

**Способ 1 &mdash; версия 56 и выше**:

1. Установите [Firefox add-on](https://addons.mozilla.org/ru/firefox/addon/dollchan_extension/).

**Способ 2 &mdash; версия 23 и выше**:

1. Установите дополнение Greasemonkey для:

* [Firefox 57 и выше](https://addons.mozilla.org/ru/firefox/addon/greasemonkey/)
* [Firefox 56 и ниже](https://web.archive.org/web/20170925132124/https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/versions/)

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Способ 3 &mdash; версия 42 и выше**:

1. Установите дополнение [Violentmonkey](https://addons.mozilla.org/ru/firefox/addon/violentmonkey/).

2. Кликните по ссылке со [скриптом](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

3. Нажмите "Установить".

**Способ 3 &mdash; версия 46 и выше**:

1. Установите дополнение [Tampermonkey](https://addons.mozilla.org/ru/firefox/addon/tampermonkey/).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Chrome">Google Chrome</h3>

**Способ 1**:

1. Установите расширение [Violentmonkey](https://chrome.google.com/webstore/detail/violentmonkey/jinjaccalgkegednnccohejagnlnfdag).

2. Кликните по ссылке со [скриптом](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js).

3. Нажмите "Установить".

**Способ 2**:

1. Установите расширение Tampermonkey для:

* [Chrome обычных релизов](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo).
* [Chrome Beta/Dev/Canary релизов](https://chrome.google.com/webstore/detail/tampermonkey-beta/gcalenpjmijncebpfijmoaglllgpjagf).

2. Установите [скрипт](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.user.js).

**Способ 3**:

1. Скачайте [архив с репозиторием](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/archive/master.zip), распакуйте его.

2. Зайдите в браузере на страницу ваших расширений, набрав в адресной строке `chrome://extensions/`

3. Установите галочку `"Режим разработчика"`, нажмите кнопку `"Загрузить распакованное расширение"`, укажите путь к папке `/extension/v3/` в распакованном архиве, подтвердите.

**Если в хроме тормоза при анимации превью / новых постов**

1. Зайдите в `chrome://flags`.

2. Нажмите `Ctrl+F`.

3. Введите в поиск `#ignore-gpu-blacklist`.

4. Нажмите `Enable/Включить`.
<hr>


<h3 id="Opera">Opera</h3>

**Способ 1 &mdash; Opera 33 и выше**:

1. Установите расширение [Tampermonkey Beta](https://addons.opera.com/ru/extensions/details/tampermonkey-beta/)

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

**Способ 2 &mdash; Opera 12 и выше**:

1. Установите расширение [Violentmonkey](https://addons.opera.com/ru/extensions/details/violent-monkey/).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js). Используйте версии Dollchan, выпущенные до 2026 года. В новых версиях поддержка Оперы 12 прекращена.

**Способ 3 &mdash; только Opera 12** (используйте версии Dollchan, выпущенные до 2026 года):

1. Сохраните файл скрипта на жесткий диск.

2. Измените расширение скрипта с `.user.js` на `.js`.

3. Если вы еще не настроили папку с юзерскриптами: зайдите в настройки `(Ctrl+F12)` > `Расширенные` > `Содержимое` > выберите `Включить JavaScript` > `Настроить JavaScript`, укажите путь к папке.

4. Переместите файл со скриптом в эту папку.

5. Введите в адресной строке `opera:config#PersistentStorage|UserJSStorageQuota`, установите `User JS Storage Quota` равным `102400` и сохраните изменения.

6. Введите в адресной строке `opera:config#UserPrefs|UserJavaScriptonHTTPS`, включите `User JavaScript on HTTPS` и сохраните изменения.

**Способ 4**:

1. Скачайте [архив с репозиторием](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/archive/master.zip), распакуйте его.

2. Зайдите в браузере на страницу ваших расширений, нажав `Ctrl+Shift+E`.

3. Установите галочку `"Режим разработчика"`, нажмите кнопку `"Загрузить распакованное расширение"`, укажите путь к папке `/extension/v3/` в распакованном архиве, подтвердите.
<hr>


<h3 id="Edge">Microsoft Edge</h3>

**Требования**: версия 14 и выше.

1. Установите расширение [Tampermonkey](https://www.microsoft.com/store/apps/9NBLGGH5162S).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Safari">Safari</h3>

1. Установите расширение [Tampermonkey](https://safari.tampermonkey.net/tampermonkey.safariextz).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="Maxthon">Maxthon</h3>

1. Установите расширение [Violentmonkey](http://extension.maxthon.com/detail/index.php?view_id=1680&category_id=#).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="PaleMoon">Pale Moon</h3>

1. Установите дополнение [Greasemonkey](https://github.com/janekptacijarabaci/greasemonkey/releases) (ставьте по этой ссылке, а не с официальной страницы).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).
<hr>


<h3 id="TorBrowser">Tor Browser</h3>

**Требования**: версия 7 и выше.

1. Установите дополнение [Greasemonkey](https://addons.mozilla.org/ru/firefox/addon/greasemonkey/).

2. Установите [скрипт](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js).

3. Зайдите в настройки, набрав в адресной строке `about:config`.

4. Задайте `browser.privatebrowsing.autostart = false`.