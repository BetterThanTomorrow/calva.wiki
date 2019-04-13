Welcome to the Calva wiki!

## Getting Started with Calva
Please read: [[Getting Started]]

TLDR; Calva does not yet start the REPL for you, you need to do that yourself, and also make sure you get the dependencies right. If you are using plain Clojure, or Figwheel, you can start the REPL up like so:


### Clojure only
```sh
$ lein update-in :dependencies conj "[nrepl \"0.6.0\"]" -- update-in :plugins conj "[cider/cider-nrepl \"0.21.1\"]" -- repl
```

### Clojure + ClojureScript + Figwheel
```sh
$ lein update-in :dependencies conj "[nrepl \"0.6.0\"]" -- update-in :dependencies conj "[cider/piggieback \"0.4.0\"]" -- update-in :dependencies conj "[figwheel-sidecar \"0.5.19-SNAPSHOT\"]" -- update-in :plugins conj "[cider/cider-nrepl \"0.21.1\"]" -- update-in "[:repl-options :nrepl-middleware]" conj "[\"cider.nrepl/cider-middleware\"]" -- update-in "[:repl-options :nrepl-middleware]" conj "[\"cider.piggieback/wrap-cljs-repl\"]" -- repl
```

### Shadow-cljs
For [shadow-cljs](http://shadow-cljs.org) it is a bit less wordy:

```sh
$ shadow-cljs -d cider-nrepl:0.21.2-SNAPSHOT watch app
```

Then, from VS Code, open up a `clj`,`cljs`, or `edn` file in your project root and issue the *Calva Connect* command, `ctrl+alt+v c`.

## Contributing
Interested in contributing? See [[How to Contribute]].

*NB* Right now the development is carried out on the `dev` branch. You should visit [#calva-dev](https://clojurians.slack.com/messages/calva-dev/) on the Cojurians Slack to have a chat first so that you base your PRs off on the right stuff.