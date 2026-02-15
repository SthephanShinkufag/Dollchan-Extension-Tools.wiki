[[Read in English](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/versions-en)]

[Разрабатываемая ESNext версия](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js): Firefox 77+, Chrome 85+, Opera 71+<br>
[Разрабатываемая ES5 версия](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js) : для старых браузеров (Firefox 23-76, Chrome <85, Opera 12-70)

* Поддержка Youtube Shorts ссылок.
* Исправлена работа на имибждордах со встроенным Dollchan скриптом. Теперь он блокируется.
* Ссылки "[Создать тред]", "[Ответ]", "[Получить новые посты]" преобразованы в кнопки.
* `2ch`: добавлены новые домены, исправлены картинки-спойлеры, стикеры, растягивание постов по ширине.
* Исправления в работе на бордах с vichan движком, исправления для `8kun.top`, `rf.dobrochan.net`, `nichan.net`, `deada.ch`, `lainchan.org`. Баг с отправкой постов в Greasemonkey/Расширении (ошибка referrer) пока не исправлен.
* Исправления в работе `arhivach.vc`, `aoba.me`, `014chan.org`, `bulochka.org`, `ponyach.com`, `warosu.org`.
* `4chan`: исправлен апдейтер тредов.
* `2ch`, `4chan`: в меню скрытия добавлена опция "Скрывать по id постера". Добавлен спелл `#uid()` для скрытия по id постера.
* `kohlchan.net`: исправлено раскрытие видео в постах.
* Поддержка AVIF изображений.
* При нажатии на кнопку "Очистить" в Избранном теперь удаляются только 404 треды (треды удалялись при ошибке подключения).
* Исправлена работа в Violentmonkey.

[2024.9.16.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d2abe2255784d164b2d849d35de33b4a2988d275/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d2abe2255784d164b2d849d35de33b4a2988d275/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan_extension/versions/?page=1#version-24.9.16.0)

* `2ch.hk`: исправлена капча.
* `kohlchan.net`: исправлено раскрытие видео.
* `rf.dobrochan.net`: исправлено проигрывание видео.
* Поддержка `ivchan.net` (архив старого доброчана).
* `4chan.org`: исправлены флажки в скачанных тредах, автозамена `is2.4chan.org` на `i.4cdn.org` в адресах.

[2023.9.19.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6290205a7df67343d0e54156b9d9fdf021f240a3/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6290205a7df67343d0e54156b9d9fdf021f240a3/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan_extension/versions/?page=1#version-23.9.19.0)

* `4chan.org`: исправлена работа в Tampermonkey.
* `8kun.top`: исправлен постинг без картинок.
* `dollchan.net`: исправлена работа с пасскодами.
* `rf.dobrochan.net`: исправлена работа капчи, кнопки ответа, кнопок разметки.
* `2ch.hk`: исправлена очистка стикеров после отправки поста.
* `arhivach`: добавлен новый домен, исправлена работа в сохранённых тредах.
* `endchan`: добавлены новые домены, исправлен постинг.
* `ii.yakuji.moe`: Добавлена поддержка.
* Поддержка .mov, .jfif файлов.
* Исправлен ресайз окон настроек, Избранного, etc.
* Исправлена работа спеллов на досках без имени (как на arhivach.top). Пример: `#img[,54631]`.

[2022.12.5.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e056733ce29371d25bcbf8bf12ed86221d175b71/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e056733ce29371d25bcbf8bf12ed86221d175b71/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-22.12.5.0)

* Избранное: кнопка "Очистить" теперь также обновляет счётчики постов, исправлена работа кнопки "Обновить" для бесконечных тредов, исправлены счётчики новых постов, исправлен вертикальный скролл.
* Исправлен поиск картинок в Google.
* Подсветка кнопок на панели.
* `4chan.org`: Исправлена загрузка картинок кликом по названию.
* `kohlchan.net`: Исправлено прикрепление картинок в Firefox + Tampermonkey.

[2022.11.8.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/70b488084eb9fbfc9a69f0d917b4a503f1a66247/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/70b488084eb9fbfc9a69f0d917b4a503f1a66247/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-22.11.8.0)

* Новый стиль - розовый. `"Общее"` > `"[Gradient pink] Стиль Dollchan"`.
* Violentmonkey: исправлено скачивание всего треда и всех картинок, исправлена предзагрузка картинок, исправлен фавикон на 4chan.
* `2ch.hk`: исправлена работа (и стили) в сохранённых тредах, отключено родное антивайп-скрытие.
* `4chan.org`: посты скрывались после репорта (исправлено).
* Счётчик постящих (для 2ch.hk и 4chan.org) теперь отображается на панели Dollchan сразу при загрузке, а не после обновления треда.

[2022.10.31.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8f689bf1672d3f67309d25a4a990093397ed258f/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8f689bf1672d3f67309d25a4a990093397ed258f/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-22.10.31.0)

* `2ch.hk`: Исправлена работа капчи, добавлен таймер, исправлены родные счётчики постов/картинок/постеров.
* `4chan.org`: Добавлена опция "Жалоба на пост" в меню кнопки быстрого ответа.
* `kohlchan.net`: Исправлено раскрытие картинок в постах.
* Новая опция: `"Общее"` > `"Папки досок в окне Избранного"`. Отключение убирает заголовки с названиями досок.
* Новая опция: `"Картинки"` > `"макс. размер раскрытия (px)"`. Ограничивает размер при масштабировании.
* Теперь под раскрытой по центру картинкой отображается масштаб в процентах, если её отмасштабировать.
* Исправлена проверка обновлений в Violentmonkey.
* Исправлено меню поиска картинок при включённой предзагрузке.
* Исправлено добавление плеера к vocaroo-ссылкам.
* Исправлена работа на TinyIB движках (`spirech.org`, `cyber2ch.com`, etc).
* Исправлена кнопка апдейтера тредов на панели, изменён стиль счётчиков.

[2022.10.23.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3cf5bade60c693838884695bcc8cd8065a7da334/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3cf5bade60c693838884695bcc8cd8065a7da334/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-22.10.23.0)

* Исправлено сохранение настроек при нескольких открытых вкладках.
* Теперь опция `"Фильтры"` > `"Сортировать спеллы и удалять дубликаты"` сортирует спеллы по доскам и тредам.
* Исправлен спелл `#ihash`. Прошлые спеллы ihash будут недействительны, так как хеши генерируются уже другие.
* Исправлена опция "Показывать только OP в списке тредов".
* Исправлено пропадание формы ответа при ошибке отправки поста.
* Исправлена ошибка Referrer на vichan бордах.
* `arhivach.ng`: исправлена работа.
* `2ch.hk`: поддержка зеркала `2ch.life` и движка beta, исправлены превьюшки постов в архивных тредах.
* `kohlchan.net`: исправлен постинг, в т.ч. с oekaki, исправлено раскрытие и просмотр видео, исправлено зеракло kohlchan.top.
* `4chan.org`: исправлен постинг с пасскодом, исправлены флаги, иконки и цвет colorID в загруженных постах, принудительный ввод капчи английской раскладкой, исправлена загрузка тредов в Violentmonkey.
* `rfch.rocks`: исправлена форма ответа.
* Chrome: исправлено добавление файлов через `Ctrl+V` в текстовое поле. В Firefox эта фича не работает.
* Поддержка менеджера скриптов [FireMonkey](https://addons.mozilla.org/firefox/addon/firemonkey/).

[2021.7.6.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b289964b45ee985f9521bef73b6138f400252840/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b289964b45ee985f9521bef73b6138f400252840/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-21.7.6.0)

* `4chan.org`: поддержка новой капчи.
* `2ch.hk`: поддержка новой капчи.
* Возможность добавлять комментарии в спеллах (или временно закомменчивать ненужные спеллы). [Пример](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/commit/b6c5ca66c8eaebe624f790a5fcd71227850f1f15#commitcomment-52778792).
* Лишние переносы строки теперь удаляются при цитировании текста.
* Отображение названия треда в имени скачанного .tar архива.
* `kohlchan.net`: Исправлены имена картинок при включённой предзагрузке, время в подгруженных постах, unix-timestamp имена файлов.
* Теперь кнопка поиска картинок выдаёт ссылки на скачивание картинки: 1) с оригинальным именем; 2) для webm - с именем, полученным из метаданных (при включённой опции `"Картинки"` > `"Получать названия WebM из метаданных"`); 3) с номером, выданным доской.
* Метаданные, загруженные из webm, теперь выделяются жёлтым цветом.

[2021.4.1.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6f24df179aa6698a3524a765a961059e12dc000b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6f24df179aa6698a3524a765a961059e12dc000b/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-21.4.1.0)

* `kohlchan.net`: Исправлена работа с капчей, отключен встроенный апдейтер тредов, исправлено ошибочное создание треда при быстром ответе, поддержка onion адресов, исправлены кнопки текстовой разметки, исправлено удаление постов.
* `2ch.hk`: Исправлена невидимая капча, исправлена работа лайков/дизлайков, исправлена работа с архивными и удалёнными тредами в "Избранном", использование обычной (видимой) рекапчи в качестве альтернативы при включённой опции `"Настройки"` > `"Форма"` > `"Использовать альтернативную капчу"`, скрыты родные кнопки поиска соуса картинок, скрыты родные кнопки разметки текста.
* Корректное распознавание тайтлов в метаданных webm.
* Клик по кнопке поиска картинок вызывает быстрый ответ и вставляет имя картинки.
* Поддержка .m4v файлов.
* Поддержка `arhivach.net`.
* Быстрый ответ теперь не закрывается при нажатии [Получить новые посты].
* Картинки-спойлеры теперь не раскрываются с опцией `Заменять тамбнейлы на оригиналы*`.
* Исправлен поиск соуса картинок через Yandex.
* `kurisa.ch`: добавлена кнопка каталога, используется быстрый русский ввод капчи.


[2020.3.17.0](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/772b6ebed0c0b9e6e9bd5e63ab0498391f7fd3a4/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/772b6ebed0c0b9e6e9bd5e63ab0498391f7fd3a4/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-20.3.17.0)

* `arhivach.ng`: Исправлена работа.
* `2ch.hk`: Исправлена опция `"Посты"` > `"Растягивать посты по ширине экрана"`, исправлены превью по ссылкам со стрелками, теперь поле поиска не переносится наверх страницы.
* `2ch.rip`: Исправлен постинг.
* Кнопки на панели "Раскрыть все картинки", "Режим NSFW", "Предзагрузить картинки" теперь меняют цвет, когда активны.
* `2channel.moe`: Исправлена работа на имиджборде.
* `410chan.org`: Исправлен разворот картинок-спойлеров, убран встроенный счётчик постов.
* `gensokyo.4otaku.org`: Исправлен ajax.
* Новая опция: `"Посты"` > `"Ограничение ширины текста в постах (px)"`. Позволяет разбивать сверхдлинные ссылки и слова.
* Новая опция: `"Общее"` > `"Запоминать позицию скролла в тредах"`. Если опция отключена и вы зайдёте в тред нажав [Ответ], то скролл не восстановится.
* `kohlchan.net`: Принудительный редирект на `nocsp.kohlchan.net` (откюлючено срабатывание встроенного апдейтера тредов), исправлены title у ссылок на картинки.
* `ernstchan.xyz`: Исправлен постинг картинок-спойлеров.
* `2channel.moe`: Исправлены картинки в загруженных тредах и постах.
* Движок [SthephanShinkufag/TinyIB](https://github.com/SthephanShinkufag/TinyIB): Поддержка всех борд, а не только `dscript.me`, добавлена кнопка каталога.
* Движок lynxchan: Исправлено детектирование темы в постах, исправлено удаление постов.
* Прекращена поддержка `8ch.net`, `brchan.org`.

[2019.8.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bae139508f4dc501a0f888c005df3fdd2f3b4d62/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bae139508f4dc501a0f888c005df3fdd2f3b4d62/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-19.8.28.0)

* Новая опция: `"Общее"` > `"Всегда открывать окно Избранное"`.
* Поддержка WebP файлов.
* Загрузка превью постов "из глубины треда" теперь ленивая и не загружает все тамбнейлы картинок в треде.
* `2ch.rip`: Исправлен постинг.
* `dscript.me`: Возможность постить несколько картинок.
* `4chan.org`: Исправлена работа с картинками-спойлерами (детектирование имени).
* `animach.pw`: Базовая поддержка.
* `kohlchan.net`: Исправлено раскрытие картинок без расширения, исправлено раскрытие видео.
* Lynxchan борды: Исправлена работа в сохранённых тредах.
* Опция `"Картинки"` > `"имена картинок"` теперь имеет варианты `[Не изменять][Настоящие (сокр.)][Скрывать][Настоящие (полные)]`.
* Чекбоксы картинок-спойлеров в форме ответа теперь очищаются после отправки.

[2019.6.16](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bf6a99102b959bd3b8206efd9d60d74bec0ec644/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bf6a99102b959bd3b8206efd9d60d74bec0ec644/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-19.6.16.0)

* Firefox extension: удалён код, вызывающий сторонние скрипты (youtube API, recaptcha API), что неприемлемо для Mozilla Add-ons Team.
* `2ch.hk`: исправлена двойная линия при полном скрытии тредов.
* Исправлено "раскрытие всех картинок".

[2019.6.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3ec4ada977550b6a2a97e11fa4ba1578fb199770/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3ec4ada977550b6a2a97e11fa4ba1578fb199770/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-19.6.14.0)

* Расширение Chrome: Исправлена отправка кроссдоменных запросов (очистка 404-тредов в Избранном, поиск соуса по кадру webm, загрузка инфы к youtube- и vimeo-ссылкам, загрузка превью к vimeo-ссылкам, постинг и мигание иконок на форчане, если картинки хранятся на другом сервере: предзагрузка / скачивание тредов / перетаскивание в форму ответа / загрузка метаданных webm / скрытие по #ihash).
* Chrome: исправлен зум видео, открытых по центру.
* Если верхняя граница развёрнутой/оригинальной картинки находится выше экрана, то при развороте/закрытии будет срабатывать принудительный скролл.
* Возможность отключить принудительную смену пароля. Опция `"Форма"` > галочка `"Постоянный пароль"`.
* Отказ от использования fetch-запросов в greasemonkey-подобных аддонах (кроме tinyboard/vichan имиджбордов).
* Удалена строка `@ingect-into content` из метаданных.
* Счётчик картинок на панели теперь не учитывает удалённые посты.
* Новая опция: `"Общее"` > `"[По номеру][По номеру (убыв)][По добавлению][По добавлению (убыв)] Сортировка в Избранном"`.
* Violentmonkey: исправлена работа во фреймах.
* Исправлено раскрытие картинок, добавленных по ссылкам в постах.
* Исправлен бесконечный скролл при включенной опции `"Посты"` > `"Показывать только OP в списке тредов*"`
* Исправлена индикация прогресса загрузки файлов при отправке постов.
* Исправлены аякс-запросы в Firefox 57-62.
* `kohlchan.net` / новый движок lynxchan: Базовая поддержка.
* `4chan.org`: Добавлена кнопка разметки [code] для /g/.
* `2ch.hk`: Исправлена поддержка старого движка, исправлена работа по адресу `5.61.239.35`, исправлено раскрытие картинок, скрыты родные кнопки поиска картинок, исправлен выбор иконки в форме, убрана кнопка разметки [code], скрыто поле tag в форме ответа.
* `iichan.hk`: Скрыты родные кнопки ответа, исправлено отображение превью постов.
* `2ch.rip / dva-ch.net`: Базовая поддержка.
* `crystal.cafe`: Базовая поддержка (без механизма капчи).
* `410chan.org`: Исправлена панель верхнего меню.
* `2channel.moe`: Исправлен html загруженных постов, исправлено отображение картинок.
* `arhivach.ng`: Исправлена работа в недоступных тредах, исправлены превью постов при включенной тёмной теме.

[2019.1.16](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/883c680fcb1381aca4c44b0667c29f14316d148c/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/883c680fcb1381aca4c44b0667c29f14316d148c/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.16.0)

* Опции `"Посты"` > `Кнопки "Скрыть"` и `"Посты"` > `Кнопки "Быстрый ответ"` расширены до выбора `[Откл.][С меню][Без меню]`. Убрана опция `"Фильтры"` > `Дополнительное меню для кнопок "Скрыть"`.
* У кнопки ответа появляется меню: `[Ответить на пост]`, `[Жалоба на пост]` (пока только для `2ch.hk`), `[Пометить пост как мой]`. [Пример](https://user-images.githubusercontent.com/1059874/51138171-0d84d880-1849-11e9-89a8-8353330f889b.jpg). Теперь можно помечать и отслеживать "мои посты" даже на тех имиджбордах, где "мои посты" раньше не отслеживались.
* Скрытые посты больше сами не раскрываются при развороте треда.
* После отправки поста в тред, экран больше не скроллится куда-то рандомно вниз.
* `Vichan` доски: Исправлен баг "Invalid or no HTTP referer" в Greasemonkey и расширении Firefox. Исправлены конфликты CSP в Violentmonkey.
* `4chan.org`: Исправлены превью по >>ссылкам на архивные треды.
* `2ch.hk`: Убрана кнопка репорта, скрыта родная стрелка навигации вверх, убрано троеточие перед превью постов.
* Добавлены домены `arhivach.gq`, `arhivach.ng`.

[2019.1.5](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1902d555febecec96bcd6b52852206f1dc4a804c/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1902d555febecec96bcd6b52852206f1dc4a804c/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.5.0)

* `WebExtension`: убрано `"history" permission` (разрешение на чтение и изменение истории браузера).
* Исправлена поддержка таймкодов в ютуб-ссылках.
* `2ch.hk`: убраны дублирующиеся значки ютуба.
* `desuchan.net`: поддержка работы.

[2019.1.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/fe681892596d439e9abac231b91367ca2c53da4b/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-19.1.3.0)

* Уменьшено выполнение кода на всех страницах, не являющихся имиджбордами.
* Доступен [аддон для Firefox](https://addons.mozilla.org/ru/firefox/addon/dollchan-extension/)
* Теперь скрипт из Chrome-расширения и Firefox-аддона загружается также быстро, как в Violentmonkey и Greasemonkey. То есть, на этапе `document.readyState === 'loading'`.
* Расширение/аддон полностью переработано. Добавлены выпадающее попап-меню и страница с настройками. Теперь в настройках расширения/аддона можно выставлять `includes/excludes`, которые ограничивают область запуска скрипта. [Пример](https://user-images.githubusercontent.com/1059874/50597368-e37a0080-0eaf-11e9-9ee8-b9ab32f7f797.png)
* Так как все скриптменеджеры, а теперь и Dollchan-аддон могут настраивать `includes/excludes`, то опция `"Общее"` > `"Не запускать Dollchan на:"` больше не нужна. Убрана.
* Исправлено раскрытие картинок в тредах, загруженных с опцией `"Фильтры"` > `"Скрытые треды - загружать со следующих страниц"`.

[2018.12.29](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e138b67f89e2538e563a82915edeb7bc81cdb8e9/src/Dollchan_Extension_Tools.es6.user.js) | [FF-ext](https://addons.mozilla.org/firefox/addon/dollchan-extension/versions/?page=1#version-18.12.29.2)

* Добавлена опция `"Фильтры"` > `"Скрытые треды - загружать со следующих страниц"`. На первой странице вместо скрытых тредов автоматически подгружается аналогичное количество тредов со следующих страниц (вплоть до четвёртой). Опция по-умолчанию отключена.
* Исправлена загрузка в сохранённых тредах.
* `4chan`: Исправлена рекапча в хроморасширении.
* `2ch.hk`: Теперь Dollchan добавляет свои кнопки репорта к постам. Можно жаловаться. Отключено родное раскрытие картинок/видео, исправлены кнопки поисика картинок.
* `2chan.net`: исправлена форма ответа.
* `lolifox.org`: исправлен постинг картинок с опцией `"Форма"` > `"[Удалять] имена файлов"`.
* `Vichan` доски: убрана кнока `[Watch thread]`

[2018.12.19](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4d3dadb7a93a23cf3ddac4d7e2487cd7e012843e/src/Dollchan_Extension_Tools.es6.user.js)

* Иконки управления файлами в форме ответа перерисованы в SVG.
* Новая фича: Кнопка редактирования имени файла в форме ответа. По нажатию открывается текстовое поле для редактирования имени файла. Переименованные файлы имеют приоритет над опцией `"Форма"` > `"[Удалять]/[Unixtime]/[Unixtime-random] имена файлов"`, их эта опция не трогает. [Пример кнопки](https://user-images.githubusercontent.com/1059874/50059508-7caad680-0190-11e9-8161-cf65d9914690.jpg)
* Новый вариант опции: `"Форма"` > `"[Unixtime-random] имена файлов"`. Задаёт в качестве имени файла штамп времени, выбранный случайно до 5 лет в прошлое, словно вы скачали с борд картинку давно. В отличие, `"[Unixtime] имена файлов"` задаёт Unix-штамп текущего времени.
* Исправлен постинг с отключенной опцией `'Кнопка Sage вместо поля "Email"'`.
* Меню кнопок скрытия теперь отображается и для превью постов.
* `2ch.hk`: Исправлен постинг с пасскодом.

[2018.12.13](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bfbeb04e2aeda4463873a40fd4237cb17e57364f/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bfbeb04e2aeda4463873a40fd4237cb17e57364f/src/Dollchan_Extension_Tools.es6.user.js)

* Поддержка `mewch.net`.
* `2ch.hk`: теперь reCaptcha проверяется только при нажатии на кнопку `"Ответ"`, исправлено скрытие тредов.
* `02ch.su`: исправлена работа капчи в WebExtension.
* `Vichan` борды, `410chan.org`: Теперь не ломается плавающий топ-бар вверху экрана.
* Уменьшены шрифты, значки, отступы в окнах `Избранное`, `Скрытое`, `Видео`. Актуально при большом количестве записей, теперь их больше влезает в экран.
* Теперь при варианте опции `[Плейер по клику] к YouTube ссылкам*` превью видео может располагаться над ссылкой, если внизу мало места.
* Теперь при установке с каждого нового коммита будет выскакивать попап с просьбой о донате.

[2018.11.25](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d1952121a45d3f3e3a846bba50e87609f7ddedd5/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/d1952121a45d3f3e3a846bba50e87609f7ddedd5/src/Dollchan_Extension_Tools.es6.user.js)

* Добавлен `4channel.org`.
* Убраны варианты опции `[Авто плеер]` и `[Только превью]` `к YouTube ссылкам*`. Для варианта `[Плеер по клику]` реализовано всплывающее превью по наведению на видео-ссылку. [Пример](https://user-images.githubusercontent.com/1059874/48832341-9b7c9f80-ed81-11e8-8d16-82d831e0683e.png).
* `2ch.hk`: исправлены лайки/дизлайки, скрыты родные кнопки постов, исправлены ютуб-ссылки в сокращённых постах, отключен встроенный эмбеддер ютуб-ссылок.
* Возвращено отображение количества новых постов < 10 в заголовке вкладки.
* Исправлена загрузка скрипта во фреймах.
* Добавлен `dobrochan.net`.
* `syn-ch.ru`: исправлен инфинитискролл.

[2018.11.10](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/96fd4c96202dc57b1c3a34e60c4d95d6cf979cc2/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/96fd4c96202dc57b1c3a34e60c4d95d6cf979cc2/src/Dollchan_Extension_Tools.es6.user.js)

* Исправлена поддержка досок на движке `LynxChan`.
* Поддержка движка `FoolFuuka` архивных досок: [archived.moe](https://archived.moe/), [rbt.asia](https://rbt.asia/), [thebarchive.com](https://thebarchive.com/), [archiveofsins.com](https://archiveofsins.com/), [boards.fireden.net](https://boards.fireden.net/), [desuarchive.org](https://desuarchive.org/), [archive.4plebs.org](https://archive.4plebs.org/), [archive.nyafuu.org](http://archive.nyafuu.org/). Для `archived.moe` реализовано отслеживание редиректа картинок.
* Новая фича: Количество новых постов меньше 10 теперь отображается в фавиконе вкладки в виде кружочка с цифрой, вместо старого значка "плюса". [Пример](https://user-images.githubusercontent.com/1059874/47675447-a7ca6e00-dbc2-11e8-90c8-4dcad3e14e9e.png)
* `Greasemonkey 4`: исправлена загрузка во фреймах.
* `Firefox Quantum`: Теперь раскрытые по центру видео нормально перетаскиваются и закрываются.
* Новая фича: кнопка поворота раскрытых по центру картинок / видео. [Пример](https://user-images.githubusercontent.com/1059874/47271268-e1c2c100-d57f-11e8-850d-8e22d5b20558.png)
* Исправлено название треда в заголовке быстрого ответа при вызове из превью.
* `2ch.hk`: Исправлены лайки/дизлайки, исправлена сажа при отправка постов.
* `whatanime.ga` (сервис поиска картинок) изменен на `trace.moe`.
* `2channel.moe`: поддержка работы.
* `iichan.hk`: Убран родной счётчик постов.
* `4chan.org`: Исправлено отображение цвета фона окна `Избранное` при переходе по ссылкам из него.
* `arhivach.cf`: Исправлена работа страницы `/add`, поддержка `arhivach.tk`.
* `ponyach.ru`: Исправлен детектор картинок.

[2018.8.9](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2970f2709c7ce5a9886591aa5183a6e1353fc189/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2970f2709c7ce5a9886591aa5183a6e1353fc189/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: включена invisible recaptcha по-умолчанию. Доступна опция `"Форма"` > `"Использовать альтернативную капчу"` на случай, если цифровая 2chaptcha заработает.

[2018.6.25](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/41bc6c11c6cee49d0c60c4cdc96a1ca955748f8b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/41bc6c11c6cee49d0c60c4cdc96a1ca955748f8b/src/Dollchan_Extension_Tools.es6.user.js)

* Опция `"Картинки"` > `"Умещать большие картинки в экран"` расширена до `"Картинки"` > `"[Откл.][По ширине][Шир.+выс.] Уменьшать при раскрытии в посте"`. Раскрытие в посте теперь подгоняет картинки только по ширине экрана, либо по ширине и высоте экрана, соответственно. При раскрытии по центру, картинки теперь всегда подгоняются по ширине и высоте.
* Исправлен счётчик постов на панели Dollchan.
* В уведомлениях на рабочем столе теперь будут отображаться количество ответов на Ваши посты, например `"kohlchan.net/int/123456: 5 новых постов. 2 ответа Вам."`. [Пример](https://user-images.githubusercontent.com/1059874/41482240-a4dead78-70dd-11e8-9f2f-c71b2d96a098.png). Опция `"Посты"` > `"Уведомлять о новых постах на рабочем столе"` должна быть включена.
* Надпись `(You)` для Ваших постов теперь текстовая вместо css-псевдоэлемента, что даёт возможность осуществлять поиск по слову `(You)` на странице. Цвет надписи изменён на синий. [Пример](https://user-images.githubusercontent.com/1059874/41459537-8a5097b4-7092-11e8-9e79-6163b2e73d6f.png). Опция `"Ссылки"` > `"Помечать ссылки на мои посты как (You)"` должна быть включена.
* Выделение постов, которые отвечают на Ваши посты пунктиром с левой стороны. [Пример](https://user-images.githubusercontent.com/1059874/41460738-52da1ebe-7096-11e8-9696-c3b680832984.png). Опция `"Посты"` > `"Выделять цветом мои посты"` должна быть включена.
* Исправлено расположение инфо-панели под раскрытыми видео.
* `4chan.org`: исправлен детектор ошибок отправки поста, исправлен конфликт с uBlock.
* Иконки поисковых движков в меню кнопки соуса теперь не грузятся с третьей стороны.
* Реализован реверсивный поиск по кадру `webm/mp4`, возможность сохранения кадра. [Пример](https://user-images.githubusercontent.com/1059874/41250317-3501f576-6dbf-11e8-8b03-93b5c1cc6956.png). Опции `"Картинки"` > `"Имя файла под раскрытой картинкой"` и `"Картинки"` > `"Добавлять кнопки "Поиск" для картинок"` должны быть включены.
* Добавлена кнопка поиска соуса под раскрытыми картинками.
* Поддержка `ernstchan.xyz`.
* `2ch.hk`: исправлен детектор сажи, убран горизонтальный скролл из-за больших постов, в `/arch` тредах по умолчанию отключена автоподгрузка.
* Исправлен счётчик ответов на Ваши посты в `"Избранном"`.
* Исправлена работа на `2--ch.ru`.
* `arhivach.cf`: Исправлена работа на `/favs` и `/auth`

[2018.6.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3012eff64be1c7bf080746c86a355738044f1b27/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3012eff64be1c7bf080746c86a355738044f1b27/src/Dollchan_Extension_Tools.es6.user.js)

* Опция `"Форма"` > `"Очищать имена файлов"` расширена до `"Форма"` > `"[Не изменять][Удалять][Unixtime] имена файлов"`. `"[Удалять]"`: как и раньше, делает имя файла пустым. `"[Unixtime]"`: изменяет имя файла на временной код вида `1527837521516.jpg`.
* Надпись "удалён" для удалённых постов теперь текстовая вместо css-псевдоэлемента, что даёт возможность осуществлять поиск по слову "удалён" на странице.
* Исправлен поиск sauce для `webm/mp4`, теперь поиск происходит по их превью.
* Опция `"Картинки"` > `"Скрывать имена картинок"` расширена до `"Картинки"` > `"[Не изменять][Настоящие][Скрывать] имена картинок"`. `"[Настоящие]"`: заменяет содержимое ссылки на оригинальное имя файла, если оно существуют в посте. Длинные имена сокращаются троеточием: `Shinku_Rozen_Ma...png`. Также добавляется атрибут `download`, чтобы при скачивании по ссылке файл сохранялся с оригинальным именем. Опция `"[Настоящие]"` не имеет действия, кроме добавления атрибута `download`, если в постах нет информации об оригинальных именах файлов (iichan.hk/b/, например), или ссылки уже содержат оригинальные имена (2ch.hk, например). `"[Скрывать]"`: действует также, как и старая опция `"Скрывать имена картинок"`, заменяя содержимое ссылки на расширение файла без имени, и также добавляет атрибут `download` с оригинальным именем файла.
* Возможность постить одинаковые GIF при включённой опции `"Форма"` > `"Возможность отправки одинаковых картинок"`.
* *2ch.hk*: поддержка нового экспериментального движка в `/test/` и `/d/`.
* *Opera 12*: исправлены svg-иконки удаления записей в `"Избранном"`.
* *Palemoon*: исправлена работа предварительной загрузки картинок и распознавания rarjpeg.
* Исправлена работа на Kusaba-досках, в том числе и на `410chan.org`.
* Прекращена поддержка `krautchan.net`, `0chan.hk`.
* Поддержка `kohlchan.net`.
* *2ch.hk*: увеличен размер капчи, исправлено дублирование потстов при автообновлении треда в хроморасширении.

[2018.4.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a5f5fb3ae4f6ac513c889082f616813cc5d6dcd/src/Dollchan_Extension_Tools.es6.user.js)

* *Chrome*: Исправлена ошибка `Cannot read property 'forEach' of undefined` при отправке сообщений, исправлена ошибка с применением настроек в хроморасширении.
* *2ch.hk*: убрана рекапча и опция `"Использовать альтернативную капчу"`, 2chaptcha оставлена как основная.
* Реализовано автодобавление в `"Избранное"` при создании треда.
* Отключено автодобавление в `"Избранное"` при ответе с сажей.
* *Новая фича*: Под каждым тредом теперь расположены кнопки, по которым можно добавить тред в избранное, скрыть его, или ответить (без добавления >>ссылки). Новая опция `"Настройки"` > `"Посты"` > `"Кнопки под тредами"`, варианты выбора: `"Откл."`, `"Все"`, `"Все (на доске)"`, `"Новые посты" на доске`.
* *arhivach.org*: Исправлено раскрытие картинок, определение удалённых постов, дублирование (OP) в ссылках.
* *Сhrome*: Исправлено зависание в больших тредах >2000 постов из-за css.
* *Firefox >=59*: Существует баг с закрытием и перетягиванием раскрытых `webm/mp4/ogv`. Специально для `Firefox >= 59` добавлена шапка сверху, за которую можно перетягивать, а также крестик для закрытия видео.
* *WEBM*: Теперь названия из метаданных не загружаются каждый раз при раскрытии `webm`.
* *Раскрытие картинок*: Исправлено переворачивание повёрнутых на 90 градусов картинок.
* В превью оп-постов добавлена кнопка `"Добавить тред в Избранное"`. Теперь добавлять в `"Избранное"` можно треды из другой доски через превью постов.
* *Окно "Избранное"*: чекбоксы удаления переделаны в [крестики](https://user-images.githubusercontent.com/1059874/37097082-3d2f4af6-2223-11e8-86a1-53ce89c4f6fd.png), и теперь отображаются всегда. Если выбран хотя бы один крестик, то появляются кнопки подтверждения `"Удалить"` и `"Отмена"`.
* *Окно "Избранное"*: Сворачиваемые/разворачиваемые группы избранных тредов, собранные по доскам, теперь запоминают состояние сворачивания/разворачивания. Теперь можно переходить на доски по ссылкам в заголовках групп.
* *Окно "Избранное"*: Синхронизация открытого окна с другими вкладками (в пределах одного имиджборда). Синхронизируется апдейтер тредов - счетчики новых постов и информация о недоступном (404) треде, синхронизируется удаление и добавление треда в `"Избранное"`.
* *Меню скрытия постов*: добавлен пункт `"Скрывать ответы"`. Скрывает только ответы на данный пост, добавляя спелл `#words[борда,номерТреда](>>номерПоста)`. Также будут скрываться новые ответы, полученные через автоподгрузку. Повторный вызов пункта раскрывает всё назад.
* Опция `"Картинки"` > `"Предварительно загружать картинки*"` теперь имеет три варианта: `"Откл."`, `"Все"` и `"Без WebM"`. Вариант `"Без WebM"` полезна при малом количестве памяти и применяет предварительную загрузку ко всему, кроме `webm/mp4/ogv`.
* К `jpg/png/gif` ссылкам теперь добавляются кнопки поиска. Должны быть включны опции `"Ссылки"` > `"Загружать картинки к jpg/png/gif ссылкам*"` и `"Картинки"` > `"Добавлять кнопки "Поиск" для картинок"`.
* Теперь Dollchan не запускается повторнов локально сохранённых тредах. Скрыты из настроек все опции, которые не имеют смысла в сохранённых тредах. Исправлена работа с embedded-картинками (которые добавляются к `jpg/png/gif` ссылкам).

[2018.2.19](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bc3963b2e3c5abaf98b658b4c69836aa74591b19/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/bc3963b2e3c5abaf98b658b4c69836aa74591b19/src/Dollchan_Extension_Tools.es6.user.js)

* `Tinyboard / Vichan`: Исправлена проблема с постингом из доски (из списка тредов). Включены кнопки быстрого ответа на доске. Особенность исправления: при клике по кнопке быстрого ответа происходит загрузка формы из треда.
* Новая фича: кнопка `"Автоматически воспроизводить следующее видео"` ([скриншот](https://user-images.githubusercontent.com/1059874/36074527-9c6b0b50-0f49-11e8-91af-791601a56371.png)). Когда кнопка активирована: по окончанию проигрывания текущего видео автоматически стартует следующее видео на странице, игнорируя картинки.
* Горячая клавиша раскрытия картинок в посте теперь работает с webm/mp4.
* Исправлены горячие клавиши кнопок разметки.
* Опция `"Настройки"` > `"Ссылки"` > `"Загружать картинки к jpg/png/gif ссылкам*"` теперь не применяется к скрытым постам.
* Исправлены звуковые уведомления апдейтера треда (кнопка `"звуковое оповещение о новых постах"` на панели).
* Исправлено сохранение тредов с некоторых доменов.
* Кнопки навигации картинок переведены в SVG, также к ним применён стиль панели для общего единообразия.

[2018.2.8](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/199df2feb9cc4c2d9a3868073b310d3cb0a86a17/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/199df2feb9cc4c2d9a3868073b310d3cb0a86a17/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: `"Настройки"` > `"Форма"` > `"Использовать альтернативную капчу"`: В качестве альтернативной используется цифровая капча (2chaptcha). Можно переключать опцию на лету, капча автоматически перестраивается.
* `4chan.org`: исправлена работа с рекапчей. Опция `"Настройки"` - `"Форма"` - `"4chan: альтернативная капча*"` изменена на `"Использовать альтернативную капчу"` (отключена по умолчанию). В качестве альтернативной используется NoScript-рекапча.
* Поддержка имиджбордов на движке [LynxChan](https://gitgud.io/LynxChan/LynxChan). Например http://ronery.me, http://endchan.xyz, http://lynxhub.com, https://mewch.net, http://bunkerchan.xyz, http://spacechan.xyz и т.п.
* Убрана устаревшая опция `"HTML5/Flash"` для YouTube/Vimeo-плеера.
* `Firefox/Nightly 58+`: существует баг с закрытием раскрытых webm/mp4/ogv. Специально для них добавлена кнопка с крестиком для закрытия видео.

[2018.1.15](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/f3b40dc27a121c9d7790e540c94dda8422a02985/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/f3b40dc27a121c9d7790e540c94dda8422a02985/src/Dollchan_Extension_Tools.es6.user.js)

* Добавлена возможность выбора нескольких файлов. [Пример](https://user-images.githubusercontent.com/1059874/34905269-d3bbafb8-f85d-11e7-9c88-f46aaa093aa8.gif). Опции `Отправка постов без перезагрузки* ` и `Улучшенное поле добавления файлов` должны быть включены.
* На бордах со встроенным Dollchan (`lolifox.org`, `kropyva.ch`, `ponyach.ru`, `2watch.su`), если его отключить кнопкой "Включить/выключить Dollchan", то будет запускаться обычный.
* Множественные исправления для `lolifox.org`
* Исправлена ошибка в сhrome-расширении: скрипт загружался только в основном фрейме.
* Поддержка видео-файлов формата `.ogv`. Исправлена предзагрузка и перетягивание `.mp4` файлов.
* Исправлена работа коррекции времени.
* Исправлено сохранение настроек на `krautchan.net`.
* Исправлен детектор настоящих имён картинок на некоторых бордах.
* Исправлен инфинитискролл на Tinyboard и Vichan бордах.

[2018.1.4](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/c90a31bcd0c2e7079abca6b14644bbe80d2cc2be/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/c90a31bcd0c2e7079abca6b14644bbe80d2cc2be/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: совместимость с невидимой рекапчей.
* Теперь список в окне `"Ссылки на видео"` обновляется с появлением новых постов и при загрузке названий ссылок.
* Исправлена работа спеллов `#ihash`, `#rep` и `#outrep`.

[2017.12.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7fad8cf8e27fbde80ed9c3ec604159fd76dc9ff2/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7fad8cf8e27fbde80ed9c3ec604159fd76dc9ff2/src/Dollchan_Extension_Tools.es6.user.js)

* Расширение Chrome: возможность включать/отключать расширение по клику на иконку `dE` на панели инструментов браузера.
* `2ch.hk`: поддержка рекапчи, исправлена работа лайков/дизлайков.
* Исправлена опция `"Настройки"` > `"Картинки"` > `"Минимальная ширина WebM (px)"`.
* Исправлена опция `"Растягивать посты по ширине экрана"` на некоторых бордах.
* Теперь при клике по кнопке `"Настройки"` > `"Общее"` > `"Проверить сейчас"`, кроме проверки по номеру версии проверяется также номер коммита. При наличии свежих исправлений выдаётся сообщение.
* Исправлено бесконечное ожидание при создании тредов.
* `syn-ch.com`: исправлено раскрытие картинок в оп-постах.
* Исправлено раскрытие картинок и вебмок.
* Улучшенная поддержка доменов второго уровня. Поддержка `02ch.in`.
* Новая фича: вставка картинок из буфера обмена через `Ctrl+V` (либо пункт `"Вставить"` контекстного меню) в поле ввода текста. Можно прикреплять снятые через `PrintScreen` или `Alt+PrintScreen` скриншоты, выделенные области из Пейнта, и т.п. [Пример](https://user-images.githubusercontent.com/1059874/32227652-a8cf73fe-be54-11e7-9d92-39ce486feaeb.gif).
* Добавлена опция: `"Картинки"` > `"Имя файла под раскрытой картинкой"`.
* `brchan.org`: исправлена отправка постов.
* Линк с именем файла и оригинальной ссылкой теперь отображается и под развёрнутыми webm/mp4. Если включена опция `"Картинки"` > `"Получать названия WebM из метаданных"`, там же будет отображаться полученное название. [Пример](https://user-images.githubusercontent.com/1059874/31963235-b2bbaf28-b908-11e7-83fb-725fa5733344.gif).

[2017.10.24](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/31bbc1d59bbb276a9c10c00abe4d16199116da57/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/31bbc1d59bbb276a9c10c00abe4d16199116da57/src/Dollchan_Extension_Tools.es6.user.js)

* Под развернутой картинкой теперь отображается линк с именем файла и оригинальной ссылкой (полезно при включенной предзагрузке).
* `iichan.hk`: убран встроенный счётчик постов.
* `Dollchan API`: новое событие [filechange](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Dollchan-API#4-filechange--%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2-%D0%BF%D1%80%D0%B8%D0%BA%D1%80%D0%B5%D0%BF%D0%BB%D0%B5%D0%BD%D0%BD%D1%8B%D1%85-%D0%BA-%D1%84%D0%BE%D1%80%D0%BC%D0%B5-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B8). Срабатывает, когда пользователь прикрепляет файл к форме создания поста или треда, либо очищает его, либо прикрепляет другой файл.
* Поддержка Greasemonkey 4.0 и асинхронного хранилища GM.getValue/GM.setValue
* Исправлена работа коррекции времени.
* Кнопки разметки перерисованы в svg.
* Скрипт переведён на украинский язык. Выберите `[ua]` в окне настроек.
* New: кнопка `"Очистить форму"` в заголовке окна формы ответа, рядом с кнопками `"Поместить форму под пост"` и `"Закрыть форму"`.
* Возвращены назад опции `"Растягивать посты по ширине экрана"`, `"Автоматически закрывать уведомления"`, `"Оповещать при наличии трип-кода в поле 'Тема'"`.
* Исправлено раскрытие картинок на некоторых бордах и в старых версиях Firefox.

[2017.6.20](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/dcbcf487968d422841e4b0a9a7f4881dc40a74f7/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/dcbcf487968d422841e4b0a9a7f4881dc40a74f7/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: исправление критической ошибки.
* Исправлена отправка постов на `syn-ch.com`, `diochan.com` и некоторых других бордах.

[2017.6.2](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/5fb2e0604d161c18e8e5478e75b45e94af086ba4/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/5fb2e0604d161c18e8e5478e75b45e94af086ba4/src/Dollchan_Extension_Tools.es6.user.js)

* Можно прикреплять несколько файлов перетаскиванием. [Пример](https://cloud.githubusercontent.com/assets/1059874/26700790/66c71830-4727-11e7-8798-a343bf13d22d.gif).
* Новая фича: возможность прикреплять файлы, перетягивая картинки или ссылки на них прямо со страницы или других сайтов. Можно прикреплять файлы, вводя ссылки на них вручную. Опция `"Область превью файлов вместо кнопки 'Файл'"` переделана в селектор `"Улучшенное поле добавления файлов"` с вариантами выбора `'Откл.'`, `'Упрощ.'`, `'Превью'`.
[Пример#1](https://cloud.githubusercontent.com/assets/1059874/26717069/a3dba396-4784-11e7-9a6d-c8449ace9fc4.gif),
[пример#2](https://cloud.githubusercontent.com/assets/1059874/26655501/b7dc950c-4663-11e7-8478-242b345ff85c.gif), [пример#3](https://cloud.githubusercontent.com/assets/1059874/26655787/fcea74ba-4664-11e7-8269-9ffac981fb0a.gif), [пример#4](https://cloud.githubusercontent.com/assets/1059874/26532379/ac67c43e-4407-11e7-81a2-c4ea2910dcc7.gif).
* Исправлена работа в Опере 12.
* `2chan.net`: исправлено сохранение треда.
* `2ch.hk`: исправлено дублирование из-за встроенной автоподгрузки, исправлен спелл `#imgn`, исправлена ширина поля ввода текста, webm'ки больше не модифицируются при включенной опции `"Отправка одинаковых картинок"`.
* `4chan.org`: при попытке создать тред теперь показывается оригинальная капча, не зависимо от того, выбрана ли альтернативная капча в настройках, или нет.
* `Dollchan API`: новое событие [submitform](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/dollchan-api#3-submitform--%D0%BF%D0%BE%D0%BF%D1%8B%D1%82%D0%BA%D0%B0-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BF%D0%BE%D1%81%D1%82-%D0%B8%D0%BB%D0%B8-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D1%82%D1%8C-%D1%82%D1%80%D0%B5%D0%B4). Срабатывает при попытке отправить пост или создать тред.
* `0chan.hk`: Базовая поддержка. Возможно множество багов!
* `brchan.org`: картинки теперь скачиваются с оригинальными именами.
* `410chan.org`: исправлены алерты "OK", адаптивная капча, кнопки разметки, прочие исправления.
* Автоматический поворот изображений, снятых в портретном режиме.
* Microsoft Edge: поддержка воспроизведения webm-файлов. При попытке открыть webm, будет предложено установить скрипт [webmify.js](https://github.com/Kagami/webmify), который взаимодействует с Dollchan Extension. Проигрываются только VP9/Opus webm.

[2017.2.17](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a652515eb32701082fa77152602eadea1062a22/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a652515eb32701082fa77152602eadea1062a22/src/Dollchan_Extension_Tools.es6.user.js)

* Исправлен перенос настроек через `.json`-файл в MS Edge.
* Исправлена работа в Safari 8, 9, 10.
* Исправлена работа в Palemoon/Firefox 27 (скрипт вешал браузер).
* Поддержка `55chan.org`.
* Расширенная опция `"Фильтры"` > `"Удалять скрытое"`: `['Откл.', 'Всё', 'Только посты', 'Только треды']`
* `8ch.net`: исправлена ошибка с капчей. Теперь, если надо ввести капчу, она выводится в попапе.
* New! В `Избранном` по кнопке `"Обновить"` теперь отображается количество ответов на ваши посты.
* Иконка новых постов теперь в виде зеленого крестика вместо желтого.
* `4chan`: исправлено сохранение тредов, смена стилей борды в Chrome.
* `2ch.hk`: исправлен переход в поле ввода капчи по нажатию `Tab`, отключено "удаление" ссылок в /b.
* Новая опция: `"Форма"` > `"4chan: альтернативная капча*"`. Позволяет выбирать тип капчи. Только для `4chan.org`.
* Новая опция: `"Ссылки"` > `"Декодировать %D0%A5%D1 в ссылках*"`. Преобразовывает http://site.com/%D1%82%D0%B5%D1%81%D1%82/ в http://site.com/тест/.
* `brchan.org`: исправлено скрытие картинок, постинг webm, теги разметки, теперь сажа детектируется правильно, убран родной счетчик постов, переименована кнопка "Создать тред" в списке тредов.
* Новая опция: `"Картинки"` > `"Минимальная ширина webm (px)"`.
* Исправлено хранение данных в chrome-расширении.

[2016.12.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a05f45e9c5fdc1fcf51c590672ac13889001e85/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3a05f45e9c5fdc1fcf51c590672ac13889001e85/src/Dollchan_Extension_Tools.es6.user.js)

* Теперь `webm'`ки не грузятся в фоне, если их быстро закрывать или пролистывать. Их загрузка сразу прекращается.
* При отключённой опции `"Кнопки для поиска картинок"`, они больше не появляются в постах, которые не видны с доски.
* Новый пункт в меню кнопки скрытия: `"Скрывать по размеру картинки"`.
* Исправлен спелл `#img` для нецелых значений размера с запятой вместо точки.
* Новая опция: `"Настройки"` > `"Общее"` > `[Без скрытых] Счетчик постов/картинок на панели`. Счетчик постов на панели скрипта не будет учитывать скрытые посты.
* `2ch.hk`: убрано родное окно избранного, исправлена кнопка стикера.

[2016.11.14](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b4462414a9c6f082b2a25b624752fee0f8fb2d25/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/b4462414a9c6f082b2a25b624752fee0f8fb2d25/src/Dollchan_Extension_Tools.es6.user.js)

>
* `2ch.hk`: исправлено отображение картинок и построение загруженных постов.
* Исправлена ошибка, когда превью постов бесконечно загружалось, если пост или тред был удалён.
* `iichan.hk`: корректная работа с архивными тредами. Если вы находитесь в живом треде, и автообновление обнаружило редирект в `/arch`, то оно автоматически отключается. Также, при заходе в архивный тред, автообновление отключено. Избранное при обновлении также детектирует архивные треды, и перемещает их в `/arch` с пометкой о закрытии.
* Доступно [Dollchan API](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/dollchan-api) для работы с внешними скриптами. Пока содержит только событие появления новых постов: `newpost`.
* Корректная подержка `brchan.org`.

[2016.8.17](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/eebd72f97a8cc4135e74f0e5fd853d310a06f11f/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/eebd72f97a8cc4135e74f0e5fd853d310a06f11f/src/Dollchan_Extension_Tools.es6.user.js)

* `2ch.hk`: Поддержка нового API капчи, поддержка анимекапчи.
* Новая тема скрипта: `"Настройки"` > `"Общее"` > `"Square dark" Стиль скрипта`.
* Теперь поля файлов принудительно очищаются при загрузке страницы, чтобы исключить возможность ошибочного отправления картинок из предыдущей сессии браузера.
* Исправлено создание rarjpeg'ов.
* Вкладка в окне `"Настройки"` теперь запоминается.
* `410chan.org`: добавлена кнопка каталога.
* `krautchan.net`: исправлена работа на страницах вида http://krautchan.net/board/int.
* `dobrochan.ru`: исправлено удаление постов, загрузка постов с темой.
* Скрытые треды теперь отображаются нормально, если в них зайти.
* Убран список скрытых постов из окна `"Скрытое"`.
* При нажатии на кнопку `"Удаление..."` в `"Избранном"`, появляются чекбоксы, кнопки `"Применить"` и `"Отмена"`.
* Окно `"Настройки"` > кнопка `"Файл"`. Теперь можно делать импорт/экспорт настроек, избранного, скрытых постов и тредов, ваших постов, выбирая соответствующие галочки.
* Теперь, если отключить обе опции `"Выделять цветом мои посты"` и `"Помечать ссылки на мои посты как (You)"`, то история ваших постов стирается и больше не ведется.

[2016.6.17](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/c37b51b132f84831c002720567922ba1f76a7aa1/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/c37b51b132f84831c002720567922ba1f76a7aa1/src/Dollchan_Extension_Tools.es6.user.js)

* При навигации по картинкам теперь происходит прокрутка к их постам.
* При переходе в избранный тред к последнему посту из окна `Избранного`, при переходе по кнопке `>` к посту ютуб-ссылки в окне `Видео`, при навигации по картинкам, при клике по `>>ссылкам`: искомый пост оказывается по центру экрана, как при клавиатурной навигации.
* Добавлена опция `"Картинки"` > `"Получать заголовки webm из метаданных"`. По умолчанию отключена.
* Убраны квадратные скобки у счетчиков постов `Избранном`. Как вернуть - см. [css-трюки](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/css-tricks).
* Теперь новые посты помечаются зеленым цветом, а посты пользователя синим.
* `4chan.org`: теперь используется альтернативная капча (с номерами домов), исправлен фавикон при мигании, исправлена кнопка Report (которая исчезала).

[2016.6.9](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4fa6676a80abdcc340a0e3b1b610094be40551b0/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4fa6676a80abdcc340a0e3b1b610094be40551b0/src/Dollchan_Extension_Tools.es6.user.js)

* На досках, позволяющих идентифицировать ваши посты, они теперь помечаются цветной рамкой. Новая опция: `"Посты"` > `"Выделять цветом мои посты"`.
* Добавлена опция `"Ссылки"` > `"Помечать ссылки на мои посты как (You)"`.
* В окне `Избранное`: блоки тредов с одной бордой теперь сворачиваются и разворачиваются по клику.
* Чекбоксы удаления в `Избранном` теперь скрыты, и появляются после нажатия на кнопку `Удаление`.
* На `2сh.hk`, `4chan.org` и `dobrochan.ru` аякс теперь использует JSON API борд вместо загрузки HTML.
* Для `2сh.hk` и `4chan.org` в треде теперь показывается количество постеров на панели скрипта.
* Поддержка `ES6` в `Chrome`.
* Поддержка некоторых TinyIb досок: `d3w.org`, `lampach.net`, `ozuchan.ru`.
* Исправлена опция `"Скрыть с ответами"` в меню кнопки скрытия. Исправлено скрытие ответов на скрытые посты.
* Исправлен ввод капчи при украинской раскладке.
* Добавлен таймаут при выполнении запросов. Проверяет, сколько времени прошло между последним получением кусочка данных. Срабатывает, если отключится интернет, и система об этом не оповестит браузер.
* Исправлена загрузка названий видео, если скрипт не используется как юзерскрипт.
* Добавлен поиск источника картинок по `whatanime.ga`.
* При включенной опции `Скрывать имена картинок`, к ссылкам добавляются тултипы с полным названием.
* Поддержка таймкодов для `Vimeo` видео.
* На `archivach.org` исправлен разворот картинок, детектор сажи, >>ссылки.
* Исправлена работа в Opera 12.
* При проигрывании `.webm` в тултипе теперь отображается заголовок видео (если он есть в метаданных файла).
* Исправлена работа опции `"Удалять скрытые сообщения"`.
* Оптимизированы функции скрытия постов и тредов.
* Исправлена ссылка на `es6`-версию при обновлении скрипта.
* Исправлен drag'n'drop файлов. После изменения файла капча теперь обновляется.
* Исправлено кеширование постов, загруженных через ajax.
* Исправлено обновление счетчиков в `Избранном`.
* В закрытых (залоченных) тредах автообновление теперь отключается.
* По-умолчанию скрипт будет брать язык браузера. Если он русский - скрипт тоже будет на русском, иначе на английском.
* Новая опция: `"Общее"` > `"Всегда скроллить в топ на доске"`. При отключенной опции скролл запоминается и в треде, и на доске.

[2016.3.9](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4f933e01d9037791dddea590d8049c147d33677b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4f933e01d9037791dddea590d8049c147d33677b/src/Dollchan_Extension_Tools.es6.user.js)

* В закрытых (залоченных) тредах апдейтер тредов теперь отключается.
* `2ch.hk`: фикс для капчи, исправлены ссылки на картинки.
* В сохраняемых тредах миниатюры больше не заменяются на оригинальне изображения. Архив теперь содержит миниатюры.
* При клике на номер поста в быстрый ответ добавляется перенос строки.
* Исправлен google-поиск картинок.
* Исправлены просмотр `.webm` и синхронизация громкости.

[2015.12.16](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e37b8faf976af85cfdc5390bd6e40929fb2a33b8/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e37b8faf976af85cfdc5390bd6e40929fb2a33b8/src/Dollchan_Extension_Tools.es6.user.js)

* Сохраненные треды теперь содержат превью картинок.
* Скрипт в сохраненных тредах теперь запускается, даже если изменить имя .html файла.
* Новая опция: "Форма" > "Интервал обновления капчи (сек)". Капча теперь обновляется по фокусу в поле текста.
* Теперь при обновлении треда во вкладке под фавиконом появляется значок. Если есть новые посты: желтый "+", если ответили вам: зеленый "+". Если тред недоступен: красный "х".
* Расширенная кнопка "Сброс" в окне настроек. Позволяет выборочно сбрасывать отдельные данные, например, настройки только для текущего домена, либо только данные скрытых постов, etc.
* "Скрытые посты", "скрытые треды" и "мои посты" теперь хранятся в localStorage.
* Исправлено изменение громкости `webm`.
* Новая опция "Картинки" > "Видимость при маскировке [0-100]". По умолчанию равно 7.
* Скоро! Разрабатывается [Firefox-расширение](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/commit/4750e24ae70d6897b0f9072dc7350ff581d17ec2).
* Исправлено зависание браузера при получении новых постов.
* Исправлено раскрытие картинок "В посте".
* Исправлено раскрытие картинок на бордах, где не указан их размер (напр. [2chan](http://dat.2chan.net/b)). Картинки при раскрытии сначала загружаются полностью, а потом корректно разворачиваются.

[2015.11.29](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/0231d99f7aef44de5e5129ecfd55d83e4bc986ea/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/0231d99f7aef44de5e5129ecfd55d83e4bc986ea/src/Dollchan_Extension_Tools.es6.user.js)

* Исправлена утечка памяти, связанная с ajax-загрузкой.
* Сообщения о причинах скрытия теперь хранятся в sessionStorage и всегда отображаются в заголовках постов.
* Исправлены проблемы с постингом и обновлением Избранного.
* Исправлена загрузка страниц в хроморасширении.

[2015.11.26](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7b2d9405604c9df6534af998f8bf359e0745c63b/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7b2d9405604c9df6534af998f8bf359e0745c63b/src/Dollchan_Extension_Tools.es6.user.js)

* Детект своих постов там, где это реализовано в движке: `2ch.hk`, `4chan.org`, `2--ch.ru`, Tinyboard-доски. >>Ссылки на ваши посты помечаются как `(You)`.
* Исправлен постинг в тредах на Tinyboard-досках, ошибка "You like a bot" больше не мешает. Исправлены проблемы с кешированием.
* Исправлены многие мелкоборды. `2--ch.ru`, `2chru.net`, `02ch.su`, `dva-ch.net`, клоны нульчана, борды на кусабе, прочие борды. Улучшена поддержка неизвестных борд.
* Автообновление капчи раз в 5 минут.
* Улучшена поддержка рекапчи всех типов на всех бордах.
* Общее улучшение работы с капчей на всех известных бордах. Адаптивное изменение капчи на `2ch.hk`, `krautchan.net`, `8ch.net` и других: капча скрывается, если ее вводить не надо, и появляется даже если встроенные скрипты отключены. Исправлен быстрый ввод (eng/ru).
* На `dobrochan.com` исправлены проблемы с постингом и адаптивностью капчи.
* На `arhivach.org` исправлено раскрытие картинок.
* Новая опция `Форма` > Скрывать `Тему`. Скрывает поле "Тема" в форме.
* В меню кнопки скрытия появился пункт `Скрывать с ответами`. Скрывает пост и все дерево ответов от него.
* Новая фича - бесконечная прокрутка страниц (инфинитискролл)! Опция `Общее` > `Бесконечная прокрутка`.
* Новая опция `Посты` > `Выборочный фон кнопок постов`. Изменение стиля кнопок происходит без перезагрузки страницы.
* Все кнопки постов перерисованы в векторном формате `SVG`.
* Форма быстрого ответа теперь не пропадает при ошибках отправки.
* Новая фича: при раскрытии тредов на левом краю экрана появляется панель с кнопками навигации по треду: перемещение к оп-посту и перемещение в конец треда.
* Теперь скрытие постов через превью и разворот тредов происходит без скачков.
* Широкое использование [классов](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes) в ES6-версии скрипта.
* На `2ch.hk` исправлено поле поиска на доске.
* Теперь при отключенной опции `Настройки` > `Посты` > `Ответ` клик по номеру поста выполняет те же функции, что и клик по кнопке быстрого ответа. Опция `Настройки` > `Ссылки` > `Вставлять >>ссылку по клику на №поста*` должна быть включена.
* На `4chan.org` текстовая панель теперь скрывается, если нельзя постить спойлеры.
* Исправлена кнопка обновления тредов при отключенном апдейтере.
* Новая опция: `Настройки` > `Посты` > `Показывать только оп-посты в списке тредов*`. Теперь все посты на странице кроме оп-постов скрываются, а под каждым тредом появляется кнопка `[Показать посты]`, позволяющая вернуть тред в первоначальный вид.

[2015.10.20](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2b4e50f868d1a9a333705808aa757f5a6bf361a5/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/2b4e50f868d1a9a333705808aa757f5a6bf361a5/src/Dollchan_Extension_Tools.es6.user.js)

* В меню раскрытия треда добавляется опция `Показать еще 10`. Подгружает 10 постов из глубины треда и новые посты в конце.
* Для `iichan.hk` добавлена кнопка `Каталог` на панели скрипта.
* На `2ch.hk` исправлено отображение капчи.
* Возможность импортировать/экспортировать настройки через `.json` файл. Окно `Настройки` > кнопка `Файл`.
* Новый стиль: `Настройки` > `Общее` > `[Transparent blue] Стиль скрипта`.
* В `Избранном` надписи `HTTP [404] Not Found` и `Closed` заменены иконками.
* Окно `Избранное` теперь можно ресайзить по ширине.
* Изменена красная кнопка в центре тамбнейла видео.
* В окне `Видео-ссылки` слева от ссылок появились кнопки '>'. Клик по ним направляет к оригинальному посту, где запощено видео. Также изменены кнопки сворачивания списка и разворачивания видео.
* Окна `Настройки`/`Избранное`/`Скрытое`/`Видео` теперь адекватно реагируют на нехватку места на экране. Справа от окон появляются скроллеры.
* Выделение постов по клику на >>ссылку теперь такое же, как при клавиатурной навигации `J/K/N/M`, с красными полосками по бокам поста.
* Исправлен счетчик новых постов `Избранном`.
* При переходе по ссылке в `Избранном`, его окно будет оставаться открытым, если переход произошел в той же вкладке.
* В заголовке `Настроек`/`Избранного`/`Скрытого`/`Видео` появляются кнопки "Прикрепить/Открепить", как в форме быстрого ответа. После нажатия они становятся полноценными окнами, которые можно перетаскивать.
* Добавлена кнопка закрытия для `Настроек`/`Избранного`/`Скрытого`/`Видео`.

[2015.8.27](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6359368ee43bedd11fed86b5dab674c954a2e3d8/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/6359368ee43bedd11fed86b5dab674c954a2e3d8/src/Dollchan_Extension_Tools.es6.user.js)

* Теперь добавленные вручную треды помечаются в `Избранном` звездочкой.
* При открытии новой вкладки с избранным тредом, новые посты теперь подсвечиваются синим.
* Исправлена загрузка на tinyboard-досках (`latchan.lv`, `lainchan.org` и пр.).
* `iichan.hk`: исправлено положение кнопки `[Назад]`, исправлена подсветка постов по хеш-адресу #xxxxxxx.
* `syn-ch.ru`: исправлено отображение времени.
* `2ch.hk`: принудительное отключение "бесконечной прокрутки" страниц, исправлена карта ответов в оп-постах.
* Исправлено раскрытие тредов.
* Для `[Text] Кнопок постов` изменены некоторые иконки: "🔎", "⬍", "★".
* `dobrochan.org`: исправлен апдейтер тредов, отключен родной авторесайз поля ввода текста, исправлено зачеркивание ссылок на скрытые посты.
* Синхронизация изменения и отключения громкости webm между всеми вкладками.
* `archivach.org`: исправлены ссылки в Избранном.
* `ponyach.ru`: исправлена совместимость с редактированием постов. Включен HTML5 постинг.
* Исправлена совместимость с `NoScript` (ошибка `HTTP [undefined] undefined`).
* Новая опция `Посты` > `Кнопки получения новых постов в списке тредов`.
* Хоткей `Alt+V` для кнопки "Видео" на панели скрипта.
* `ponychan.net`: исправлена поддержка tinyboard, автораскрытие mature тредов и картинок.
* Исправлены webm-тамбнейлы при сохранении треда через панель скрипта.
* `Избранное` теперь ссылается на последний пост при предыдущем посещении треда.
* Исправлена опция `Растягивать посты по ширине экрана` на `krautchan.net`.
* Изменена опция `Картинки` > `Скачивать полные версии картинок*` на селектор. Варианты выбора: `Откл.`, `Все подряд`, `Только GIF`, `Кроме GIF`.

[2015.7.2](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1141b7e82df6c848fd1d8bb8020076ab56d944cd/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1141b7e82df6c848fd1d8bb8020076ab56d944cd/src/Dollchan_Extension_Tools.es6.user.js)

* Исправлено отображение картинок в уведомлениях рабочего стола.
* Убран прогрессбар при отправке постов без картинок.
* Использование oembed-запросов для получения заголовков youtube-ссылок, если поле `Ссылки` > `Ключ YouTube API*` пустое, либо ключ неверный. При этом по наведению на ссылки указывается только автор видео. При использовании ключа (см. https://developers.google.com/youtube/registering_an_application) указываются также количество просмотров и дата загрузки видео.
* Некоторые исправления для `arhivach.org`.
* Улучшено автоскрытие вайпа и уведомления об автоскрытии постов.
* `304` ответы от сервера теперь не обрабатываются парсером.
* Исправлены командные кнопки macintosh.

[2015.6.10](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/5a02a0e7a9ce64bb3d4cb2f4cb0213ca225d3a28/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/5a02a0e7a9ce64bb3d4cb2f4cb0213ca225d3a28/src/Dollchan_Extension_Tools.es6.user.js)

* Исправлен постинг на `2ch.hk`.
* Исправлен постинг картинок при выбранном `[Стандарт] Кнопки разметки текста`.
* Исправлено раскрытие тредов.
* Исправлено влияние хоткеев на поля ввода.
* Добавлено поле в настройках `Ссылки` > `Ключ YouTube API*`: YouTube начал требовать пользовательский ключ при доступе к информации о видео.
* Добавлены скроллбары для слишком больших уведомлений об ошибке.
* Исправлено повторное цитирование текста при быстром ответе.
* Исправлен постинг с доски.
* Исправлен `#ihash` спелл в старой опере.
* Исправлено мигание фавикона после ошибки.
* Исправлено удаление имен файлов.
* Поддержка имиджбордов на движке Claire (`rchan.ru`, `kurisu.ru`, etc).
* Исправлена поддержка старой рекапчи.
* Новая опция: `Форма` > `Вставлять пробел при цитировании "> "`.
* Теперь треды не добавляются автоматически в избранное при ошибке отправки поста.

[2015.4.20](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/647362f87fa76d424d11b34121fa36b101a54610/Dollchan_Extension_Tools.user.js) |
[ESNext](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/647362f87fa76d424d11b34121fa36b101a54610/src/Dollchan_Extension_Tools.es6.user.js)

* Теперь, при раскрытии картинок из превью, они не исчезают при убирании с них курсора.
* Новая опция: `Картинки` > `Скрывать имена картинок*`. Скрывает имена картинок, оставляя видимыми расширения.
* На `8chan.net` исправлен постинг, доступна опция `Область превью картинок вместо кнопки "Файл"`.
* Убрана устаревшая опция "HD" для youtube плеера.
* Убрана опция `Посты` > `Без прокрутки в постах`.
* Возможность делать картинки-спойлеры со включенной опцией `Область превью картинок вместо кнопки "Файл"`. На соответствующих досках (позволяющих спойлерить картинки) рядом с кнопкой `Удалить файл` появляется чекбокс `Спойлер`.
* Добавлены красные кнопки для превью ютуб-ссылок. Включен автоплей видео по клику на превью.
* На `2ch.hk` возвращено отображение номеров постов вместо `xxx`.
* Добавлены опции отображения кнопок постов: `Посты > Скрытие`, `Посты > Ответ`.
* New! Отображение прогресса и скорости загрузки постов на сервер.
* Новая опция `Посты` > `Растягивать посты по ширине экрана`.
* Исправлена работа в Safari.
* Использование ECMAScript 6. Скрипт будет разрабатываться с поддержкой этого стандарта. На данный момент ES6 поддерживается только в Firefox 36 и выше. Доступны две версии скрипта: [Dollchan-Extension-Tools.es6.user.js](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/master/src/Dollchan_Extension_Tools.es6.user.js): разрабатываемый скрипт с поддержкой ES6; [Dollchan-Extension-Tools.user.js](https://raw.github.com/SthephanShinkufag/Dollchan-Extension-Tools/master/Dollchan_Extension_Tools.user.js): скомпилированныйиз ES6 в ES5 скрипт для остальных браузеров, не поддерживающих ES6.
* Исправлен детектор рарджпегов.
* Новая опция: `Ссылки` > `Удалять из карты ответов`. Удаляет >>ссылки на скрытые посты в карте ответов.
* В меню соуса картинки добавлен поиск по Yandex.
* Апдейтер тредов теперь блокируется при отправке постов и стартует заново по окончанию отправки.
* Улучшено отображение производительности во вкладке `Инфо`.
* Запоминается положение скролла в треде при перезагрузке страницы.

[2015.1.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/84a0b255afe1c44e8084656843454a3ce5934a9a/Dollchan_Extension_Tools.user.js)

* На `8ch.net` исправлено раскрытие картинок в посте.
* Исправлена работа на `4chan.org`.
* Новая фича - выделение рамкой >>ссылок, по которым появляются превью постов.
* Исправлен антивайп-детектор.
* Исправлено раскрытие тредов.
* Уменьшено потребление памяти скриптом.
* На `dobrochan.ru` справлен постинг.
* Исправлена кнопка "Страница" в избранном.
* Плейер к Vocaroo-ссылкам теперь доступен только для http-ресурсов.
* Исправлено удаление скрытых постов.

[2015.1.18](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e5736eb60f8adfa60b81baddcab567fc736614eb/Dollchan_Extension_Tools.user.js)

* Исправлено звуковое оповещение о новых постах.
* Новая опция `Посты` > `Обратный счетчик секунд до обновления`.
* Добавлен счетчик таймера автоподгрузки треда рядом с кнопкой `[Получить новые посты]`.
* Исправлено создание треда после быстрого ответа на нулевой.
* На tinyboard-досках исправлены нативные youtube видео, добавлкна кнопка `Каталог` на панели скрипта.
* В `Избранном` теперь запоминаются состояния тредов: Not Found, Closed. Закрытые треды не проверяются кнопкой `"Обновить"`.
* На `krautchan.net` исправлено отображение ссылок на удаленные треды (помечаются как `>>123456 [del]`).
* Более плавная анимация уведомлений.
* Исправлен ютуб-список (кнопка `Видео-ссылки` на панели скрипта).
* На `ponya.ch` и `ernstchan.com` исправлена мультизагрузка файлов.
* На `4chan.org` исправлена поддержка Google-капчи, разворот картинок.
* На `2ch.hk` исправлена поддержка Google-капчи, загрузка картинок, отображение ошибок.
* Инициирована поддержка `archivach.org`, исправлены `hii.pm` и `dobrochan.ru`.
* Рядом с youtube-плеером добавлена кнопка увеличения/уменьшения его размеров.

[2014.10.23](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7628b02fa5a3441d18bd9c3f507c4f8057dfe85e/Dollchan_Extension_Tools.user.js)

* Новая опция: `Форма` > `Скрыть [x] имя`. Скрывает поле "Имя" в форме ответа.
* Новая опция: `Ссылки` > `[x] Вставлять >>ссылку при ответе на оп-пост на доске`.
* Новая опция: `Ссылки` > `Плеер к Vocaroo ссылкам*`.
* Исправлена работа спелла `#ihash` в Firefox.
* Кнопка сажи в форме ответа теперь занимает меньше места.
* Окно быстрого ответа в плавающем режиме теперь прилипает к краям экрана при перетаскивании и изменении размера.
* На бордах с возможностью постить несколько картинок, превью загружаемых файлов уменьшены и помещены под текстовую область.
* Значительно уменьшен размер формы быстрого ответа при отключенной опции `Форма` > `Область превью картинок вместо кнопки "Файл"` и на досках с постингом нескольких картинок: убраны боковые подсказки ("Имя"\"Тема"\"E-mail"), и помещены в плейсхолдер полей ввода.
* Теперь быстрый ответ в плавающем режиме имеет ресайзеры по краям окошка. Убран угловой ресайзер текстового поля. Потяните за край окна, чтобы изменить его размер. В режиме быстрого ответа в постах текстовая область по-прежнему имеет угловой ресайзер.
* Оптимизация кода загрузки и парсинга страниц.
* Новая опция: `Общее` > `Список доменов, запрещающих запуск скрипта:`.

[2014.10.11](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/9df760098b52491a042af4019dd09768884cc310/Dollchan_Extension_Tools.user.js)

* Улучшено раскрытие спойлеров.
* Теперь быстрый ответ можно перетаскивать, закрывать, и переключать из оконного обратно в `inline` режим. Для переключения нажмите на кнопку `❐` в заголовке формы. Для закрытия формы нажмите `✖`.
* Для недоступных (404 и т.п.) тредов теперь фавикон мигает значком "Недоступно" при неактивной вкладке.
* Добавлена подсказка к картинкам: "[Click] открыть в посте, [Ctrl+Click] в центре".
* Исправлено проигрывание webm-файлов из превью постов.
* Добавлена опция `Картинки` > `Добавлять кнопки навигации по картинкам`.
* Исправлены некоторые мелкоборды.
* Исправлен постинг картинок на `dobrochan`.
* На `2ch.hk` исправлена автоподгрузка при "Ошибке 400", постинг с сажей, отображение закрепленных тредов.
* Исправлена навигация по >>ссылкам на скрытыте посты.
* Теперь в расширении для хрома, если при попытке записи в синхронизируемое хранилище `storage.sync` произойдет превышение лимита, то эти данные будут писаться в `storage.local`, и читаться оттуда же. Все остальное будет продолжать храниться в storage.sync. Если данная запись впоследствии будет меньше лимита, то она перенесется обратно из storage.local в storage.sync.
* Добавлены тултипы к кнопкам добавления в избранное в оп-посте.
* На доске в быстром ответе теперь не вставляется >>ссылка на оп-посты.
* Изменен алгоритм клика по номеру поста при включенной опции `Вставлять >>ссылку по клику на №поста*`. Если вы не в треде (на доске) и форма быстрого ответа закрыта, то идет перенаправление на страницу треда. Если открыта форма быстрого ответа, либо вы в треде и все основные формы скрыты (вверху и внизу), то нажатие идентично нажатию на кнопку быстрого ответа, за исключением того, что со >>ссылкой не вставляются переносы строки. При этом, форма быстрого ответа перемещается к посту, на номер которого нажали. Если вы в треде, и основная форма (внизу или вверху) открыта, то номер поста вставляется в основную форму, без переносов строки.

[2014.9.30](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/05d02e52580e143ac32e786b7964977bf4ecd273/Dollchan_Extension_Tools.user.js)

* Исправлен css `Настроек`, `Избранного` и `Скрытого`.
* Нажатие на номер поста при наличии формы быстрого ответа на доске перемещает ее к этому посту.
* Хоткей `R` теперь всегда вызывает быстрый ответ.
* Исправлена работа на `syn-ch.ru`, `8chan.co`, `2chru.net`, `4chan.org`, `2ch.hk` и кусаба-досках.
* Поддержка плейлистов `&list=ID` в адресе youtube-ссылок.

[2014.9.22](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8c7961cf0da51f1702dbded6ce4edce08c3ea80f/Dollchan_Extension_Tools.user.js)

* Исправлено отображение раскрытых спойлеров.
* Возможность сохранить весь тред с рабочим скриптом на диск. Кнопка `Сохранить на диск` на панели теперь вызывает меню: `Скачать тред` и `Скачать картинки`. Первый пункт сохраняет локально тред со слегка урезанным, но полностью рабочим на автономной странице куклоскриптом (без формы ответа, и некоторых кнопок, отвечающих за апдейтер треда)
* Скрипт теперь запускается на сохраненных локально страницах. Имя html-файла предпочтительно `домен-доска-номерТреда.html`. Пример: файл `iichan.hk-b-3170367.html`.
* Исправлена ошибка при отправке постов на kusaba-досках.
* К Vimeo-ссылкам теперь загружаются названия.

[2014.9.12](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/041c061664e462dbe423d16c111d122918c9b465/Dollchan_Extension_Tools.user.js)

* Плейер в окне `Видео-ссылок` автоматически проигрывает следющее видео по окончании текущего.
* Новая кнопка на панели скрипта: `Видео-ссылки`. Вызывает закрепленный возле панели список ссылок на Youtube и Vimeo, содержащихся на странице, а также плейер к ним. Можно смотреть видео/стримы и одновременно скроллить тред.

[2014.8.26](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/218241d516e30038b0af6937de39754142a871e3/Dollchan_Extension_Tools.user.js)

* Добавлена опция `Картинки` > `Минимальный размер изображения (px)`
* Добавлена опция `Картинки` > `Чувствительность зума изображений [1-100]`

[2014.8.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/8b6e634d39b28ce662b5040fcea656bd12832c4d/Dollchan_Extension_Tools.user.js)

* Поддержка нового движка на `2ch.hk`.
* Новая фича: хранение и отображение новых постов в `Избранном`.
* Исправлена работа на досках без тредов.
* В `Chrome` исправлена работа на `4chan.org` и скрытие постов.
* Исправлена работа асинхронных спеллов.

[2014.7.25](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7f61353bd6d73875b4192d3ff4c8c3fa8922fad2/Dollchan_Extension_Tools.user.js)

* Для расширения в `Chrome` доступно `chrome.storage API`: глобальное хранилище, позволяющее синхронизировать ваши настройки на любом компьютере с браузером `Chrome`. Достаточно везде выполнить вход под одним аккаунтом, введя в настройках всех браузеров ваш логин `gmail` и пароль. Все существующие ранее настройки пользователя сохраняются, и импортируются из `localStorage` в новое хранилище. Для этого необходимо зайти на все ранее посещаемые имиджборды, их настройки объединятся в общем глобальном хранилище на сервере Google.
* В `Избранном` заголовки досок теперь представлены в виде ссылок на соответствующую нулевую страницу. Для преобразования посетите нужные вам доски, и добавьте там любой тред в `Избранное`.
* Исправлена работа в `Firefox 29-30` + `Greasemonkey 2.0`. Изменен [способ установки](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/installation) для более старых версий `Firefox`: 

[2014.7.21](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/ad78d6ca6705b5a3cb8ffdca9324bfdb11b61846/Dollchan_Extension_Tools.user.js)

* Новая опция `Общее` > `Область превью картинок вместо кнопки "Файл"`. Превью файла теперь поддерживает перетягивание (drag-n-drop).
* Сброс подсвечивания синим цветом новых постов теперь доступен по клику (помимо нажатия клавиши `Esc`).
* Исправлено отправление постов на `2ch.hk`.
* Исправлен аякс на `dobrochan.com`. Детектируются удаленные и добавленные модератором посты.
* Исправлена работа в некоторых браузерах (Opera Presto, Maxton)
* Скрипт переписан для поддержки асинхронных конфигов.

[2014.7.11](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/1ff57463b2f7460a8c507d9f1d406db8838858f4/Dollchan_Extension_Tools.user.js)

* Убрано поле `Файл` из формы ответа. Загрузка картинки происходит по клику на поле слева от текстового поля (надпись `Нет файла`). Поддерживаются борды с несколькими картинками в посте - `krautchan.net`, `dobrochan.com`, `2--ch.ru`. Новые иконки для кнопок удаления и встраивания в картинки.
* Теперь возле поля `Файл` формы ответа будет отображаться уменьшенное превью выбранной картинки.
* Добавлена опция `Общее` > `Включать скрипт только на этом сайте`. Отключает скрипт на всех сайтах, кроме текущего. При этом, на других имиджбордах будет отображаться упрощенная панель скрипта с кнопкой включения. Таким образом, можно включать скрипт выборочно на отдельных ресурсах.
* Отображение автора видео и количества просмотров при наведении на ютуб-ссылку. Требует включенную опцию `Ссылки` > `Загружать названия к YouTube-ссылкам*`.
* Добавлены описания к кнопкам постов.
* В превью постов добавлена кнопка: `закрепить превью`. Клик по ней отключает таймер пропадания, тем самым вся плавающая ветка дискуссии вплоть до закрепленного поста останется на странице. Повторный клик по кнопке запускает таймер пропадания, и превью снова могут исчезать, если над ними нет курсора.

[2014.6.18](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/3497fee20263f9d82b98bc5ac30bc70348455399/Dollchan_Extension_Tools.user.js)

* При отправке постов теперь не происходит лишний аякс-запрос.
* Навигация между изображениями, а также раскрытие всех картинок в треде теперь работают и с изображениями, добавленными к .jpg- .png- и .gif-ссылкам.
* Переписаны функции, работающие с изображениями, в т.ч. раскрытие и навигация.
* Создано [расширение для Chrome](https://chrome.google.com/webstore/detail/dollchan-extension-tools/ipnoalfffblkaodfmipjjgkfbgcfadad).
* Исправлена поддержка `dobrochan.org`.
* Исправлено раскрытие предзагруженных картинок и webm.

[2014.5.29](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/616e1ae25a8d949ae09cd2c56eb7e58cf7c90e67/Dollchan_Extension_Tools.user.js)

* В `Chrome+Tampermonkey` исправлены тормоза и зависания в тредах.
* На `krautchan.net` исправлены webm.
* Исправлены ошибки на `4chan.org`.
* Возможность постить одинаковые webm-файлы.

[2014.4.9](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/7a0b865a8dcbdc2f123e69ccb86de3227b44c53b/Dollchan_Extension_Tools.user.js)

* Новая опция: `Посты` > `Оповещать об ошибке отправки поста в заголовке`.
* Новая опция: `Картинки` > `Показывать контрол-бар для webm-файлов` (по умолчанию включено).
* Новая опция: `Картинки` > `Громкость по умолчанию для webm-файлов` (по умолчанию равно 0, максимум 100).
* Поддержка `.webm` файлов: раскрытие по клику, предзагрузка.
* Поддержка `0-chan.hk`, `0-chan.ru`, `2chru.net`, `2-chru.net`.

[2014.4.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/0b54c77673efc9b55989331a005200dd4382c387/Dollchan_Extension_Tools.user.js)

* На панели добавлена кнопка включения/выключения скрипта.
* На `dvach.net` исправлена капча.
* Исправлен фокус вкладок при переключении через `Alt+Tab` и при минимизации окна в `Опере 12`.
* Ajax-апдейтер тредов теперь работает быстрее и не информирует об `Ошибке 304`.
* Регекспы спеллов `#rep` и `#outrep` теперь проверяются на валидность.
* В Хроме исправлено закрытие раскрытых картинок
* Активная форма ответа (под постом или в низу треда) остается на месте, если были загружены новые посты.
* В `Опере 12` для `2ch.hk` исправлена работа капчи.
* Исправлено несколько багов, приводивших к некорректному вычислению ширины раскрытого `[В посте]` изображения.
* Добавлены кнопки листания раскрытых картинок на странице. Доступно при включенной опции `[По центру] раскрывать изображения по клику`.
* Доступны хоткеи для навигации по раскрытым картинкам - `Ctrl+Left` и `Ctrl+Right`.
* Корректно работают поля ввода файлов на `krautchan.net`, частично работает прогрессбар.
* На `dobrochan.com` исправлены загрузка и удаление постов.
* Новая опция `Фильтры` > `Сортировать спеллы и удалять дубликаты`.
* Скрипт загружает капчу только при вызове формы ответа.
* Кнопка `Сохранить изображения из треда` теперь работает корректно при включенной предзагрузке.
* Исправлена инициализация скрипта на пустых бордах без тредов.
* Доступен счетчик скрытых тредов. `Настройка > Инфо > Скрытые треды:`.


[2014.2.17](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/4158b0ae42cd2afd7768759f5f824c6c2cd497e7/Dollchan_Extension_Tools.user.js)

* Экран теперь не скачет при разворачивании и сворачивании треда.
* Текущая ссылка, для которой отображается видео-плейер, теперь выделяется указателем.
* Для режима `[Превью+Плейер] к YouTube-ссылкам*` теперь, если нажать на ссылку с видео, тамбнейл которого уже показывается, то вместо его пропадания отобразится плейер. При повторном клике опять отобразится тамбнейл.
* Исправлена ошибка: не очищалось поле `Файл` после перезагрузки страницы.
* Исправлена очистка EXIF (Ошибка "Неподдерживаемый формат файла" при отправке .jpg картинок).
* Убрана опция `[HTML5 video]`. (Ввозможность прямого доступа к потоковому видео youtube, в связи с агрессивной политикой их шифрования в Google)
* Детектор видео теперь поддерживает сервис Vimeo, аналогично плейеру YouTube.
* Добавлена кнопка `Предзагрузка картинок` на панели скрипта. Можно включать предзагрузку в отдельных тредах, не включая ее глобально.
* Поддержка флага `m` в регекспах спеллов.

[2014.2.3](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/9c31501057f59ddfbfec9479ecd4d3c6fad65c41/Dollchan_Extension_Tools.user.js)

* Исправлена поддержка `ernstchan.com`, `urupchan.ru`, `2chru.net`, `2--ch.su`, `urupchan.ru`, `lambdadelta.net`, `9ch.ru`, `syn-ch.ru`. См. [Поддерживаемые имиджборды](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/supported)
* Отображение времени в ссылках youtube с временным указателем.
* Исправлена работа кнопок текстовой разметки.
* Добавлена кнопка генерации пароля. `Настройки > Форма > Постоянный пароль > кнопка "Сменить"`
* Исправлено удаление постов из загруженых через ajax досок.
* Анимация подгрузки постов в треде.
* Добавлены хоткеи для кнопок разметки. См. `Настройки > Общее > Навигация с помощью клавиатуры > Правка`.
* Опция `Зачеркивать >>ссылки на скрытые посты` теперь работает для загруженных постов.
* На `4chan.org` исправлено скрытие по `#ihash`.
* В превью поста добавлены кнопка скрытия и кнопка ответа.
* Оптимизация загрузки на `2ch.hk`.
* Исправлен разворот картинок (в т.ч. NSFW на dobrochan.com).
* Исправлен fullscreen режим для youtube.
* Исправление ошибок автообновления треда.
* Горячие клавиши теперь показываются в подписях к кнопкам главной панели.
* Firefox < 16 версии больше не поддерживается.
* На `dobrochan.com` и `krautchan.net` исправлена загрузка страниц.

[2013.11.5](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/e3df87df19f91992f4b224fd93548b00a186c8ea/Dollchan_Extension_Tools.user.js)

* Новый пункт меню `Скрывать имя` для кнопки скрытия поста. Можно скрывать неймфагов.
* Новая опция `Посты` > `Выделять новые посты при переключении на тред`. Загруженные посты теперь подсвечиваются синими краями. Выделение снимается нажатием `Esc`.
* Новая опция `Посты` > `Не показывать номер ошибки в заголовке`.
* Панель скрипта: На нулевой странице теперь не отображается кнопка `Назад`, а на последней странице: кнопка `Вперёд`.
* Клавиатурная навигация: теперь работает глобально и настраивается пользователем через `Общие` > `Навигация с помощью клавиатуры` > `Правка` (список хоткеев там же). `Ctrl+Стрелки` теперь работают из текстовых полей. `Ctrl+Правая стрелка` переходит на следующую страницу после конечной с учётом нескольких загруженных страниц. Т.е. если на второй странице загрузить три страницы, то `Ctrl+Правая стрелка` перейдёт на пятую страницу. `Ctrl+Правая стрелка` теперь не переходит на несуществующую страницу, если конечная страница на доске является последней. `Ctrl+Левая стрелка` теперь не обновляет страницу, если была применена на нулевой. `J` и `K` `N` и `M`, теперь игнорируют скрытые посты.
* Загрузка нескольких страниц: Страницы теперь всегда загружаются начиная с текущей включительно. Количество загружаемых страниц теперь ограничено количеством страниц на доске. Т.е. если всего страниц пять и на третьей странице загрузить пять страниц, то загрузятся только две. Нормальная обработка ошибок загрузки. Раньше из-за ошибок загрузка страниц просто не завершалась.
* В хроме доступна опция `Посты` > `Мигать фавиконом при новых постах`.
* На `2ch.hk` исправлен детектор движка, исправлено обновлне капчи, исправлена работа с заголовками вкладок, исправлено зависание таблички "проверка" после отправки поста.
* Исправлены ошибки на `dobrochan.org`.
* Исправлены ошибки на `krautchan.net`.
* Исправлен таймаут загрузки названий youtube-ссылок (30сек на 30 ссылок).
* Ускорено построение карты ответов.
* Исправлена загрузка тредов.
* Исправлен детектор удаленных постов.
* Исправлен aspect ratio у разворачиваемых картинок.
* Исправлена загрузка сокращенных постов.
* Исправление работы на бордах без отдельных нод тредов (`wakachan.org`).
* На `4chan.org` исправлена работа кнопок удаления постов.
* Новая опция `Посты` > 'Стиль кнопок постов*'.
* Исправлен разворот картинок при включенной опции `Скачивать полные версии изображений*`.
* В хроме исправлен ресайзер текстового поля.
* Изменено отображение кнопок постов в текстовом формате.
* Исправление кода скрытия постов и применения спеллов.
* Новая опция: `Картинки` > `Уменьшать в экран большие изображения`.
* Опции, связанные с изображениями, вынесены в отдельную вкладку - `Картинки`.

[2013.7.28](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/raw/435c8739e58d4cf9a4e4f0c596a159ec4070c181/Dollchan_Extension_Tools.user.js)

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