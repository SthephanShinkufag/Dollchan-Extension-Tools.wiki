## Magic spells

Script has a lot of features for managing of content on page, what includes hiding posts with various conditions, and replacement of content with regular expressions.
Due to fact that the script is in a state of permanent development, a set of control words can be changed and updated.

## Hiding spells

All of them have the following syntax:

`#spell_name[board_name,thread_number](arguments)`

Where `[board_name,thread_number]` is the scope of spell in a certain thread of a board. In this case, outside the thread, it will not work. You can also specify:

* `#spell_name(arguments)` &ndash; then it will apply to all boards and threads<br />
* `#spell_name[board_name](arguments)` &ndash; effects on one board and all of its threads<br />
* `#spell_name[board_name,](arguments)` &ndash; effects only on the board but not in the thread

Each hiding spell can return two states &ndash; `true` and `false`. If while checking of all conditions it retruns `true` for one of posts, then that post will be hidden. In case that this post will be op-post, the whole thread will be hidden. To be able to hide threads, the option `Filters` &ndash; `Apply filters to threads` must be enabled.

In case of a few spells, then they must be combined into a single logical expression, which for each posts will also return `true` or `false`. For that, use the following logic operations:

* `&` &ndash; logic "AND",  `#spell_1 & #spell_2`
* `|`  &ndash; logic "OR", `#spell_1 | #spell_2`
* `!` &ndash; logic "NOT", `!#spell_1`
* `)` и `(` &ndash; brackets for logical combinations, `(#spell_1 & #spell_2) | #spell_3`

All of this is clearly shown below, in `#words` example.

**Important!** Each closing bracket in `)` arguments of hiding spells `#words`, `#name` and `#trip`, and replacement string in argument of replcae spells `#rep` and `#outrep` must be screened thus: `\)`.

**Important** All hiding spells should be linked by logical operators. Simple entry in a new line, like in the old format - is unacceptable. This is example of valid entries:

<pre>
#spell_1 |
#spell_2 |
!#spell_3 |
#spell_4 & #spell_5 |
!(#spell_6 & #spell_7 | #spell_8)
</pre>

***

Page will be translated in the near future.
[Original page in russian](https://github.com/SthephanShinkufag/Dollchan-Extension-Tools/wiki/Spells-ru/_edit)
