## Поддерживаемые браузеры

### ![Firefox](http://www.freedollchan.org/_/rsrc/1292779097376/scripts/Firefox_icn.png?height=17&width=17) Mozilla Firefox

**Требования**: версия 3.5 и выше.

**Установка**:

1. Установите расширение [Greasemonkey](https://addons.mozilla.org/firefox/addon/greasemonkey/), либо [Scriptish](https://addons.mozilla.org/firefox/addon/scriptish/) (Firefox 4+).

2. Установите скрипт, нажав по ссылке, либо скачайте и перетяните файл скрипта в браузер, после чего подтвердите.

**Удаление настроек**: просто удалить скрипт из Greasemonkey/Scriptish. Либо, опционально, набрать в адресной строке `about:config`, сделать поиск по DESU, и сбросить найденное.

### ![Opera](http://www.freedollchan.org/_/rsrc/1292779097377/scripts/Opera_icn.png?height=17&width=17) Opera

**Требования**: версия 9.6 и выше.

**Установка**:

1. Сохраните по ссылке файл скрипта на жесткий диск.

2. Измените расширение скрипта с `.user.js` на `.js`.

3. Если вы еще не настроили папку с юзерскриптами: зайдите в настройки `(Ctrl + F12)` > `Расширенные` > `Содержимое` > `Включить JavaScript` > `Настроить JavaScript`, укажите путь к папке.

4. Переместите файл со скриптом в эту папку.

5. Для версий 10.60, и выше! Если вы хотите, чтобы была возможность сохранять глобальные настройки длля всех имиджбордов – введите в адресную строку `opera:config`, и установите `User JS Storage Quota` (находится по поиску) равным `102400`.

6. Для работы скрипта на https:// ресурсах введите в адресную строку `opera:config` > `User JavaScript on HTTPS`, установите галочку.

**Удаление настроек**: удалить записи для посещаемых борд, введя в адресной строке `opera:webstorage`.

### ![Chrome](http://www.freedollchan.org/_/rsrc/1292779097369/scripts/Chrome_icn%20-%20%D0%BA%D0%BE%D0%BF%D0%B8%D1%8F.png?height=17&width=17) Google Chrome

**Требования**: версия 5.0 и выше. Для нормальной работы скрипта на системах под управлением Windows требуется включенный `explorer.exe`<sup>[Что это?](http://www.securitylab.ru/processinfo/265682.php)</sup>. См [#188](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/issues/188) и [#186](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/issues/186).

**Установка**: установите скрипт, нажав по ссылке, либо перетяните файл скрипта в браузер и подтвердите.

Для Canary, Beta build:

1. Сохраните по ссылке файл скрипта на жесткий диск.
2. Зайдите на страницу ваших расширений, введя  в адресной строке `chrome://chrome/extensions/`
3. Переместите файл скрипта на страницу, подтвердите.

Так же можно вписать в свойства ярлыка `--enable-easy-off-store-extension-install`

**Удаление настроек**: просто удалить скрипт из списка расширений – `Инструменты` > `Расширения`. Либо опционально, `(Ctrl + Shift + I)` > `Resources` > удалить из Local Storage найденные DESU записи.

### ![Safari](http://rghost.net/38718425/image.png) Safari

**Установка**:

1. Установите расширение [NinjaKit](http://ss-o.net/safari/extension/NinjaKit.safariextz).

2. Нажмите на появившуюся кнопку на панели инструментов.

3. Выберите `Scripts` > `Dollchan Extension Tools` если у вас уже есть старая версия скрипта, либо `Scripts` > `Add new script`.

4. Скопируйте содержимое скрипта в появившееся текстовое поле ввода, при необходимости заменив предыдущее содержимое.

5. Нажмите кнопку `Save`.

**Удаление настроек**: `(Option + Command + I)` > `Ресурсы` > удалить из `Локальная память` найденные DESU записи. 