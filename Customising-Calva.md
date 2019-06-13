Don't like the defaults? On this page we can collect some of the customisations that people have done, and maybe write a thing or two about it some day.

## Keyword highlighting
For some reason, VS Code themes lack special highlighting of keywords. The fix involves you putting something like this in your `settings.json`:

```json
    "editor.tokenColorCustomizations": {
        "textMateRules": [
            {
                "scope": [
                    "constant.keyword.clojure"
                ],
                "settings": {
                    "foreground": "#9cdcfeff"
                }
            },
            {
                "scope": [
                    "punctuation.section.expression.begin.clojure",
                    "punctuation.section.expression.end.trailing.clojure"
                ],
                "settings": {
                    "foreground": "#999"
                }
            }
        ]
    }
```


## Key bindings
* These key binds replace the default Calva ”prefix”, `ctrl+alt+v` to just `alt+v`: [WebWItch's keybindings.json](https://gist.github.com/WebWitch/2bfca0eeba1c92d3200076e051eba0fd) (Please note, that `alt+v` does not work for some locales, but for when it works it is much less clunky than the default prefix).

Are you a vim extension user? See: [[Using with VIM extension]].

## Add Clojure Warrior

To get some great help with seeing the structure of your code I recommend installing [Clojure Warrior](https://github.com/tonsky/clojure-warrior). It gives you Rainbow Parens and also has a much saner highlighting of the current matching paren than the built in VS Code one. Then also add this to your `settings.json`:

```json
    "[clojure]": {
        "editor.matchBrackets": false
    },
```

Which will stop VS Code's default (and strange) matching for Clojure files.

## Wrap using `(`, `[`, `{` (like Cursive)

Something I use in IntelliJ/Cursive is the ability to select an expression and hit one of `(`, `[`, `{` to wrap it. And after wrapping the expression I don't want the selection anymore, so if I were wrapping `(foo)` then I would want to get `( | (foo))` where `|` would be my cursor.

Here's how you can make this work with Calva Paredit: Update all of the `Paredit: Wrap Around ...` commands so that their respective shortcuts are the wrappers themselves and update the `when` clause to include `editorHasSelection` (otherwise when you open a paren and the next expression would get slurped in).

The change would look like this in your `keybindings.json`: 

```
    {
        "key": "shift+9",
        "command": "paredit.wrapAroundParens",
        "when": "editorTextFocus && editorHasSelection && !editorReadOnly && editorLangId =~ /clojure|scheme|lisp/ && paredit:keyMap =~ /original|strict/"
    },
    {
        "key": "[",
        "command": "paredit.wrapAroundSquare",
        "when": "editorHasSelection && editorTextFocus && !editorReadOnly && editorLangId =~ /clojure|scheme|lisp/ && paredit:keyMap =~ /original|strict/"
    },
    {
        "key": "shift+[",
        "command": "paredit.wrapAroundCurly",
        "when": "editorHasSelection && editorTextFocus && !editorReadOnly && editorLangId =~ /clojure|scheme|lisp/ && paredit:keyMap =~ /original|strict/"
    }
```