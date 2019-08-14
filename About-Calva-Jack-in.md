Or: How to connect Calva to your projects REPL.

The preferred way is to:

## Let Calva start the REPL for you

This way Calva can make sure it is started with the dependencies needed for a working Clojure and/or ClojureScript session. This is often referred to as **Jack in** (because that is what it is called in CIDER).

Jack-in supports both CLJ and for CLJS, and has built-in configurations for **Leiningen**, **Clojure CLI**, and **shadow-cljs** projects, as well as for the CLJS repl types: **Figwheel Main**, **lein-fiwgheel** (legacy Figwheel), and **shadow-cljs**. 

It works like so:

1. Open a file somewhere in your project directory in VS Code.
1. Issue the command **Start a REPL project and connect**: `ctrl+alt+c ctrl+alt+j`.
1. Answer the quick-pick prompts telling Calva about project types and what profiles to start.

### Troubleshooting

This feature is new and still has some troubles supporting things it should support. I'm at work fixing those issues, so this section should hopefully shrink in the future.

### No Clojure project files found

If you get a message like this
   Cannot find project, no project.clj, deps.edn or shadow-cljs.edn.
Chances are that your vscode workspace root is not the same as your Clojure project root.

#### Jack-in with lein and Windows Powershell

At the moment the **lein** Jack-in does not work if VS Code uses **Powershell**. Change the default shell from **Powershell** to **Cmd** for now. To do it, press ctrl+shift+P and type 'Terminal' and choose "Select default shell" from search drop down.

_Please note that this does not effect **cli/deps** Jack-in, which assumes Powershell._

## Connecting w/o Jack-in

If, for whatever reasons, you can't use Jack-in with your project (possibly because the REPL is started as part of some other job) all is not lost. Old fashioned **Connect to a running REPL** is still there for you.

However, just as before it can be tricky to get the dependencies right. Consider using **Jack in** to inform yourself on how to start your REPL to Calva's satisfaction. When you use Jack in, Calva starts a VS Code task for it and the command line used is displayed in the terminal pane used to handle the task. Reading that command line tells you what dependencies are needed for your project.

Even better: Copying that command line gives you the command to start the REPL with the correct dependencies.

All this said, I still recommend you challenge the conclusion that you can't use Jack-in.