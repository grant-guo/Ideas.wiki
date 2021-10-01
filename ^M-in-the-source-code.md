Vim does show `^M` except in one case: if the `fileformat=dos` then it will not show a trailing `crlf`.

You can find out which format (unix or dos) you have by typing `:set` and you can get rid of the `^M` in the crlf by just changing the format (`:set fileformat=unix`) and then writing out the file.

If you have a `^M` in the middle of the line, then you should be able to see it, even in a `fileformat=dos` file, and you can pattern match it with `\r`. (Oddly, the syntax for subsituting a newline is a `\r` in the replacement part of the sub, so the way one changes `^M` to `^N` is by the not-at-all-a-noop `:s/\r/\r/`.)