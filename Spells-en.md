## Magic spells

Dollchan Extension has lot of features for content managing on page, what includes posts hiding with various conditions, and content replacement with regular expressions.
Due to fact that script is in state of permanent development, set of control words can be changed and updated.

## Hiding spells

Each hiding spell returns `true` and `false`. If one of spells evaluates to `true`, then post will be hidden. If that post is op-post, whole thread will be hidden.

Here is full syntax of hiding spells:

`#spell[board,thread](argument)`

where `spell` is spell name, `board` and `thread` is scope of spell, `argument` is condition on which spell evaluates.

All of spells can have following syntax variations:

* `#spell(argument)` &mdash; spell works in all boards and threads.
* `#spell[board](argument)` &mdash; spell works on certain board and all of its threads. On other boards it always returns `false`.
* `#spell[board,](argument)` &mdash; spell works only on certain board but not in thread. In threads of this board, and on other boards it always returns `false`.
* `#spell[board,thread](argument)` &mdash; spell works in certain thread of certain board. In this case, outside of ths thread, spell will always return `false`.

<center><table><tbody>
  <tr>
      <td>
      </td>
      <td>/b/ board</td>
      <td>thread 32767 of /b/</td>
      <td>/c/ board</td>
      <td>thread 4095 of /c/</td>
  </tr>
  <tr>
      <td>#spell(argument)</td>
      <td>true/false</td>
      <td>true/false</td>
      <td>true/false</td>
      <td>true/false</td>
  </tr>
  <tr>
      <td>#spell[b\](argument)</td>
      <td>true/false</td>
      <td>true/false</td>
      <td>false</td>
      <td>false</td>
  </tr>
  <tr>
      <td>#spell[b,\](argument)</td>
      <td>true/false</td>
      <td>false</td>
      <td>false</td>
      <td>false</td>
  </tr>
  <tr>
      <td>#spell[b,32767\](argument)</td>
      <td>false</td>
      <td>true/false</td>
      <td>false</td>
      <td>false</td>
  </tr>
</tbody></table></center>

In case of few spells they must be combined into logical expression, which also returns `true` or `false`. You can use following logic operations to do that:

* `&` &mdash; logic "AND",  `#spell_1 & #spell_2`
* `|`  &mdash; logic "OR", `#spell_1 | #spell_2`
* `!` &mdash; logic "NOT", `!#spell_1`
* `)` и `(` &mdash; brackets for logical combinations, `(#spell_1 & #spell_2) | #spell_3`

**Important!** Each closing bracket `)` in argument of spells `#words`, `#name` and `#trip`, and replacement string in argument of spells `#rep` and `#outrep` must be preceded like this: `\)`.

**Important!** All hiding spells should be linked by logical operators. Replace spells should be written separately, without logical operators. Here is an example of proper recording:

<pre>
#wipe(samelines,samewords,longwords,numbers) |
#exp(/^(?:bump|up|fgsfds)$/i) |
(#all[b,32767] & !#img) |
(#name(Sage-kun) & #trip(!!SAGEy+453)) |
(#op & #subj(/rozen maiden|pony/i)) |
(#op[s] & #words(newfags)) |
(#op[b] & (
    #words(roll thread) |
    #words(oldfags) |
    #words(porn)
)) |
#video(/rickroll/i)

#rep(/fag/ig,friend)
#outrep(/\.{3}/g,…)
</pre>

**Important** Please note that all spells with operator `&` are combined with brackets to perform logical operations in correct order. Lack of brackets will cause to incorrect handling of your expressions by compiler.

***

### #words

`#words[board,thread](string)`

Returns `true`, if text or theme in message contains argument string. Case and markup are ignored. Argument is required. Examples:

* `#words(herp derp)` &mdash; hides any post that contains "herp derp" (e.g. "Ololo hErP DeRp!11", "HURR DURR HERP DERP HUUUURRRR", etc).
* `#words[b](fag)` &mdash; hides on `/b/` and its threads any post that contains "fag" (e.g. "Faggot! Sage!", "OP IS A FAG", "A am oldfag, and you are dick", etc).
* `#words[b,32767](fag)` &mdash;  hides in thread `№32767` on `/b/` any post that contains "fag". Post will be hidden only if you are in this thread.
* `#words[b,](fag)` &mdash; similarly as above, but posts will be hidden only when you view threads list on `/b/` board.
* `#words(123\)\)\))` &mdash; hide any post that contains "123)))". Please note that all close bracket `\)` are escaped.

***

### Examples of logical operations:

* Hide any post `[with word "fag"] [OR] [the word "derp"]`:

`#words(fag) | #words(derp)` &mdash; hides, for example, such posts as "You are fag!", "Hurr durr derp.", "You are fag, derp!" etc.

* Hide any post `[with word "fag"] [AND] [the word "derp"]`:

`#words(fag) & #words(derp)` &mdash; hides only "You are fag, derp!", because it contains both of this words.

* Hide any post that `[NOT] [contains "nya"]`:

`!#words(nya)` &mdash; in this case, post "You are fag, derp!" will be hidden, because it not contains "nya". But post "You are fag, nya!" will be not hidden.

* Hide any post that `( [contains "fag"] [OR] [contains "lol"] ) [AND] [NOT] [contains "nya"]`:

`((#words(fag) | #words(lol)) & !#words(nya))` &mdash; will hide posts "Newfag detected!", "LOL HERP DERP", because they contain first two words. But post "Lol nya!" will be not hidden, because not contains "nya".

***

### #all

`#all[board,thread]()`

Always returns `true`. Argument is ignored.
This is very important auxiliary spell, which is useful if you want to limit scope.

Let's take closer look:

* `!#words[b,32767](nya)` &ndash; this expression hides in thread `№32767` on `/b/` any post, that not contains "nya".

**But!!** Outside of thread `№32767` spell `#words[b,32767](nya)` always returns `false`. And `!false` equals `true`. That is, outside this thread all your content will be hidden. 

To solve this problem, use `#all`:

* `(#all[b,32767] & !#words(nya))` &ndash; which means

find and hide `[any post in b/32767] [AND] [NOT] [contains "nya"]`.

This expression works correctly, and never returns `true` outside of certain thread, because here we use `#all[b,32767]`, to limit by thread `№32767` on `/b/`.

Other applications:

* `(#all[b] & !#words(nya))` &ndash; hide on `/b/` any post, that not contains "nya".
* `(!#all[a] & #words(anime))` &mdash; hide on all boards except `/a/` any post that contains "anime".
* `(!#all[a,4095] & #words(touhou))` &mdash; hide everywhere except `№4095` on `/a/` any post that contains "touhou".

<pre>
(#all[b,32767] & (
    #words(butthurt) |
    #words(herp derp) |
    #words(ololo)
))
</pre>

expression similar to 

<pre>
#words[b,32767](butthurt) |
#words[b,32767](herp derp) |
#words[b,32767](ololo)
</pre>

but it will runs faster. Always use `#all[board]` or `#all[board,thread]` to group spells with same scope, it will work faster, and make it easier to orientate in your expressions if you have many of them.

***

### #op

`#op[board,thread]()`

Returns `true` if post is op-post. Argument is ignored. Hides only threads without affecting normal posts, or conversely. Examples:

* `(#op & #words(roll))` &mdash; hides any thread that contains "roll". For example, thread with "Roll thread go!" theme. Does not affects inside thread.
* `(!#op & #words(bump))` &mdash; hides regular posts, that contains "bump". Does not affects on op-posts (i.e. threads).
* `(#op[a] & !#words(nya))` &mdash; hides any thread on `/a/`, that not contains "nya".
* `(!#op & #words[b](herp derp))` &mdash; hides regular posts on `/b/` that contains "herp derp", without affecting on op-posts (i.e. threads).

**Important!** `#op` is only an indicator of op-posts (i.e., threads), and does not allow any data in argument:

* `#op(fool)` &mdash; is incorrect! This is equivalent to `#op()`, and will hide all your threads
* `#op & #words(fool)` &mdash; correct entry!

***

### Anti-wipe detector #wipe

The script has built-in algorithms for search messages that can fit to definition of wipe, and not specific to usual text. These messages usually contain high percentage of repeating words and lines, incorrect average words size and non-specific characters.

The spell of anti-wipe detector has following format:

`#wipe[board,thread](list)`

the argument of list can contains following comma-separated parameters:

* `samelines` - detector of large percentage of duplicate rows,
* `samewords` - tdetector of high percentage of repeating words,
* `longwords` - detector of long words, non-specific for usual text,
* `symbols` - detector of large percentage of non-alphabetic characters,
* `capslock` - detector of large percentage of CapsLock and uppercase words,
* `numbers` - detector of large percentage of numeric characters.

Examples of use:

* `#wipe(samelines,samewords,longwords,numbers)` &mdash; enables listed detectors on all boards.
* `#wipe[b,32767](capslock,symbols,numbers)` &mdash; enables listed detectors in thread `№32767` on `/b/` board.
* `(!#op & #wipe[b](capslock))` &mdash; enables capslock detecor on `/b/` board, but without affecting threads.
* `(#op[a] & #wipe(samelines))` &mdash; enables samelines detecor on `/a/`, which hides only threads.

***

### #subj

`#subj[board,thread](regexp)`

Returns `true`, if text content of post subject is match to regexp (regular expression), specified in argument. If there is no argument, it returns `true` if post contains any subject.

More about regular expressions you can read [here](http://en.wikipedia.org/wiki/Regexp). Expression must be look like `/pattern/`, or `/pattern/i`, where `i` is case insensitivity flag. Flag `g` for `#subj` is useless, because posts wiil be hidden on first match. Examples:

* `#subj(/sage/i)` &mdash; hides any post or thread, that contains word "sage" in subject.
* `#subj[b,32767]` &mdash; hides in thread `№32767` on `/b/` any post with existing subject.
* `(#all[b,32767] & !#subj)` &mdash; hides in thread `№32767` on `/b/` any post without subject.
* `(#op[b] & !#subj)` &mdash; hides on /b/ any thread without subject.
* `(#op[b] & #subj(/newfags|triforce/i))` &mdash; hides on `/b/` any thread with words "newfags" or "triforce" in subject (for example, "Newfags vs oldfags", "You can't triforce").

### #name

`#name[board,thread](string)`

Returns `true`, if user name in post contains expression specified in argument string. Case sensitive. If there is no argument, it returns `true` if post contains any user name. Examples:

* `#name[a](Bob)` &mdash; hides on `/a/` any post or thread with word "Bob" in user name.
* `#name[b,32767](Sage)` &mdash; hides in thread `№32767` on `/b/` any post, that contains word "Sage" in user name, (for example, posts of "Sage-kun" namefag).

***

### #trip

`#trip[board,thread](string)`

Returns `true`, if user trip-code in post contains expression specified in argument string. If there is no argument, it returns `true` if post contains any trip-code. Examples:

* `#trip` &mdash; hides any post or thread with trip-code.
* `#trip(TRiF0RCE9)` &mdash; hides any post or thread with trip-code "!TRiF0RCE9" or "!!TRiF0RCE9".
* `#trip[s,32767](!!Canc3RL0L4)` &mdash; hides in thread `№32767` on `/s/` any post with tripcode "!!Canc3RL0L4".
* `(#name(Oldfag) & #trip(!O.L.D.w79+!!2GE305Qc4))` &mdash; hides everywhere namefag "Oldfag!O.L.D.w79+!!2GE305Qc4"".
* `!#trip` &mdash; hides any post or thread without trip-code.
* `(#all[a,4095] & !#trip)` &mdash; hides in thread `№4095` on `/a/` posts without trip-code.
* `(#all[a,4095] & !#trip(!nyanCaT+73))` &mdash; hides in thread `№4095` on `/a/` posts without trip-code "!nyanCaT+73".

***

### #sage

`#sage[board,thread]()`

Returns `true`, if post contains SAGE. Argument is ignored. Examples:

* `#sage` &mdash; hides on all boards any post or thread with sage.
* `(#sage[b,32767] & #name(Sage-kun))` &mdash; hides in thread `№32767` on `/b/` posts with sage from "Sage-kun" namefag.

This spell is automatically added, if you click on sage icon in post.

***

### #tlen

`#tlen[board,thread](argument)`

Returns `true`, if text length in post corresponds to argument. May contain exact values, ranges and lists. If there is no argument, it returns `true` if post contains any text. Examples:

* `#tlen(22)` &mdash; hides any post with 22 symbols in text.
* `#tlen(500-10000)` &mdash; hides any post with more than 500 symbols in text.
* `#tlen[ph](0-100,225,500-1000)` &mdash; hides on `/ph/` any post with text size specified in argument list.
* `(!#op & #tlen)` &mdash; hides regular post, that contains any text. Op-posts and threads are ignored.
* `(#sage & !#tlen)` &mdash; hides any post with sage and no text.
* `#tlen[b,32767](0-20)` &mdash; hides in thread `№32767` on `/b/` any post with text less than 20 symbols.
* `(#all[b,32767] & !#tlen(50-100))` &mdash; hides in thread `№32767` on `/b/` any post with text less than 50 symbols, or more than 100 symbols.

If you select `"Hide without text"` in menu of post hiding button, and this post not contains any text, then `!#tlen` will be added to spells list.

***

### #num

`#num[board,thread](argument)`

Returns `true`, if post index number in thread corresponds to argument. Argument is required, and, as in case of `#tlen` spell, may contain exact values, ranges and lists. Use this spell to hide posts by their indexes, or to exclude posts from filters scope. Examples:

* `#num[b,32767](100-200)` &mdash; hides in thread `№32767` on `/b/` any post with index number between 100 and 200.
* `#num[m,65535](100-200,255,300-500)` &mdash; hides in thread `№65535` on `/m/` any post with index number specified in list.

Spell has an interesting property to exclude posts from any filter. For this, add to top of spells list `!#num[доска,тред](аргумент) &`. Example:

<pre>
!#num[b,32767](50-150) &
!#num[m,65535](100-200) &
#wipe(samelines,samewords,longwords,numbers)
</pre>

This expression can be used to protect from anti-wipe detector in thread `№32767` on `/b/` and thread `№65535` on `/m/` any post specified in list.

***

### #img

`#img[board,thread](argument)`

Returns `true`, if image parameters in post corresponds to argument.
The argument has following format:

`[><=][weight_1[-weight_2]][@{width_1[-width_2]}x{height_1[-height_2]}]`

If there is no argument, it returns `true` if post contains any image.

Spell allows you to hide posts by <u>numeric</u> information about attached images, by comparing information about their weight, height and width. Script has unified recording of image weight, with multiplication of Mb number to 1000, division bytes number to 1000, and rounding two digits after 0 for non-integer values. For example, specified 100KB must be recorded as 100. Similarly:

`100.85KB = 100.85, 1.84MB = 1840, 150955B = 150.96, 760B = 0.76`.

Here an examples with exact values:

* `#img[b,32767]` &mdash; hides in thread `№32767` on `/b/` any post with any image.
* `!#img` &mdash; hides on any post or thread without image.
* `(#all[b,32767] & !#img)` &mdash; hides in thread `№32767` on `/b/` any post without image.
* `#img(<35@640x480)` &mdash; hides any post with image weight less than 35Kb and size less than 640x480.
* `#img(>@640x480)` &mdash; hides any post with image size more than 640x480.
* `#img(<@300x100)` &mdash; hides any post with image size less than 300x100.
* `(#op & #img(=@900x700))` &mdash; hides any op-post (i.e. thread) with image size exactly 900x700.
* `(#op & #img[b](>1500))` &mdash; hides on /b/ any thread with image weight more than 1.5 Mb.
* `#img[a,65535](=180.50)` &mdash; hides in thread `№65535` on `/a/` any post with image weight exactly 180.5 Kb.
* `(!#img | #img(<1))` &mdash; hides any post with image weight less than 1 Kb, and posts without images.
* `(#sage & #img & !#tlen)` &mdash; hides any sage post with image, but without text.

Below are examples of specifying range as parameter. Please note, that literals `>` and `<` are sensitive only to first values of range:

* `#img(=30-60@640x480)` &mdash; hides any post with image weight from 30 to 60 Kb, and size exactly 640x480.
* `#img(=29.80-30.20)` &mdash; hides any post with image weight from 29.8 to 30.2 Kb.
* `#img(=@300-500x500-700)` &mdash; hides any post with image size from 300x500 to 500x700.
* `#img(=75@700-900x200)`
* `#img(<200-300)` &mdash; equals `#img(<200)`.
* `#img(>@800-1000x600)` &mdash; equals `#img(>@800x600)`.

If you don't want to enter image parameters and calculate its weight, you can select menu `"Hide same images"` of post hiding button, and `#img` will be added to spells list automatically. You just have to edit condition. If post does not contain any image, and you have selected menu `"hide without images"`, then will be added `!#img`.

***

### #imgn

`#imgn[board,thread](regexp)`

Returns `true`, if <u>text</u> information about post image corresponds to regexp (regular expression) specified in argument. Argument required. For example, for information like `(1040 KB, 900x700, Trollface.gif)`, usage of spell might look like:

* `#imgn(/\.gif/i)` &mdash; hides any post with .gif file.
* `#imgn(/trollface/i)` &mdash; hides any post, that contain "trollface", "TROLLface", etc in file name.
* `#imgn[b,32767](/Trollface\.gif/)` &mdash; hides in thread `№32767` of `/b/` any post, that contain "Trollface.gif" in file name.
* `#imgn(/1040 KB/)` &mdash; equals to `#img(=1040)`.
* `#imgn(/900x700/)` &mdash; equals to `#img(=@900x700)`.

***

### #ihash

`#ihash[board,thread](hash)`

Returns `true`, if post image corresponds to hash specified in argument. Argument required.

This spell allows you to intellectually hide <u>similar</u> images by comparing their [hash](http://en.wikipedia.org/wiki/Hash_function), that obtained by filtering and checksum receiving. You can select menu `"Hide similar images"` of post hiding button, and generated hash with `#ihash` will be added to spells list automatically. Examples:

* `#ihash(603323568)` &mdash; hides any post with specified image hash.
* `#ihash[b,32767](267050447) & !#tlen` &mdash; hides in thread `№32767` of `/b/` any post with specified image hash, but without text.

***

Page will be translated in near future.
[Original page in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru/_edit)
