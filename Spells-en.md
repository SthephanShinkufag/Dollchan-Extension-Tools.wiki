## Magic spells

Dollchan Extension has a lot of features for content managing on a page, what includes posts hiding with a various conditions, and content replacement with a regular expressions.
Due to the fact that the script is in state of permanent development, a set of control words can be changed and updated.

## Hiding spells

All of them have the following syntax:

`#spell_name[board_name,thread_number](arguments)`

Where `[board_name,thread_number]` is the scope of spell in the certain thread of the certain board. In this case, outside the thread, it will not work. You can also specify:

* `#spell_name(arguments)` &ndash; then it will apply to all boards and threads<br />
* `#spell_name[board_name](arguments)` &ndash; effects on the specified board and all of its threads<br />
* `#spell_name[board_name,](arguments)` &ndash; effects only on the specified board but not in the thread

Each hiding spell can return two states &ndash; `true` and `false`. If while checking of all conditions it retruns `true` for one of posts, then that post will be hidden. In a case that this post will be op-post, the whole thread will be hidden. To be able to hide threads, the option `Filters` &ndash; `Apply filters to threads` must be enabled.

In a case of a few spells they must be combined into the logical expression, which will also return `true` or `false` for each post. For that, use the following logic operations:

* `&` &ndash; logic "AND",  `#spell_1 & #spell_2`
* `|`  &ndash; logic "OR", `#spell_1 | #spell_2`
* `!` &ndash; logic "NOT", `!#spell_1`
* `)` и `(` &ndash; brackets for logical combinations, `(#spell_1 & #spell_2) | #spell_3`

**Important!** Each closing bracket `)` in the argument of hiding spells `#words`, `#name` and `#trip`, and replacement string in the argument of replace spells `#rep` and `#outrep` must be screened thus: `\)`.

**Important** All hiding spells should be linked by a logical operators. Simple entry in a new line, like in the old format is unacceptable. Here is an example of the proper recording:

<pre>
#spell_1 |
#spell_2 |
!#spell_3 |
#spell_4 & #spell_5 |
!(#spell_6 & #spell_7 | #spell_8)
</pre>

***

### #words

`#words[board_name,thread_number](string)`

Returns `true`, if a text or a theme in message includes the expression specified in the argument string. Coincidence string does not depend on the entered register and markup in post. Presence of the argument is required. Examples:

* `#words(herp derp)` &mdash; hides the posts that contain "herp derp" (including "Ololo hErP DeRp!11", "HURR DURR HERP DERP HUUUURRRR", etc)
* `#words[b](fag)` &mdash; hides the posts on `/b/` board and its threads that contain "fag" (including "Faggot! Sage!", "OP IS A FAG", "A am oldfag, and you are dick", etc)
* `#words[b,32768](fag)` &mdash;  hides the posts of thread `№32768` on `/b/` board that contain "fag". In this case, the posts will be hidden only if you are in this thread
* `#words[b,](fag)` &mdash; similarly, but the posts will disappear only when viewing the threads of `/b/` board
* `#words((123\))` &mdash; hide the posts that contain "(123)" Please note that the bracket `)` is screened.

***

Page will be translated in the near future.
[Original page in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru/_edit)
