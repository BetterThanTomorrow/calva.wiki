To use this extension with REBL do the following.

## Clojure CLI

1.  Add your aliases to your deps.edn file. Use the deps.edn file in the `~/.clojure` directory to enable alias reuse across multiple projects.

    * Add the REBL and nREBL aliases to your deps.edn file. Below is the configuration for REBL on openjdk 12

    ```
    ;; REBL Base
    :rebl
    {:extra-deps {org.clojure/core.async {:mvn/version "0.4.490"}
                    ;; deps for file datafication (0.9.149 or later)
                    org.clojure/data.csv {:mvn/version "0.1.4"}
                    org.clojure/data.json {:mvn/version "0.2.3"}
                    org.yaml/snakeyaml {:mvn/version "1.23"}
                    com.cognitect/rebl
                    ;; adjust to match your install location
                    {:local/root "/Users/ozimos/REBL/latest/REBL.jar"}}}
    ;; REBL 12
    :rebl-12
    {:extra-deps {org.openjfx/javafx-fxml     {:mvn/version "12.0.1"}
                    org.openjfx/javafx-controls {:mvn/version "12.0.1"}
                    org.openjfx/javafx-graphics {:mvn/version "12.0.1"}
                    org.openjfx/javafx-media    {:mvn/version "12.0.1"}
                    org.openjfx/javafx-swing    {:mvn/version "12.0.1"}
                    org.openjfx/javafx-base     {:mvn/version "12.0.1"}
                    org.openjfx/javafx-web      {:mvn/version "12.0.1"}}}

    ;; nREBL
    :nrebl {:extra-deps {rickmoynihan/nrebl.middleware {:mvn/version "0.2.0"}}
                :main-opts ["-m" "nrepl.cmdline" "--middleware" "[nrebl.middleware/wrap-nrebl,cider.nrepl/cider-middleware]"]}      
    ```

    Check out the [REBL github page](https://github.com/cognitect-labs/REBL-distro)  for more info

2. Create a Calva custom connect sequence for your VSCode editor

    * Read the [[Custom Connect Sequences]] wiki page if you haven't
    * Add the following to your vscode settings.json
    ```
    "calva.replConnectSequences": [
            {
                "name": "Rebl Connect",
                "projectType": "Clojure CLI",
                "menuSelections": {
                    "cljAliases": [
                        "rebl",
                        "rebl-12",
                        "nrebl"
                    ],
                },
                "afterCLJReplJackInCode": "((requiring-resolve 'cognitect.rebl/ui))"
            }
        ], 
    ```

3. Start the nREPL server by running the following command in your terminal `clj -A:rebl:rebl-12:nrebl -R:nrepl:cider-clj`.
You can set the command as your default VSCode build task by adding it to your tasks.json
    ```
    {
        // See https://go.microsoft.com/fwlink/?LinkId=733558
        // for the documentation about the tasks.json format
        "version": "2.0.0",
        "tasks": [
            {
                "label": "Clojure REPL",
                "type": "shell",
                "command": "clj -A:rebl:rebl-12:nrebl -R:nrepl:cider-clj",
                "group": {
                    "kind": "build",
                    "isDefault": true
                }
            }
        ]
    }
    ```

4. Connect to the [nREPL server](https://github.com/BetterThanTomorrow/calva/wiki/Connect-Calva-to-Your-Project#connecting-wo-jack-in). Confirm that the REBL app starts up and that the results for expressions evaluated in the Calva REPL are displayed in REBL

## Leiningen

TBD. If you know how to do it, please update this page.

## shadow-cljs

TBD. If you know how to do it, please update this page.
