[Разрабатываемая версия](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js)

>
* New: Новая опция `Посты` > 'Стиль кнопок постов*'.
* Fix: Исправлен разворот картинок при включенной опции `Скачивать полные версии изображений*`.
* Fix: В хроме исправлен ресайзер текстового поля.
* New: Изменено отображение кнопок постов в текстовом формате.
* Fix: Исправление кода скрытия постов и применения спеллов.
* New: Новая опция: `Картинки` > `Уменьшать в экран большие изображения`.
* New: Опции, связанные с изображениями, вынесены в отдельную вкладку - `Картинки`.

[2013.7.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/435c8739e58d4cf9a4e4f0c596a159ec4070c181/Dollchan_Extension_Tools.user.js)

>
* Fix: В превью на 404-треды вместо вечной `Загрузка...` теперь сообщается `Тред не найден`.
* New: Новая опция: `Посты` > `Добавить кнопку обновления треда`. Кнопка появляется внизу треда.
* Fix: Исправлен спелл `#imgn` на бордах, где можно прикреплять более одного изображения. Раньше проверялось только первое.
* New: Ускорение работы спелла `#ihash`.
* New: Проверка принимаемых данных с серверана поврежденность.
* Fix: Улучшен разворот картинок `в посте` на некоторых бордах.
* New: Теперь код ошибки автоподгрузки будет оставаться в заголовке вкладки после фокусировки на ней.
* New: Убрана кнопка создания треда с панели скрипта. Добавлены кнопки создания треда и ответа в тред вверху и внизу страницы.
* New: Изменено содержимое вкладки `Инфо`.
* Fix: В хроме исправлена работа опции `Уведомления на рабочем столе`.
* New: Переход на следующую страницу при клавиатурной навигации с последнего треда, переход на предыдущую страницу при навигации назад с первого треда.
* New: Автоматическое определение шаблона коррекции времени. Добавлено [руководство](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/settings-time-ru).
* New: Скрытие поста или треда клавишей `H` при клавиатурной навигации.
* Fix: В опере исправлена проблема с постингом `.png`.
* Fix: Исправлена синхронизация скрытых тредов между вкладками.
* Fix: Исправлен с учетом `border` размер развернутых по центру картинок.
* Fix: Отключено действие опции `Автоматически закрывать уведомления` на окна редактирования настроек.

[2013.7.4](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/eca8ce51951468d532a45668e896a4ed73648c43/Dollchan_Extension_Tools.user.js)

>
* Fix: Отображение `Загрузки` при развороте сокращенных постов.
* Теперь скрипт не добавляет ютуб-ссылку с прикреплённых эмбэд объектов, если ссылка уже есть в сообщении поста.
* Рефакторинг кода ютуб-плеера. Спеллы `#video` и `#vauthor` ускорены и унифицированы.
* New: Добавлен спелл [#vauthor](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru), позволяющий скрывать посты с видео определённого автора. Опция `Ссылки` > `Загружать названия к YouTube-ссылкам*` должна быть включена.
* Теперь ютуб заголовки загружаются с паузой в 150мс + каждые 50 ссылок идёт пауза в 3 секунды.
* New: На `2ch.hk` добавлена кнопка каталога.
* Оптимизированы некоторые спеллы.
* New: Отображение прогрессбара при сохранении треда.
* Загрузка изображения повторно, если при первой попытке была ошибка.
* Fix: Улучшена загрузка капчи.
* New: Детектор вайпа переносами строк `whitespase` в спелле `#wipe`.
* Fix: На `7chan.org` и `4chon.net` исправлены парсеры тредов.
* Fix: На `krautchan.net` исправлена работа кнопки форматирования `code`.
* Fix: Исправлена проверка просмотренных постов.
* Fix: На `inach.org` исправлено раскрытие картинок.

[2013.5.29](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/fb47a7679b525e8ba03a6f5c1802883233f2002c/Dollchan_Extension_Tools.user.js)

>
* Fix: Исправлена навигация по >>/b/xxxxxx ссылкам.
* Fix: В превью постов исправлена работа youtube-плейера.
* New: Обновление карты ответов оп-поста при загрузке треда.
* New: Добавление пометок `[OP]` к ссылкам на оп-посты.
* Fix: Исправлено отправление постов с сажей.
* Fix: На `2ch.hk` исправлена загрузка капчи.
* New: Добавлена опция `Общее` > `Количество страниц, загружаемых по F5`.
* Fix: На `dobrochan.ru` исправлена работа автоподгрузки.
* Fix: Исправлен постинг с доски и раскрытие тредов.
* New: На `2ch.so` добавлены кнопки форматирования верхнего и нижнего индекса `sup` и `sub`.
* Fix: На `4chan.org` исправлена работа кнопки форматирования `code`.
* Fix: На `7chan.org` исправлен разворот картинок.
* Fix: На `choroychan.org` исправлен парсер youtube-ссылок.
* Fix: В Избранном исправлена работа кнопки `Правка`.

[2013.5.13](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/772b45f0afcd5652b3e34ee792d7c2298c5760df/Dollchan_Extension_Tools.user.js)

[2013.4.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/c094afe3a9e04c29938b4c63d3dda950a1795434/Dollchan_Extension_Tools.user.js)

[2013.1.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/f45e81e347dd2f2937f923e37cc0554d81dd42c3/Dollchan_Extension_Tools.user.js)

[2013.1.8](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/dcef7a6131db36adc770f1f38add31bbee0adbce/Dollchan_Extension_Tools.user.js)

[2012.12.10](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/fb309c98252e3b291af45857609d8a70fcfa173d/Dollchan_Extension_Tools.user.js)

[2012.11.20](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4845fc6ee3b40194565cb1008deadf0abf0d7f91/Dollchan_Extension_Tools.user.js)

[2012.11.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3fba0982fd3ceef00452445826b1e37d5e327534/Dollchan_Extension_Tools.user.js)

[2012.10.15](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1647549c1477a96dfafd4a0be387fe1fc9af3272/Dollchan_Extension_Tools.user.js)

[2012.10.8](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/98cdd2749f63529723782965bd8dbf742ee388cb/Dollchan_Extension_Tools.user.js)

[2012.9.24](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/40592aa7f5171a63a077adaa432a656e997addf9/Dollchan_Extension_Tools.user.js)

[2012.9.19](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/17fea20ab0f3a0f979f9826a120f2728558b68ad/Dollchan_Extension_Tools.user.js)

[2012.8.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4f64f2c8104b53fee22acc1afe59721b76e1a7b9/Dollchan_Extension_Tools.user.js)

[2012.8.11](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2bf8c0a7327da752b9b39299746db5b64527f6e6/Dollchan_Extension_Tools.user.js)

[2012.7.20](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7617be702fc1b71145238be976fc5e6cbe893fd7/Dollchan_Extension_Tools.user.js)

[2012.07.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/f3a4805655d43bf89d0435de643d3db999e20ad7/Dollchan_Extension_Tools.user.js)

[2012.07.6](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/0706c1265625fccd645765370437e5a8eddd14ef/Dollchan_Extension_Tools.user.js)