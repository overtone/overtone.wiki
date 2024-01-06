**Note that you do not _need_ Emacs to work with Overtone. Emacs is one of the more popular editors for Clojure and Overtone, but if you are not yet familiar with Emacs and just want to try out Overtone, then there are more accessible options out there. There is probably a Clojure integration for whatever editor you are using today, so try that first.**

Using Overtone from Emacs isn't different from using any other Clojure library. That said, working comfortably with Clojure from Emacs does require some packages.

- `clojure-mode` provides basic language level support for Clojure, like syntax highlighting
- `cider` provides interactive programming features, like starting or connecting to a Clojure REPL, and evaluating forms inside a buffer
- You almost certainly want some kind of structural editing support. Popular options include `paredit`, `smartparens`, and `parinfer`
- other uesful packages include `rainbow-delimiters` (color matching parenthesis pairs), `agressive-indent`, and `expand-region`

See [The bare minimum, making mayonnaise with Clojure](https://lambdaisland.com/blog/29-12-2017-the-bare-minimum-clojure-mayonnaise), and the [many guides on Clojure.org](https://clojure.org/guides/getting_started), which includes advice about REPLs, and a page about editors.

Note that while Emacs is one of the more commonly used editors for Clojure and Overtone, it has a fairly steep learning curve, and figuring out a good setup that works for you takes time and effort, whether you create a configuration from scratch, or start from one of the popular setups like Prelude, Corgi, Spacemacs, or Doom.

Once you have Emacs set up, Clojure CLI installed, and you have a `deps.edn` pointing at overtone like so:

```
;; deps.edn
{:deps {overtone/overtone {:mvn/version "RELEASE"}}}
```

The basic workflow is like this

- open `deps.edn` in Emacs, or any `.clj` file in the same project
- issue `cider-jack-in`, after a while a Clojure REPL buffer will pop up
- now you can start evaluating code
  - directly inside that REPL buffer
  - or more usefully, inside any Clojure buffer/file within the same project

So create a new file, `my_first_session.clj`

```clj
;; my_first_session.clj

(use 'overtone.live)

(demo (var-saw (+ 440 (* 10 (sin-osc:kr 20)))))
```

Put your cursor at the end of the line that says `(use 'overtone.live)`, and issue `cider-eval-last-sexp` (default binding: `C-x C-e`). Now keep an eye on the REPL buffer, you should see it start up Overtone and SuperCollider.

Once it's ready, put your cursor at the end of the file (or anywhere after `(demo (var-saw ...))`), and do `cider-eval-last-sexp` again.

Congratulations, you are live coding music!