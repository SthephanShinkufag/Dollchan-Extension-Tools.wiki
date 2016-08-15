[[Read in english](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/CSS-tricks-english)]

# CSS трюки

Некоторые из хотелок пользователей могут быть решены при помощи CSS.
Здесь указаны некоторые CSS-выражения, которые могут быть вам полезны.
Чтобы их применить, откройте окно `"Настройки"` > вкладка `"Общее"` > включите опцию `"Пользовательский CSS"` и нажмите кнопку `"Правка"`. После ввода ваших выражений нажмите кнопку `"Сохранить"`, чтобы изменения применились.

**Как скрыть кнопки на панели?**

```css
#ID { display: none; }
```

где ID =

* "Скрытое" &mdash; `de-panel-hid`
* "Видео" &mdash; `de-panel-vid`
* "Предыдущая страница" &mdash; `de-panel-goback`
* "Следующая страница" &mdash; `de-panel-gonext`
* "В начало сраницы" &mdash; `de-panel-goup`
* "В конец страницы" &mdash; `de-panel-godown`
* "Раскрыть все картинки" &mdash; `de-panel-expimg`
* "Маскировать картинки" &mdash; `de-panel-maskimg`
* "Предзагрузка картинок" &mdash; `de-panel-preimg`
* "Сохранить на диск" &mdash; `de-panel-savethr`
* "Звуковое оповещение" &mdash; `de-panel-audio-off`
* "Каталог" &mdash; `de-panel-catalog`
* "Выключение скрипта" &mdash; `de-panel-enable`
* "Счетчик постов/картинок" &mdash; `de-panel-info`

**Как разместить панель скрипта по центру окна браузера?**
 
```css
#de-panel { right: 50%; transform: translateX(50%); border-radius: 15px 15px 0px 0px; }
```

**Как разместить весь тред по центру страницы?**

```css
body { margin: auto; width: 1000px; }
```

**Как закрепить панель скрипта наверху, как это было до выпила функции `"Прикрепить главную панель"`?**

```css
#de-main { margin-top: 0; }
#de-panel { position: static; width: auto; float: left; }
```

**Как отключить счетчик постящих на панели скрипта, не трогая остальные счетчики?**

```css
#de-panel-info-acount { display: none; }
```

**Как отключить пометку `(OP)` у `>>ссылок` на оп-пост?**

```css
.de-ref-op::after { content: none; }
```

**Как сделать квадратные скобки в `>>ссылках` на оп-пост? `>>123456[OP]`**

```css
.de-ref-op::after { content: " [OP]"; }
.de-ref-op.de-ref-my::after { content: " [OP](You)"; }
```

**Как убрать пометку `(You)` у `>>ссылок` на ваши посты?**

```css
.de-ref-my::after { content: none; }
.de-ref-del.de-ref-my::after { content: " (Del)"; }
.de-ref-op.de-ref-my::after { content: " (OP)"; }
```

**Как убрать надпись `"Страница 1"` при бесконечной прокрутке?**

```css
.de-page-num { display: none; }
```

**Как отключить панель навигации слева при разворачивании треда?**
```css
#de-thr-navpanel { display: none !important; }
```

**Как убрать рамку вокруг `>>ссылок` при наведении?**

```css
.de-link-parent { outline: none !important; }
```

**Как убрать причины скрытия постов? `autohide #blabla(...)`**

```css
.de-post-note { display: none; }
```

**Как убрать `>>` перед кнопкой `">> [Получить новые посты]"`?**

```css
.de-thread-buttons::before { content: none; }
```

**Как вернуть квадратные скобки `[123]` вокруг счетчиков постов в `Избранном`?**

```css
.de-fav-inf-old::before {
    content: "[";
    color: black;
}
.de-fav-inf-old::after {
    content: "]";
    color: black;
}
```

Вместо `black` подставьте свой цвет, например `#800000` для `iichan.hk`.

**Как сделать поворот на 90º раскрытых по центру картинок/вебм?**

```css
.de-img-center { transform: rotate(90deg); }
```

**Как убрать со страницы удаленные модератором (или кем-то) посты?**

```css
.de-wrap-removed { display: none; }
```

**Как убрать кнопку `"edit"` на доброчане?**

```css
.edit_.icon { display: none; }
```

**Как вернуть старую иконку раскрытия всех картинок ("Лупа") на панели скрипта?**

```css
#de-panel-expimg > .de-panel-svg { display: none; }

#de-panel-expimg { background-image: url(data:image/gif;base64,R0lGODlhGQAZAIAAAPDw8P///yH5BAEAAAEALAAAAAAZABkAQAI9jI+pGwDn4GPL2Wep3rxXFEFel42mBE6kcYXqFqYnVc72jTPtS/KNr5OJOJMdq4diAXWvS065NNVwseehAAA7); background-repeat: no-repeat; background-position: center; }
```

**Как вручную перекрасить кнопки постов?**

```css
.ID { color: yellow; fill: red; }
```

где `color` - цвет содержимого кнопки, `fill` - цвет фона кнопки,
ID = 

* "Скрыть пост" &mdash; `de-btn-hide`
* "Раскрыть пост" &mdash; `de-btn-unhide`
* "Скрыть пост", если пост был раскрыт пользователем &mdash; `de-btn-hide-user`
* "Раскрыть пост", если пост был скрыт пользователем &mdash; `de-btn-unhide-user`
* "Быстрый ответ" &mdash; `de-btn-rep`
* "Развернуть тред" &mdash; `de-btn-expthr`
* "Добавить тред Избранное" &mdash; `de-btn-fav`
* "Добавить тред Избранное", если тред уже в Избранном &mdash; `de-btn-fav-sel`
* "Поиск картинки" &mdash; `de-btn-src`
* "Закрепить превью" &mdash; `de-btn-stick`
* "Закрепить превью", если превью поста уже закреплено &mdash; `de-btn-stick-on`
* "Индикатор сажи" &mdash; `de-btn-sage`

Пример. Сделать фоном всех кнопок постов украинский флаг:

```css
.de-btn-expthr, .de-btn-fav, .de-btn-fav-sel, .de-btn-hide, .de-btn-hide-user, .de-btn-unhide, .de-btn-unhide-user, .de-btn-rep, .de-btn-sage, .de-btn-src, .de-btn-stick, .de-btn-stick-on { color: white; fill: url(data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20xmlns%3Axlink%3D%22http%3A%2F%2Fwww.w3.org%2F1999%2Fxlink%22%3E%3Cdefs%3E%3ClinearGradient%20id%3D%22gradient%22%20gradientUnits%3D%22userSpaceOnUse%22%20x1%3D%2250%25%22%20y1%3D%220%25%22%20y2%3D%22100%25%22%20x2%3D%2250%25%22%3E%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%230057b8%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23ffd700%22%2F%3E%3C%2FlinearGradient%3E%3C%2Fdefs%3E%3C%2Fsvg%3E#gradient); }
```


***

## iichan.hk

**Как убрать `">>"` перед постами?**

```css
.doubledash { display: none; }
```

**Как сделать, чтобы код в тексте и блочный код не вылезали за посты?**

```css
code, pre { white-space: pre-wrap; }
```

**Как сделать, чтобы блоки кода не занимали много места по ширине?**

```css
pre { max-width: 960px; overflow: auto; background: #FFF2E6; }
```


***

## 2ch.hk

**Как сделать, чтобы длинные сообщения разворачивались полностью, без скролла?**

```css
.post.reply .post-message { max-height: initial !important; }
```

**Надоело скроллить вайп-посты! Как вернуть скроллы в длинных сообщениях?**

```css
.post.reply .post-message { max-height: 600px !important; }
```

**Как сделать, чтобы новые посты подкрашивались оранжевым?**

```css
.de-new-post { box-shadow: 6px 0px 2px -2px #F60, -6px 0px 2px -2px #F60 !important; }
```