Calva is made from a mix of JavaScript and ClojureScript code and builds with the [`shadow-cljs`](http://shadow-cljs.org) toolchain.

1. Fork and clone your fork.
1. Create a new branch for your changes. (See below for choosing where to branch off from.)
1. `npm install`
1. Open the project root directory in VS Code (`code .` if you have set up things like a boss)
1. In VS Code run the build task: *Tasks -> Run Build Task…*. Wait for it to compile Calva and start watching.
1. Connect Calva: `ctrl+alt+v c` and select the `:calva`build. (Switch off Calvas auto connect feature in Settings for this Workspace).
1. Start the extension in debug mode (the Extension Host): `F5`.

As you change code, `shadow-cljs` will recompile the extension really fast, but you need to restart the Extension Host. (If you know how to get live reload to work, please let us know.)

When you have issued your Pull Request it is best to ping us about it to catch our attention. The [`#editors` channel](https://clojurians.slack.com/messages/editors/) of the Clojurians Slack is a good place to ping us.

## Calva is Being Rewritten in ClojureScript

As stated above Calva is currently a mix of ClojureScript and JavaScript. Mostly the latter. We started with an idea of porting everything ”as is”, warts and all, to ClojureScript and then clean stuff up later, but now we have realized that the amount of cleaning needed is such that it is better to start from scratch, rewriting things in Clojurescript.

This rewrite is just started (today at the time of this writing) and happens in the `v2` branch.

To avoid too heavy diversion of the two branches we will mostly do bug fixes in `master`, but depending on the nature of what you want to change we will decide case by case if we will pull new things into the `master`.

Please consider contributing to the porting, as this will be a lot of work. Contact us and we can discuss together how we should go about it.
