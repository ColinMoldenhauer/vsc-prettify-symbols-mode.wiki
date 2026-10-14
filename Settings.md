Settings of Prettify Symbols Mode (Continued). The [README](https://github.com/ColinMoldenhauer/vsc-prettify-symbols-mode#configuration) explains them in more detail; this page is a quick reference. All keys can also be set in the VS Code settings UI.

## Global settings

* `prettifySymbols.substitutions`: array of language entries, see below.
* `prettifySymbols.revealOn`: when to show the original ("ugly") text. `"cursor"` (default), `"cursor-inside"`, `"active-line"`, `"selection"` or `"none"`.
* `prettifySymbols.prettyCursor`: rendering of a symbol that is contacted by the cursor. `"boxed"` (default) displays a box outline, `"none"` does not change its appearance.
* `prettifySymbols.adjustCursorMovement`: if `true`, cursor movement treats each symbol as a single character. Defaults to `false`. This currently does not work for all kinds of cursor movement.
* `prettifySymbols.insertionPosition`: `"before"` (default) or `"after"`. Where the "pretty" text is inserted relative to the original text; `"before"` avoids issues with syntax highlighting.
* `prettifySymbols.preserveAlignment`: `"off"` (default), `"end-of-line"` or `"all"`. Pads a symbol that is shorter than its "ugly" text with spaces, so that trailing comments (`"end-of-line"`) or all text after the following spaces (`"all"`) keep their column.

## Language entries

Each entry of `prettifySymbols.substitutions` has:

* `language`: the languages the entry applies to. Can be any of
  1. a language identifier as defined by VS Code and the extensions you have installed (e.g. `"ocaml"`, `"fsharp"`, `"plaintext"`),
  2. a [`DocumentFilter`](https://code.visualstudio.com/api/references/vscode-api#DocumentFilter), composed of one or more of
     * `language`: a language identifier
     * `pattern`: a glob pattern (e.g. `"**/*.{txt,ml}"`)
     * `scheme`: a URL scheme (e.g. `"http"` or `"file"`)
  3. an array of (1) and (2).
* `revealOn`, `prettyCursor`, `adjustCursorMovement`: override the global settings of the same name for this entry.
* `substitutions`: array of substitutions, see below.
* Advanced options, only needed together with `"scope"`: `hideTextMethod`, `combineIdenticalScopes`, `textMateGrammar`, `textMateInitialScope`.

## Substitutions

* `ugly` [required]: a JavaScript regular expression describing the text to be replaced.
* `pretty`: plain-text replacement. Unicode characters can be used directly or escaped, e.g. `∑` is ∑. If omitted, `style` must be given and is applied to the "ugly" text instead.
* `pre`: the text before `ugly` must match this regular expression for the substitution to proceed.
* `post`: the text after `ugly` must match this regular expression for the substitution to proceed.
* `scope`: restrict the substitution to tokens with this TextMate scope. Experimental, only available on VS Code versions older than 1.21.1.
* `style`: styling applied to `pretty`
  * `border`, `textDecoration`, `color`, `backgroundColor`: CSS properties
  * `light`: the same four properties, applied when a light theme is selected
  * `dark`: the same four properties, applied when a dark theme is selected

## Commands

For keybindings:
* `prettifySymbols.copyWithSubstitutions`: copy the selected text with "pretty" substitutions applied
* `prettifySymbols.enablePrettySymbols`
* `prettifySymbols.disablePrettySymbols`
* `prettifySymbols.togglePrettySymbols`
