## How to use

```bash
$ cd ~/os2018/proj_shell
$ make
$ ./bin/shell
```


## Directory structure

```
.
|-- bin
|   `-- shell
|-- Makefile
`-- src
    `-- shell.c
```


## Algorithm

1. Input string from `stdin` or `batch file`
2. Parse commands from string
3. Fork process per each command, and exec command with arguments.


## How to parse string

Iterate all characters in string. Separate string to array of commands, and also separate each command to array of arguments. Replace space(` `) to `'\0'` to express end of each argument, and set `NULL` on end of each commands. Then we can deliver these strings to `execvp` function.



## Handling for quotation marks

Arguments enclosed by **quotation marks** are available. (ex. `cat "my dir"`).

To implement this feature, use `state` notation on parsing string. There are 4 states. (PS means parsing state.)

#### States

- `PS_EMPTY`: There is no character on current parsing step (blank, tab, etc)
- `PS_NORMAL_STRING`: Normal string (not enclosed by quotation marks)
- `PS_SINGLE_QUOTE`: Current character is enclosed by single quotation mark (`'`)
- `PS_DOUBLE_QUOTES`: Current character is enclosed by double quotation mark (`"`)

Initial state is `PS_EMPTY`. When next character is any letter except for `'`, `"`, space(` `) or semicolon(`;`), state turns to `PS_NORMAL_STRING`. If next char is semicolon(`;`), process buffered string to command. If `'` or `"`, turns to `PS_SINGLE_QUOTE` or `PS_SINGLE_QUOTE`.

So at `PS_SINGLE_QUOTE` or `PS_SINGLE_QUOTE` state, semicolon(`;`) or space(` `) are ignored. When enclosing quotation mark appear after opening quotation, or space(` `) appears at `PS_NORMAL_STRING` state, *string* is added to `argument` of current `command`, and then state becomes  `PS_EMPTY`.

