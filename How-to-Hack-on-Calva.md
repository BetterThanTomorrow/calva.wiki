Calva is mostly TypeScript, but some things are written in ClojureScript. The cljs code is compiled by [`shadow-cljs`](http://shadow-cljs.org) into a `:node-library`, that is then required from TypeScript.

## The Setup:

Start by saying hello in [#calva](https://clojurians.slack.com/messages/calva/) at the Clojurians Slack. Then:

1. Clone your fork of https://github.com/BetterThanTomorrow/calva
1. **Checkout the `dev` branch**. This is where all Calva development happens.
1. Open the project root directory in VS Code. (You are using VS Code and Calva, right?)
1. Open an integrated Terminal and `npm install`

The dev process looks like so:

1. From the VS Code Terminal menu, choose: **Run Build Task…** (`ctrl+shift+b`).
   1. Wait for it to
      1. Build the `:node-library`, `:calva-lib`, and run its tests
      1. Build the TypeScript code
      1. Start watching.
1. (Optional, if you want to play with the cljs part of Calva) **Jack in Calva to Calva itself**.
   1. Run jack-in and select to start the `:calva-lib` build
   1. **Wait until you see "Build completed" in the terminal for the shadow-cljs build** (see below and [related issue](https://github.com/BetterThanTomorrow/calva/issues/1027))
   1. After the build is completed, choose to connect to the `:calva-lib` cljs REPL.
1. Start the extension in debug mode (the Extension Host): `F5`.
1. Hack away. The watch tasks will rebuild the extension really quickly.
   * You'll find the output from the build task in the vscode Terminal view, and for the cljs part in its Jack-in terminal.
1. Restart the extension host when you have new TS code to test (cljs code will hot-reload, just as you are used to).

About waiting for the build to complete.

> Currently when jacking into Calva, when you start the `:calva-lib` build then also select the same build to connect to before the terminal shows that the shadow build completed, then open the extension host, things to not work, like evaluation.
> If you wait for the build to show completed in the terminal before selecting `:calva-lib` to connect to in the prompt, then open the extension host, things work as expected.

### Testing

Calva has four bodies of automatic testing, all of which are run as part of the Calva CI pipeline:

1. Unit tests for the ClojureScript library, `calva-lb`
1. Unit tests for the TypeScript code.
1. Integration tests for the Calva extension.
1. Unit tests for the tmLanguage Syntax grammar.

#### calva-lib
While developing, the `calva-lib` tests are run automatically as part of the watcher process. You only need to be concerned with the grammar tests if you are hacking on the grammar. We haven't written about how to run those, it involves using Atom, contact us and we'll show you.


#### TypsScript unit tests
You can run the TS unit tests in (at least) two ways:

1. From the command line: `npm run unit-test`.
1. Using the [Mocha Test Explorer Extension](https://marketplace.visualstudio.com/items?itemName=hbenl.vscode-mocha-test-adapter).

It is recommended you use both methods.

The coverage is slim so far. Please consider helping the Calva project by adding test suites and adding to the existing ones.

#### Integration tests

These are just a stub right now. Please help in adding some meaningful tests.

Running the integration tests is done from the command line `npm run integration-test`. **However**, you need to not have VS Code running when you do it.

#### Syntax grammar

Calva has two sets of grammars.
1. One is the tokeniation used for structural editing, navigation, rainbow parens, and various features in Calva. That is tested via the TS unit tests mentioned above.
1. The other grammar is the tmLanguage file that VS Code uses for basic syntax highlighting.

##### Updating the tmLanguge grammar

The tmLanguage Clojure grammar originated in Atom and still needs Atom for the automated testing:

1. Open the src/calva-fmt/atom-language-clojure directory in Atom.
1. **Run Package Specs**
1. Update the [grammar cson](https://github.com/BetterThanTomorrow/calva/blob/master/src/calva-fmt/atom-language-clojure/grammars/clojure.cson) (I do this in VS Code, because I love VS Code).
1. In Atom, **Run Package Specs**

You probably need to update the [specs](https://github.com/BetterThanTomorrow/calva/blob/dev/src/calva-fmt/atom-language-clojure/spec/clojure-spec.coffee) too, depending on the change. _Consider writing a test that catches if your change to the grammar would be removed._

For actually making the grammar work in VS Code, you need to convert the CSON grammar file to JSON:

1. From the root folder of the Calva repo run `npm run update-grammar`. This creates the `clojure.tmLanguage.json` file used by VS Code.
1. Restart the debug session to test the grammar in VS Code.
1. Once you are satisfied that the grammar works: **This file should also be committed to the source repository.**

Please don't hesitate to holler at @pez on the Clojurians slack.

## Editing Documentation

The Calva source for the Calva documentation, located at [calva.io](https://calva.io), is in the `docs/site` directory. It's built using [MkDocs](https://www.mkdocs.org) + [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and is hosted by GitHub Pages.

If you're making changes to the docs that are not associated with code changes, make the changes on the `master` branch. If you're making doc changes associated with code changes, make them on the branch that contains the code changes.

1. Install MkDocs + Material. From the Calva directory, run:

   ```sh
   pip install -r requirements.txt
   ```

   (Or your preferred method from https://squidfunk.github.io/mkdocs-material/getting-started/)

   If you get an error with the pip install method above, you may have an older version of python. If you install python 3.7 and run the following command, it should work:

    ```sh
    python3.7 -m pip install -r requirements.txt
    ```

2. Run the MkDocs server:

   ```sh
   mkdocs serve
   ```

3. Visit http://localhost:8000

4. Edit docs. It's all Markdown. When you save, the changes will be reloaded in the browser.

Note: The MkDocs Markdown is a bit pickier than GitHub's, so make sure to use four indents, put an empty line before bulleted lists, and so on. The VS Code extension markdownlint helps with following the appropriate style. _And make sure to check the results at your local site._

## Before Sending Pull Requests

Feel invited to send us a PR just as a way to get feedback. You don't need to wait until your code works or the change is completed. **Work in progress is totally PR-able.**

**Make sure you are directing the pull request at the `dev` branch**, unless you have reasons to target some other branch. Also, ”some other branch” is **never** `master`, which happens to be the default.

Also:

1. Please strongly consider **filing an issue** for the thing you are fixing, wether it is a bug, a change to a feature, or a new feature. (Unless, of course, such an issue already exists.)
1. If your PR is more than just fixing a typo, have your work in a feature branch. Since most PRs will be of a work-in-progress nature, you are welcome to follow our convention of naming our feature branches `wip/<short-feature-title>`.
1. Update `CHANGELOG.md` under `[Unreleased]`. Link your entry to the issue you are fixing.
1. In PR commit message, mention any issues you are addressing or fixing (maybe, as per **1.**). Use the [fixes/closes syntax](https://help.github.com/en/articles/closing-issues-using-keywords), if applicable. (If you are not fixing the entire issue, say something like ”Addressing: #42”).
   * This will make people looking at that issue see that there is work being done, where it is carried out, and what is being changed. Also using the ”Fixes” syntax will make GitHub automatically close the issue, linking the commit that did it, when the commit is merged onto master. GitHub is awesome with this, let's leverage!
1. Keep the changes focused on the thing you are adding/fixing. This will make it smoother for us to consider wether the changes should be merged or not. If you see room for refactoring and code style changes and such (there is plenty of this), you are welcome to suggest these changes in separate PR.

Please also see:

* Our [Pull Request Template](https://github.com/BetterThanTomorrow/calva/blob/dev/docs/pull_request_template.md) for more info on what a full PR cycle can look like.
* The documentation of [our integration process](https://github.com/BetterThanTomorrow/calva/blob/dev/docs/integration.md) (It's for internal use in the Calva team, but good for orientation).

## After Sending Pull Requests

When you have issued your pull request, it is best to ping us about it to catch our attention. The [#calva channel](https://clojurians.slack.com/messages/calva/) of the Clojurians Slack is a good place for this ping, mention `@pez`, `@cfhse` and `@ksthen` even.

We will try to get back to you quickly with our assessment of wether this PR fits the Calva path. Depending on the nature of the change it might need some discussion.

We use [Circle-CI](https://circleci.com/) to automatically build any updates to a PR. It will run the automated tests and give you feedback on the PR page on Github. It will also build a VSIX package for you. _Every time you have pushed updates to the PR, please download it and smoke test it some._ Our release process relies on that the VSIX packages are sanity checked along the development process. See [[Testing VSIX Packages]].


## To Get Your PR Merged
1. The Calva team will have to agree it fits [[the path Calva is travelling along|Home#the-tao-of-calva]].
1. All tests must pass. Please add some basic unit tests for the thing you are fixing.
   * Since much of the code is not factored for testing, this can be a bit tricky, so we do not always demand it.
1. Any changes to `README.md` are done (or, if you prefer we write it, communicated to us).
1. The VSIX package is tested by you.

Again, see the [Pull Request Template](https://github.com/BetterThanTomorrow/calva/blob/dev/docs/pull_request_template.md) for more.

See also: [[Testing VSIX Packages]]

## Just One More Thing

Happy Calva Hacking! ❤️