Currently Calva is mostly JavaScript renamed to `.ts`, but slowly being migrated to being mostly ClojureScript. The plan is to have most of the ”logic” build with ClojureScript while keeping the integration with VS Code in TypeScript. (There are reasons for this, that I'll find the time to write about some time.)

The ClojureScript parts are built into a JavaScript library using [`shadow-cljs`](http://shadow-cljs.org). This library is imported into the TypeScript files and it all is then compiled into the extension.

## Setup

Assuming you have `shadow-cljs` and `clojure` installed:

1. Open the project root directory in VS Code (`code .` if you have set up things like a boss)
1. Open the integrated Terminal and `npm install`
1. Run the build task: **Tasks -> Run Build Task…** and choose `Watch CLJS` and wait for it to compile the library and start watching (takes a little while).
1. Run the build task `Watch TS` and wait for it to compile the Calva extension (goes really quickly).
1. Start the extension in debug mode (the Extension Host): `F5`.
1. Connect Calva: `ctrl+alt+v c` and select the `:calva` build. (Switch off Calva's auto connect feature in Settings for this Workspace).

_The `Watch CLJS` task starts with cleaning everything so it is important to start the tasks in the the above order and endure the little waiting between them._

As you change CLJS code, `shadow-cljs` will recompile the library really fast. The TypeScript watcher will do the same with TS code. To test the changes you need to restart the Extension Host. (If you know how to get live reload to work, please let me know.)

For the CLJS code you can use the REPL connection to evaluate code inline or send it to the REPL. For TS code there is the debugger to assist.

Please don't hesitate to ask for assistance in the [#calva-dev](
https://clojurians.slack.com/messages/calva-dev/) channel of the Clojurians Slack.

## Pull Requests welcome!

Currently development is being done directly to `master` so base your contribution branch in your fork there.

When you have issued your Pull Request it is best to ping us about it to catch our attention. Again. [`#calva-dev` channel](https://clojurians.slack.com/messages/calva-dev/) of the Clojurians Slack is a good place to ping us.

Please consider contributing to the porting, as this will be a lot of work. Contact us and we can discuss together how we should go about it.