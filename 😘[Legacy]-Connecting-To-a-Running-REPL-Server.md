This is mostly for _Calva Legacy_ users. _You should not be one of those, please upgrade_, and please see [[Connect Calva to Your Project]] for information about how to connect with the new Calva.

---

To connect Calva to your project, the procedure is:

0. Set up dependencies
1. Start a REPL
   1. For ClojureScript, also start a cljs-repl
2. Connect Calva

## From scratch using the Reagent Leiningen template

A quick way to get started with Clojure and ClojureScript is to use the [reagent-template](https://github.com/reagent-project/reagent-template) for [Leiningen](http://leiningen.org/). It has all the dependencies required if you use the `+cider` option when creating a new project. From a terminal:

```
$ lein new reagent <project-name> +cider
$ cd <project-name>
$ lein repl
<project-name>.repl=> (user/start-fw) (user/cljs)
```

Note where the output says:
```Starting server at http://0.0.0.0:3449```
That's where you surf with your browser to see the Hello World-ish webb app you've just built.

When you see the webb app running, open up `<project-name>` in VS Code and open a Clojure or ClojureScript file, then tell Calva to connect, `ctrl+alt+v c` (hold `ctrl` and `alt` down while pressing `v`, release all buttons and then press `c`). Then evaluate the file, `ctrl+alt+v enter` and everything should be set.

Not into Reagent, or have an existing project you want to use with Calva? Read on.

## Dependencies

Calva depends on nREPL and Cider nREPL middleware. I recommend these versions (for now:
* `nrepl` - 0.6.0
* `cider/cider-nrepl` - 0.21.1

If you are using Leiningen you do not need to add the `nrepl` dependency, just the `cider-nrepl` one.

One place to configure it (if you're using Leiningen) is in the `~/.lein/profiles.clj` like so:

### Clojure
```clojure
{:repl {:plugins [[cider/cider-nrepl "0.21.2-SNAPSHOT"]]
        :dependencies [[nrepl "0.6.0"]]}}
```

### ClojureScript

Depends on if you are using Figwheel, Figwheel-main or Shadow-cljs. For shadow-cljs see the [Calva section](https://shadow-cljs.github.io/docs/UsersGuide.html#_calva_vs_code) in the shadow-cljs User Guide.

#### Figwheel with leiningen

For Figwheel, most projects have this setup in the project configuration file. But you can have it configured in your profiles.clj as well. A complete repl profile (from Calva's point of view), will look like so:

```clojure
{:repl {:plugins [[cider/cider-nrepl "0.21.2-SNAPSHOT"]]
        :dependencies [[nrepl "0.6.0"]
                       [cider/piggieback "0.4.0"]
                       [figwheel-sidecar "0.5.18"]]
        :repl-options {:nrepl-middleware [cider.piggieback/wrap-cljs-repl]}}}
```

## Starting the REPLs
You need to start the REPLs outside Calva (usually in a terminal), then connect. If you are using Leiningen, that means something like:

```bash
$ lein repl
```

### ClojureScript
For ClojureScript currently, Figwheel and Shadow-cljs are supported.

#### Shadow-cljs
Shadow-cljs folks do not need to start an interactive repl. It's enough to start the app like so:

```bash
$ shadow-cljs watch <build>
```

For Calva to be able to connect the app needs to be started (opened in the browser or node running). Again see the [Calva section](https://shadow-cljs.github.io/docs/UsersGuide.html#_calva_vs_code) in the shadow-cljs User Guide.

#### Figwheel with leiningen
Start the ClojureScript REPL from the Clojure REPL prompt:

```clojure
 => (require '[figwheel-sidecar.repl-api :as figwheel]) (figwheel/start-figwheel!) (figwheel/cljs-repl)
```

(Consider adding something like a `(start)` function in your projects `user` namespace to pack these calls together.)

The CLJS REPL will start when you open your app in the browser.


#### Figwheel-main with cli tools

Start a nrepl server and a repl

```sh
clj -Sdeps "{:deps {cider/piggieback {:mvn/version \"0.4.0\"} nrepl {:mvn/version \"0.6.0\"}}}" -m nrepl.cmdline --middleware "[cider.piggieback/wrap-cljs-repl]" -i
```

Paste and run following in the running repl to start your figwheel-main build named `dev`, and a cljs repl

```clj
(require '[figwheel.main.api :as fig])
(fig/start "dev")
```

In `VSCode settings -> Extensions -> Calva -> Calva: Start CLJSREPLCommand`, paste the following to make the editor able to evaluate cljs through cider.piggieback over nrepl

```
(do
  (require '[cider.piggieback :refer [cljs-repl]]
           '[figwheel.main.api :refer [repl-env]])
  (cljs-repl (repl-env "dev") :output-dir "target/public/cljs-out/dev"))
```

## Connecting

In VSCode, connect Calva: `ctrl+alt+v c`.

**Note** If your workspace root is not the same as the project root of your Clojure project you must tell Calva which subdirectory is the project root. Search for `calva.projectRootDirectory` in settings and modify the workspace settings. This path should be relative to the workspace root (which is why it defaults to `.`).