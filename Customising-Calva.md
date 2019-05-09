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
* For use with Vim keybindings, it may be desirable to set vim command mode differently to allow Calva's default ESC key behavior. This might be an issue with other extensions as well using ESC to clear out some displayed result in debug mode or a repl-like mode. As a result you may want to remap vim's insert mode keybinding to go into command mode by adding the following to your user settings:

```json
"vim.insertModeKeyBindings": [
    {
        "before": ["j", "k"],
        "after": ["<esc>"]
    }
]
```

(Change `before` to whatever keybinding you are comfortable with!)

## Add Clojure Warrior

To get some great help with seeing the structure of your code I recommend installing [https://github.com/tonsky/clojure-warrior](Clojure Warrior). It gives you Rainbow Parens and also has a much saner highlighting of the current matching paren than the built in VS Code one. Then also add this to your `settings.json`:

```json
    "[clojure]": {
        "editor.matchBrackets": false
    },
```

Which will stop VS Code's default (and strange) matching for Clojure files.