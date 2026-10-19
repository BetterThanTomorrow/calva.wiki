Calva is a TypeScript project. Some things are written in ClojureScript. The ClojureScript code is compiled by [`shadow-cljs`](http://shadow-cljs.org) into a node-js library, which is required from the TypeScript code.


Please start by saying hello in [#calva](https://clojurians.slack.com/messages/calva/) at the Clojurians Slack.

## Prerequisites

* VS Code
* Node.js
* Java
* The CLojure CLI, see [Install Clojure](https://clojure.org/guides/install_clojure), although if you are a Windows user the better option may be to install deps.exe from [deps.clj by @borkdude](https://github.com/borkdude/deps.clj) and rename it to `clojure.exe`, placing it somewhere on your system **Path**.

## The Setup

1. Install Mocha Test Explorer Extension
1. Install Prettier Extension
1. Install Joyride Extension (the docs task uses it to connect the docs REPL)
1. Clone your fork of https://github.com/BetterThanTomorrow/calva
1. **Checkout the `dev` branch**. This is where all Calva development happens.

## The dev process:

1. Open the project root directory in VS Code.
1. From the VS Code Terminal menu, choose: **Run Build Task…** (`CTRL`+`Shift`+`B`).
1. Wait for it to
   1. Build `:calva-lib`, and run its tests
   1. Build the TypeScript code
   1. Start these watchers:
      1. Prettier Format watcher - formats the TypeScript code when save a file
      1. shadow-cljs watcher - the build task connects Calva to this REPL with the `Calva` connect sequence, which starts watching `:calva-lib`, `:repl-output-ui`, and `:test`, and will rerun tests on save of a Calva ClojureScript file
      1. TypeScript watcher - this will recompile on save of a Calva TypeScript file
      1. TypeScript Tests watcher - this will run the TypeScript test suite on save of any TypeScript or ClojureScript file
      1. ESLint watcher - this will lint the TypeScript files
1. The build task also starts the **Calva Docs** task, in its own terminal group. It serves the documentation at http://127.0.0.1:8484 and connects Calva to the docs builder's REPL. See [Editing Documentation](#editing-documentation).
1. When all watchers are stable (look at the terminals) start the extension in debug mode by selecting menu option Run > Start Debugging (`F5`). This will open a second VS Code window where your modified Calva runs.
1. If the Calva REPL got disconnected, connect it again from the first VS Code window with the command "Calva: Connect to a running REPL in your project", choosing the `Calva` connect sequence.

It will look something like so:

<img width="1801" alt="image" src="https://user-images.githubusercontent.com/30010/161379670-b2206e17-d83e-4cd1-9fcf-0b1aedea8638.png">

Happy Calva Hacking! Restart the extension host when you have new TypeScript code to test (ClojureScript code will hot-reload, just as you are used to).

### deps.clj Uncommited Changes

Calva bundles deps.clj.jar and also automatically downloads any new versions at Calva startup. So when you run Calva in development mode, and a new version is detected, your local git repository will get uncommitted changes of the jar and of the version file. You can either ignore this, and just avoid committing the files, or you can file a PR which bumps the deps.clj version. Check the CHANGELOG.md file for earlier such updates to see what you should put in the `[Unreleased]` section.

### Save time with Calva Connect Sequences

When working with the TypeScript code, you are back in the land where developers haven't yet discovered _Interactive Programming_. It is a cycle of **recompiling**, **restarting**, **retesting** over and over again. With VS Code and Calva **recompile** and **restart** are quick, but **restarting** can be prolonged if you need to also start the REPL of the project you use for **retesting**.

You can save quite a lot of time using the **Copy Jack-in command line** command together with **Calva Connect to a Running REPL** in the session where you run the development version of Calva. Then you don't need to wait for the REPL to start when you have restarted the debug extension host. Use a [Calva Connect Sequence](https://calva.io/connect-sequences/), including the `autoSelectForConnect` feature to make the reconnection fully automatic.

Note: _You can still run the copied jack-in command line in the VS Code integrated terminal. VS Code will keep any terminal sessions during such reloads._

### Debugging

Depending on what parts of Calva you are working with, the debug options look differently. Generally:

* **TypeScript**: Use the debugger and the debug console. So, when you have started the extension in debug mode as per above, you go back to the Calva code base and place debug breakpoints which you then trigger in the debugged instance. Note that you have three types of breakpoints at your disposal, and you can also mix them somewhat. Logpoints are a bit like Clojure's `tap>`.
* **ClojureScript**: Here you have full _Interactive Programming_ powers. Evaluate a function to change its behaviour, use shadow-cljs hot-reload, `tap>` values out to the shadow-cljs inspector, inspect values flowing through the functions using inline `def`s (see [this video](https://www.youtube.com/watch?v=4UvT0yqBDw8) for an example of this technique), or whatever is your favorite trick.

Code that does not integrate with VS Code can also be explored from unit-tests:

* **TypesScript** - `src/extension-test/unit` - Use the [Mocha TestExplorer](https://marketplace.visualstudio.com/items?itemName=hbenl.vscode-mocha-test-adapter) to get a super nice UI for this.)
* **ClojureScript** - `src/cljs-lib/test/calva` - These tests run automatically every time you save a file. You can of course also run them using any Interactive Programming tricks you fancy.

See below for more on testing.

**NB**: A great _Contribute to Calva_ opportunity.

> If you are looking for ways to contribute to Calva, here is an area where you can make a huge difference: All too much of the TypeScript code is unnecessarily integrated with VS Code (imports `vscode` or operate on input that relies on `vscode`). Extracting such code out to modules that can be unit tested, and setting up some first unit tests, is a super opportunity to help the Calva project.

> Our integration and e2e testing has saved us many times from shipping bugs. But it has also missed a lot of cases, because we have very low coverage. Please help with increasing this coverage! 🙏 ❤️ 

### Testing

Calva has five bodies of automatic testing, all of which are run as part of the Calva CI pipeline:

1. Unit tests for the ClojureScript library, `calva-lb`
1. Unit tests for the TypeScript code.
1. Integration tests for the Calva extension.
1. End to End tests for the Calva extension (utilizing [Joyride]([joyride](https://github.com/BetterThanTomorrow/joyride)))
1. Unit tests for the TMLanguage Syntax grammar.

#### calva-lib

The `calva-lib` tests are run automatically as part of the watcher processes. 

#### TypsScript unit tests
You can run the TS unit tests in (at least) two ways:

1. From the command line: `npm run unit-test`.
1. Using the [Mocha Test Explorer Extension](https://marketplace.visualstudio.com/items?itemName=hbenl.vscode-mocha-test-adapter).

It is recommended you use both methods.

The coverage is slim so far. Please consider helping the Calva project by adding test suites and adding to the existing ones.

#### Integration tests

These do not provide the coverage they could provide. Please help in adding some meaningful tests.

Running the integration tests is done from the command line `npm run integration-test`. **However**, you need to not have VS Code running when you do it.

#### End 2 end tests

These tests the Calva extension from ”outside”, starting it and firing commands at it. (Just one command so far, please help in increasing the coverage. The test runner can test both a built VSIX and the code on the file system.

#### Syntax grammar

Calva has two sets of grammars.
1. One is the tokeniation used for structural editing, navigation, rainbow parens, and various features in Calva. That is tested via the TS unit tests mentioned above.
1. The other grammar is the [tmLanguage]((https://macromates.com/manual/en/language_grammars) file that VS Code uses for basic syntax highlighting.

##### Updating the tmLanguge grammar

The tmLanguage Clojure grammar originated in Atom and still needs Atom for the automated testing:

1. Open the src/calva-fmt/atom-language-clojure directory in Atom.
1. **Run Package Specs**
1. Update the [grammar cson](https://github.com/BetterThanTomorrow/calva/blob/published/src/calva-fmt/atom-language-clojure/grammars/clojure.cson) (I do this in VS Code, because I love VS Code).
1. In Atom, **Run Package Specs**

You probably need to update the [specs](https://github.com/BetterThanTomorrow/calva/blob/dev/src/calva-fmt/atom-language-clojure/spec/clojure-spec.coffee) too, depending on the change. _Consider writing a test that catches if your change to the grammar would be removed._

For actually making the grammar work in VS Code, you need to convert the CSON grammar file to JSON:

1. From the root folder of the Calva repo run `npm run update-grammar`. This updates the `clojure.tmLanguage.json` file used by VS Code.
1. Restart the debug session to test the grammar in VS Code.

Please don't hesitate to holler at @pez on the Clojurians slack.

## Editing Documentation

The Calva source for the Calva documentation, located at [calva.io](https://calva.io), is in the `docs/site` directory. A small Clojure program in the `docs-builder` directory builds it into a static site, which is hosted by GitHub Pages.

If you're making changes to the docs that are not associated with code changes, make the changes in a branch based on the `published` branch. If you're making doc changes associated with code changes, make them on the branch that contains the code changes.

1. Start the docs server. The build task starts it for you, as the **Calva Docs** task. You can also run that task by itself, from the VS Code Terminal menu: **Run Task…** → **Calva Docs**. The task starts the docs builder with an nREPL server, and connects Calva to it as the `docs` REPL session.

   Outside VS Code, from the Calva directory, run:

   ```sh
   npm run watch-docs
   ```

1. Visit http://127.0.0.1:8484

1. Edit docs. It's all Markdown, plus admonitions (`!!!` and `???`) and content tabs (`===`). The body of an admonition or a tab is indented four spaces. When you save, the site is rebuilt and the browser reloads.

The builder checks for problems a reader would run into: links to pages that are not in the site navigation, links to headings that don't exist, and admonitions or tabs it can't read. The **Calva Watch Docs** terminal lists them after each build. The production build fails on them. To run that build yourself, from the `docs-builder` directory:

```sh
clojure -M:build
```

_And make sure to check the results at your local site._

To work on the builder itself, use the `docs` REPL session. When you save a file in `docs-builder/src`, the builder reloads and rebuilds the site.

## Before Sending Pull Requests

Feel invited to send us a PR just as a way to get feedback. You don't need to wait until your code works or the change is completed. **Work in progress is totally PR-able.**

**Make sure you are directing the pull request at the `dev` branch**, unless you have reasons to target some other branch. Also, ”some other branch” is **never** `published`, which is the default branch, unless your changes are only to documentation.

Also:

1. Please strongly consider **filing an issue** for the thing you are fixing, whether it is a bug, a change to a feature, or a new feature. (Unless, of course, such an issue already exists.)
1. If your PR is more than just fixing a typo, have your work in a feature branch. Since most PRs will be of a work-in-progress nature, you are welcome to follow our convention of naming our feature branches `wip/<short-feature-title>`.
1. Update `CHANGELOG.md` under `[Unreleased]`. Link your entry to the issue you are fixing.
1. In PR commit message, mention any issues you are addressing or fixing (maybe, as per **1.**). Use the [fixes/closes syntax](https://help.github.com/en/articles/closing-issues-using-keywords), if applicable. (If you are not fixing the entire issue, say something like ”Addressing: #42”).
   * This will make people looking at that issue see that there is work being done, where it is carried out, and what is being changed. Also using the ”Fixes” syntax will make GitHub automatically close the issue, linking the commit that did it, when the commit is merged onto `published`. GitHub is awesome with this, let's leverage it!
1. Keep the changes focused on the thing you are adding/fixing. This will make it smoother for us to consider whether the changes should be merged or not. If you see room for refactoring and code style changes and such (there is plenty of this), you are welcome to suggest these changes in separate PR.

Please also see:

* Our [Pull Request Template](https://github.com/BetterThanTomorrow/calva/blob/dev/docs/pull_request_template.md) for more info on what a full PR cycle can look like.
* The documentation of [our integration process](https://github.com/BetterThanTomorrow/calva/blob/dev/docs/integration.md) (It's for internal use in the Calva team, but good for orientation).

## After Sending Pull Requests

When you have issued your pull request, it is best to ping us about it to catch our attention. The [#calva channel](https://clojurians.slack.com/messages/calva/) of the Clojurians Slack is a good place for this ping. Mention `@pez` and `@bringe`.

We will try to get back to you quickly with our assessment of whether this PR fits the Calva path. Depending on the nature of the change it might need some discussion.

We use [Circle-CI](https://circleci.com/) to automatically build any updates to a PR. It will run the automated tests and give you feedback on the PR page on Github. It will also build a VSIX package for you. _Every time you have pushed updates to the PR, please download it and smoke test it some._ Our release process relies on that the VSIX packages are sanity checked along the development process. See [[Testing VSIX Packages]].

## To Get Your PR Merged
1. The Calva team will have to agree it fits [[the path Calva is travelling along|Home#the-tao-of-calva]].
1. All tests must pass. Please add some basic unit tests for the thing you are fixing.
   * Since much of the code is not factored for testing, this can be a bit tricky, so we do not always demand it.
1. Any changes to `README.md` are done (or, if you prefer we write it, communicated to us).
1. The VSIX package is tested by you.

Again, see the [Pull Request Template](https://github.com/BetterThanTomorrow/calva/blob/published/docs/PULL_REQUEST_TEMPLATE.md) for more.

See also: [[Testing VSIX Packages]]

## Just One More Thing

Happy Calva Hacking! ❤️