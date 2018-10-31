[[Read in Russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/CSS-tricks)]

# CSS tricks

Some of users' wishes can be fulfilled with CSS.
Here are some CSS tricks that you may find useful.<br>
To apply them, open `"Settings"` `(Alt+S)` > `"Common"`, enable `"User CSS"` and press `"Edit"`, paste the desired CSS and click `"Save"`.

**How to hide buttons on the panel?**
```css
#ID { display: none; }
```

where ID is:
* "Hidden" &mdash; `de-panel-hid`
* "Video links" &mdash; `de-panel-vid`
* "Return to board" or "Go to previous page" &mdash; `de-panel-goback`
* "Go to next page" &mdash; `de-panel-gonext`
* "To top of page" &mdash; `de-panel-goup`
* "To bottom of page" &mdash; `de-panel-godown`
* "Expand all images" &mdash; `de-panel-expimg`
* "Mask images" &mdash; `de-panel-maskimg`
* "Preload images" &mdash; `de-panel-preimg`
* "Save to disk" &mdash; `de-panel-savethr`
* "Sound notification about new posts" &mdash; `de-panel-audio-off`
* "Go to catalog" &mdash; `de-panel-catalog`
* "Turn on/off the script" &mdash; `de-panel-enable`
* "List of posts/images/posters in thread" (the whole thing) &mdash; `de-panel-info`

Example CSS that hides all of them except the `"Settings"`:
```css
#de-panel-fav, #de-panel-hid, #de-panel-refresh, #de-panel-vid, #de-panel-goback, #de-panel-gonext, #de-panel-goup, #de-panel-godown, #de-panel-expimg, #de-panel-maskimg, #de-panel-preimg, #de-panel-savethr, #de-panel-upd-on, #de-panel-upd-off, #de-panel-audio-off, #de-panel-catalog, #de-panel-info, #de-panel-enable { display: none !important; }
```

If you closed the settings window and can't open it again because you disabled the button `#de-panel-cfg`, press `Alt+S` to open the `"Settings"` window.

**How to disable the counter of posts/images/posters separately?**

For posts:
```css
#de-panel-info-pcount { display: none; }
#de-panel-info-icount::before { content: none; }
```

For images:
```css
#de-panel-info-icount { display: none; }
#de-panel-info-acount:not(:empty)::before { content: none; }
```

For posters:
```css
#de-panel-info-acount { display: none; }
```

**How to place the panel at the center of a browser window?**
```css
#de-panel { right: 50%; transform: translateX(50%); border-radius: 15px 15px 0px 0px; }
```

Also place in the center `"Settings"` window, `"Favorites"`, etc:
```css
.de-win-fixed { right: 50% !important; transform: translateX(50.5%); }
```

**How to place the thread at the center of a browser window?**
```css
body { margin: auto; width: 1000px; }
```

**How to lock the panel at the top of the thread above the OP?**
```css
#de-panel { position: static; float: right; }
```

**How to remove the `(OP)` tag from `>>links` to the OP?**
```css
.de-ref-op::after { content: none; }
```

**How to add square brackets around `>>links` to the OP? `>>123456[OP]`**
```css
.de-ref-op::after { content: " [OP]"; }
.de-ref-op.de-ref-my::after { content: " [OP](You)"; }
```

**How to remove the `(You)` tag from `>>links` to my posts?**
```css
.de-ref-my::after { content: none; }
.de-ref-del.de-ref-my::after { content: " (Del)"; }
.de-ref-op.de-ref-my::after { content: " (OP)"; }
```

**How to remove the page numbering `"Page 1"` when infinite scrolling is enabled?**
```css
.de-page-num { display: none; }
```

**How to disable the navigation panel which shows up when a thread is expanded?**
```css
#de-thr-navpanel { display: none !important; }
```

**How to remove the on-hover outline from `>>links`?**
```css
.de-link-parent { outline: none !important; }
```

**How to remove the post filtering reason? `autohide #blahblah(...)`**
```css
.de-post-note { display: none; }
```

**How to remove the `>>` from the `">> [Get new posts]"` button?**
```css
.de-thread-buttons::before { content: none; }
```

**How to add square brackets `[123]` around post counters in `Favorites`?**
```css
.de-fav-inf-old::before { content: "["; color: black; }
.de-fav-inf-old::after { content: "]"; color: black; }
```
Replace `black` with a desired color, for example `#800000` for `iichan.hk`.

**How to rotate opened images/webms by 90º?**
```css
.de-fullimg-center { transform: rotate(90deg); }
```

**How to increase a frame thickness around the images/webm?**
```css
.de-fullimg-center { border: 10px solid #444 !important; }
```

**How to remove deleted posts (posts marked as `"deleted"`)?**
```css
.de-wrap-removed { display: none; }
```

**How to restore the old "Magnifier" icon for the "Expand all images" button?**
```css
#de-panel-expimg > .de-panel-svg { display: none; }
#de-panel-expimg { background-image: url(data:image/gif;base64,R0lGODlhGQAZAIAAAPDw8P///yH5BAEAAAEALAAAAAAZABkAQAI9jI+pGwDn4GPL2Wep3rxXFEFel42mBE6kcYXqFqYnVc72jTPtS/KNr5OJOJMdq4diAXWvS065NNVwseehAAA7); background-repeat: no-repeat; background-position: center; }
```

**How to disable the "Enter a link to the file" button in the reply form (blue round button with plus)?**
```css
.de-file-off > .de-file-utils { opacity: 0; }
```

**How to customize post buttons' colors?**
```css
.ID { color: yellow; fill: red; }
```

where `color` is the button's color and `fill` is its filling color, and ID is... 

* "Hide post" &mdash; `de-btn-hide`
* "Unhide post" &mdash; `de-btn-unhide`
* "Hide post", (after you unhide it) &mdash; `de-btn-hide-user`
* "Unhide post", (after you hide it) &mdash; `de-btn-unhide-user`
* "Quick reply" &mdash; `de-btn-rep`
* "Expand thread" &mdash; `de-btn-expthr`
* "Add thread to Favorites" &mdash; `de-btn-fav`
* "Remove thread from Favorites" &mdash; `de-btn-fav-sel`
* "Image search" &mdash; `de-btn-src`
* "Attach preview" &mdash; `de-btn-stick`
* "Detach preview" &mdash; `de-btn-stick-on`
* "Sage" &mdash; `de-btn-sage`

The following example changes all buttons' background to the flag of Ukraine:
```css
.de-btn-expthr, .de-btn-fav, .de-btn-fav-sel, .de-btn-hide, .de-btn-hide-user, .de-btn-unhide, .de-btn-unhide-user, .de-btn-rep, .de-btn-sage, .de-btn-src, .de-btn-stick, .de-btn-stick-on { color: white; fill: url(data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20xmlns%3Axlink%3D%22http%3A%2F%2Fwww.w3.org%2F1999%2Fxlink%22%3E%3Cdefs%3E%3ClinearGradient%20id%3D%22gradient%22%20gradientUnits%3D%22userSpaceOnUse%22%20x1%3D%2250%25%22%20y1%3D%220%25%22%20y2%3D%22100%25%22%20x2%3D%2250%25%22%3E%3Cstop%20offset%3D%220%25%22%20stop-color%3D%22%230057b8%22%2F%3E%3Cstop%20offset%3D%22100%25%22%20stop-color%3D%22%23ffd700%22%2F%3E%3C%2FlinearGradient%3E%3C%2Fdefs%3E%3C%2Fsvg%3E#gradient); }
```

**Firefox Quantum: how to drag webm by header? How to close webm by a cross icon? How to pause webm by left-click in any area?**
```css
.de-fullimg-center-video { border-top: 20px solid #444 !important; border-radius: 10px 10px 0 0; cursor: pointer; }
.de-fullimg-center-video > .de-fullimg-video::before { right: 6px !important; top: -20px; }
.de-fullimg-video::before { content: "\2716"; color: #fff; background-color: rgba(64, 64, 64, 0.8); text-align: center; width: 20px; height: 20px; position: absolute; right: 0; font: bold 14px/18px tahoma; cursor: pointer; }
.de-fullimg-video-hack { display: none; }
```


***

# Site-specific CSS tricks

## iichan.hk and 4chan.org

**How to remove the `">>"` before posts in a thread?**

iichan:
```css
.doubledash { display: none; }
```
4chan:
```css
.sideArrows { display: none; }
```

**How to prevent the <nowiki>[code]</nowiki> blocks from stretching a page when being wider than a post?**

```css
code, pre { white-space: pre-wrap; }
pre { max-width: 960px; overflow: auto; background: #FFF2E6; }
```

***

## 2ch.hk

**How to expand long posts without a scrollbar?**
```css
.post.reply .post-message { max-height: initial !important; }
```

**Tired of scrolling wipe posts! How to add a scrollbar for long posts?**
```css
.post.reply .post-message { max-height: 600px !important; }
```

**How to highlight new posts with an orange shadow?**
```css
.de-new-post { box-shadow: 6px 0px 2px -2px #F60, -6px 0px 2px -2px #F60 !important; }
```

## dobrochan.com

**How to remove the `"edit images"` button?**
```css
.edit_.icon { display: none; }
```