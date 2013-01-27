[[Read in english](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation-en)]

## Поддерживаемые браузеры

<h3 id="Firefox"><img alt="Firefox" src="http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17"></img> Mozilla Firefox</h3>

**Требования**: версия 8 и выше.

**Установка**:

1. Установите расширение [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/), либо [Scriptish](https://addons.mozilla.org/firefox/addon/scriptish/). **Для альфа-версий**: для нормальной работы скрипта установите разрабатываемые версии [Scriptish](https://github.com/scriptish/scriptish-nightlies/downloads) или [Greasemonkey](https://arantius.com/misc/gm-nightly/).

2. Кликните по ссылке со скриптом, либо скачайте и перетяните файл скрипта в браузер.

3. Подтвердите установку.
<hr>

<h3 id="Opera"><img alt="Opera" src="http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17"></img> Opera</h3>

**Требования**: версия 11.6 и выше.

**Установка**:

Способ 1:

1. Установите расширение [Violentmonkey](https://addons.opera.com/ru/extensions/details/violent-monkey/).

2. Кликните по ссылке со скриптом, либо скачайте и перетяните файл скрипта в браузер.

3. Подтвердите установку.

Способ 2:

1. Сохраните файл скрипта на жесткий диск.

2. Измените расширение скрипта с `.user.js` на `.js`.

3. Если вы еще не настроили папку с юзерскриптами: зайдите в настройки `(Ctrl + F12)` > `Расширенные` > `Содержимое` > выберите `Включить JavaScript` > `Настроить JavaScript`, укажите путь к папке.

4. Переместите файл со скриптом в эту папку.

5. Введите в адресной строке `opera:config#PersistentStorage|UserJSStorageQuota`, установите `User JS Storage Quota` равным `102400` и сохраните изменения.

6. Введите в адресной строке `opera:config#UserPrefs|UserJavaScriptonHTTPS`, включите `User JavaScript on HTTPS` и сохраните изменения.
<hr>

<h3 id="Chrome"><img alt="Chrome" src="http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17"></img> Google Chrome</h3>

**Установка**: 

Способ 1:

1. Установите расширение [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo). Если расширение не устанавливается, зайдите (либо выйдите) из вашего google-аккаунта.

2. Кликните по ссылке со скриптом.

3. Подтвердите установку.

Способ 2:

1. Сохраните файл скрипта на жесткий диск.

2. Убедитесь, что скрипт имеет расширение `.user.js`. Расширение вида `.user(1).js` недопустимо.

3. Введите в адресной строке `chrome://chrome/extensions/`, переместите туда файл скрипта, подтвердите. 

4. Также, можно вписать `--enable-easy-off-store-extension-install` в свойства ярлыка браузера.

<hr>

<h3 id="Safari"><img alt="Safari" src="http://rghost.net/38718425/image.png"></img> Safari</h3>

**Установка**:

1. Установите расширение [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz).

2. Нажмите на появившуюся кнопку на панели инструментов.

3. Выберите `Scripts` > `Dollchan Extension Tools` если у вас уже есть старая версия скрипта, либо `Scripts` > `Add new script`.

4. Скопируйте содержимое скрипта в появившееся текстовое поле ввода, при необходимости заменив предыдущее содержимое.

5. Нажмите кнопку `Save`.