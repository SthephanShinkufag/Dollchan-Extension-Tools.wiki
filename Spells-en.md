## Magic spells

Dollchan Extension has a lot of features for content managing on a page, what includes posts hiding with a various conditions, and content replacement with a regular expressions.
Due to the fact that the script is in state of permanent development, a set of control words can be changed and updated.

## Hiding spells

All of them have the following syntax:

`#spell_name[board_name,thread_number](arguments)`

`[board_name,thread_number]` is the scope of spell, which means that spell works in the thread `thread_number` of the board `board_name`. **Outside the scope spell always returns `false`.** You can also specify:

* `#spell_name(arguments)` &mdash; spell works in all boards and threads
* `#spell_name[board_name](arguments)` &mdash; spell works on the `board_name` and all of its threads
* `#spell_name[board_name,](arguments)` &mdash; spell works only on the `board_name` but not in the thread

Each hiding spell returns `true` and `false`. If there are few spells they must be combined into the logical expression, which also returns `true` or `false`. You can use the following logic operations to do that:

* `&` &mdash; logic "AND",  `#spell_1 & #spell_2`
* `|`  &mdash; logic "OR", `#spell_1 | #spell_2`
* `!` &mdash; logic "NOT", `!#spell_1`
* `)` и `(` &mdash; brackets for logical combinations, `(#spell_1 & #spell_2) | #spell_3`

If all spells evaluates to `true` for the post, then it will be hidden. If that post is op-post, the whole thread will be hidden.

**Important!** Each closing bracket `)` in the argument of spells `#words`, `#name` and `#trip`, and replacement string in the argument of spells `#rep` and `#outrep` must be preceded with `\`: `\)`.

**Important!** All hiding spells should be linked by a logical operators. Simple entry in a new line, like in the old format is unacceptable. Here is an example of the proper recording:

<pre>
#spell_1 |
!#spell_2 |
(#spell_3 & #spell_4) |
!(#spell_5 & #spell_6) |
((#spell_7 | #spell_8) & #spell_9)
</pre>

**Important** Please note that all spells with the operator `&` are combined with brackets to perform logical operations in correct order. The lack of brackets will cause to incorrect handling of your expressions by the compiler.

***

### #words

`#words[board_name,thread_number](string)`

Returns `true`, if a text or a theme in message contains argument string. Case and markup are ignored. Argument is required. Examples:

* `#words(herp derp)` &mdash; hides any post that contains "herp derp" (e.g. "Ololo hErP DeRp!11", "HURR DURR HERP DERP HUUUURRRR", etc)
* `#words[b](fag)` &mdash; hides any post that contains "fag" only if it located on `/b/` board and its threads (e.g. "Faggot! Sage!", "OP IS A FAG", "A am oldfag, and you are dick", etc)
* `#words[b,32768](fag)` &mdash;  hides any post that contains "fag" in thread `№32768` on `/b/` board. Post will be hidden only if you are in this thread.
* `#words[b,](fag)` &mdash; similarly as above, but the posts will be hidden only when you view the threads on `/b/` board
* `#words((123\))` &mdash; hide any post that contains "(123)" Please note that the close bracket `)` is escaped.

***

### Examples of logical operations:

* Hide any post [with word "fag"] [OR] [the word "derp"]

`#words(fag) | #words(derp)` &mdash; hides, for example, such posts as "You are fag!", "Hurr durr derp.", "You are fag, derp!" etc

* Hide any post [with word "fag"] [AND] [the word "derp"]

`#words(fag) & #words(derp)` &mdash; hides only "You are fag, derp!", because it contains both of this words

* Hide any post that [NOT] [contains the word "nya"]

`!#words(nya)` &mdash; in this case, the post "You are fag, derp!" will be hidden, because it not contains "nya". But the post "You are fag, nya!" will be not hidden.

* Hide any post that [NOT\] ( [contains smile":3"] [OR] ["^_^"] ) [AND] [contains the word "fag"]

`!(#words(:3) | #words(^_^)) & #words(LoL)` &mdash; will hide posts "LoL! ^_^", "LoL :3", because they contain smiles. But post "Nya! :3" will be not hidden, because not contains "LoL".

***

### Anti-wipe detector #wipe

The script has built-in algorithms for search messages that can fit to definition of a wipe, and not specific to usual text. These messages usually contain a high percentage of repeating words and lines, incorrect average words size and non-specific characters.

The spell of anti-wipe detector has the following format:

`#wipe[board_name,thread_number](list)`

the argument of list can contain following parameters:

* `samelines` - detector of a large percentage of duplicate rows
* `samewords` - tdetector of a high percentage of repeating words
* `longwords` - detector of a long words, non-specific for usual text
* `symbols` - detector of a large percentage of non-alphabetic characters
* `capslock` - detector of a large percentage of CapsLock and uppercase words
* `numbers` - detector of a large percentage of numeric characters

Examples of use:

* `#wipe(samelines,samewords,longwords,numbers)` &mdash; enables listed detectors on all boards
* `#wipe[b,32767](capslock,symbols,numbers)` &mdash; enables listed detectors in thread `№32768` on `/b/` board
* `!#op & #wipe[b](capslock)` &mdash; enables capslock detecor on `/b/` board, but without affecting the threads

***

### #op

`#op[board_name,thread_number]()`

Returns`true`if post is op-post. Argument is ignored. Hides only threads without affecting the normal posts, or conversely. Examples:

* `#op & #words(roll)` &mdash; hides any thread that contains "roll". For example, the thread with "Roll thread go!" theme. Does not affects inside thread
* `#op[a] & !#words(touhou)` &mdash; hides any thread on `/a/`, that not contains "touhou"
* `!#op() & #words[a](bump)` &mdash; hides regular posts on `/a/`, that contains "bump". Does not affects on op-posts (i.e. threads)

**Important!** `#op` is only an indicator of op-posts (i.e., threads), and does not allow any data in the argument

* `#op(fool)` &mdash; is incorrect! This is equivalent to `#op()`, and will hide all your threads
* `#op & #words(fool)` &mdash; correct entry!

***

Page will be translated in the near future.
[Original page in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru/_edit)
