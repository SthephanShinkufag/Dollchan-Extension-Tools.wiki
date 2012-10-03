## Magic spells

Dollchan Extension has a lot of features for content managing on a page, what includes posts hiding with a various conditions, and content replacement with a regular expressions.
Due to the fact that the script is in state of permanent development, a set of control words can be changed and updated.

## Hiding spells

All of them have the following syntax:

`#spell_name[board_name,thread_number](arguments)`

`[board_name,thread_number]` is the scope of spell, which means that spell works in the thread `thread_number` of the board `board_name`. **Outside the scope spell always returns `false`.** You can also specify:

* `#spell_name(arguments)` &ndash; spell works in all boards and threads
* `#spell_name[board_name](arguments)` &ndash; spell works on the `board_name` and all of its threads
* `#spell_name[board_name,](arguments)` &ndash; spell works only on the `board_name` but not in the thread

Each hiding spell returns `true` and `false`. If there are few spells they must be combined into the logical expression, which also returns `true` or `false`. You can use the following logic operations to do that:

* `&` &ndash; logic "AND",  `#spell_1 & #spell_2`
* `|`  &ndash; logic "OR", `#spell_1 | #spell_2`
* `!` &ndash; logic "NOT", `!#spell_1`
* `)` и `(` &ndash; brackets for logical combinations, `(#spell_1 & #spell_2) | #spell_3`

If all spells evaluates to `true` for the post, then it will be hidden. If that post is op-post, the whole thread will be hidden.

**Important!** Each closing bracket `)` in the argument of spells `#words`, `#name` and `#trip`, and replacement string in the argument of spells `#rep` and `#outrep` must be preceded with `\`: `\)`.

**Important** All hiding spells should be linked by a logical operators. Simple entry in a new line, like in the old format is unacceptable. Here is an example of the proper recording:

```
#spell_1 |
#spell_2 |
!#spell_3 |
#spell_4 & #spell_5 |
!(#spell_6 & #spell_7 | #spell_8)
```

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

Page will be translated in the near future.
[Original page in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru/_edit)
