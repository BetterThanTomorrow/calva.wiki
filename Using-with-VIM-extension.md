Calva binds the `esc` key to dismiss the display of inline results. This gets into conflict with any `vi` coding since `esc` then is used to go back to command mode. You can either fix Calva's default keybinding or the VIM extension. The latter is a bit trickier and is done like so:

Remap vim's insert mode keybinding to go into command mode by adding the following to your user settings:

```json
"vim.insertModeKeyBindings": [
    {
        "before": ["j", "k"],
        "after": ["<esc>"]
    }
]
```

(Change `before` to whatever keybinding you are comfortable with!)