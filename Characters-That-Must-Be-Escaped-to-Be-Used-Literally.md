Outside character classes, characters that must be escaped to be used literally are `^$.?*+()[\|`.

In character classes, characters that must be escaped to be used literally are `\[]^-`. This deserves a bit of clarification:

* `[` must be escaped to be used literally because character class intersection is supported by Oniguruma—`[` denotes the start of a set in character classes.
* `]` can be used literally only when it is placed at the very beginning of a class.
* `^` can be used literally when it is not placed at the beginning of a class.
* `-` can be used literally when it is placed at the beginning or end of a class.