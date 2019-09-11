Don't like the defaults? On this page we can collect some of the customisations that people have done, and maybe write a thing or two about it some day.

## Keyword highlighting
Many VS Code themes lack special highlighting of keywords. You can amend your theme by putting something like this in your `settings.json`:

```json
    "editor.tokenColorCustomizations": {
        "[Default Dark+]": {
            "textMateRules": [
                {
                    "scope": [
                        "constant.keyword.clojure"
                    ],
                    "settings": {
                        "foreground": "#9cdcfeff"
                    }
                }
            ]
        },
    },
```

Please update this with the settings you find you like for your theme.

## `(comment)` highlighting

Calva bundles [Clojure Warrior](/tonsky/clojure-warrior) which provides syntax highlighting for `comment` and `#_`. It defaults to dimming both. If you are like me and use `comment` in your source files for testing code, you might want to rather literally _highlight_ that code. I have this in my `settings.json`, which does that:

```json
    "clojureWarrior.commentFormStyle": {
        "fontStyle": "italic"
    }
```

## Key bindings
* These key binds replace the default Calva ”prefix”, `ctrl+alt+v` to just `alt+v`: [WebWItch's keybindings.json](https://gist.github.com/conan/aa38688d7daa50804c8a433215dc6dc9) (Please note, that `alt+v` does not work for some locales, but for when it works it is much less clunky than the default prefix).
* Here the Calva key is switched for `ctrl+,`: [manas_marthi's keybindings](https://gist.github.com/pikeview/317f639091f57c3055681b06f0dc791a)
* [[Keybindings for Emacs users]]

Are you a vim extension user? See: [[Using with VIM extension]].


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