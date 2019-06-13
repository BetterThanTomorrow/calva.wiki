Calva tries to make it easy to evaluate code, supporting interactive development.

NB: _The below assumes you have read about [[Finding Calva Commands and Shortcuts]]._

There are some different ” flavors” to the evaluation. And it depends if you are evaluating in a file editor or a in a REPL window.

# Evaluation in a File Editor

Calva has commands for evaluating the **current form** and the **current top-level form**. The current form commands either uses the current selection, if any, or otherwise based on the cursor position. Play some with the command **Calva: Select current form** to figure out what Calva thinks is the current form for some different situations.

You can also choose what should happen with the results:

1. Inline. This will display the results (or some of it, if it is long) inline in the editor. _It will also print the results in the **Calva says** output channel._
1. Pretty printed. The output is sent to the **Calva says** output channel, pretty printed.
1. To comments. This will pretty print the results as comment lines below the current line.
1. Replace the evaluated code. This will do what it says, the evaluated code will be replaced with its results. Useful for transforming literal data structures, but has limitations in some situations, e.g. when you have functions as part of the data structure.

## Send to REPL window

You can also evaluate the current form, or current top-level form, to the REPL window for evaluation. This is currently the only way to get a readable and clickable stack trace in cases where evaluation results in such errors.

## Copying the inline results
This was asked in [issue #219](https://github.com/BetterThanTomorrow/calva/issues/219):

> Given this inline evaluation:
> 
> ![](https://user-images.githubusercontent.com/873610/59314717-29679b80-8c7c-11e9-9ae1-04efc796cb51.png)
> 
> How do I capture the text as the result? If I execute this again and send it to the repl, it'll be a different value. I want to get it on my clipboard.

Answer:
1. Copy it from the **Calva says** output pane. Everything that you evaluate inline also gets printed there.
2. Use the **Copy last evaluation results** command, `ctrl+alt+c ctrl+c`.

# Evaluating in a REPL window

To evaluate code in the REPL window type it at the prompt and submit it. (There is also a repl history that you can access with `alt+up/down`.)

Note that the repl prompt is a _multiline_ mini Clojure editor. So if you press `enter` while the cursor is not at the end of the line, it will create a new line. To submit the code at the prompt you have three options:

1. Place the cursor at the end of the all the code, `end` (`fn+right` on Macs lacking an `end` key).
2. Press `alt+enter`. This submits and prints the results un-altered.
3. Press `ctrl+enter`. This submits and will pretty print the results.

See also above about sending forms from the file editors to the REPL window for evaluation.

# Copy Last Results

There is a command for copying the last evaluation results, with the default keyboard shortcut: `ctrl+alt+c ctrl+c`.

This works regardless if you have evaluated in a file editor or in a REPL window.