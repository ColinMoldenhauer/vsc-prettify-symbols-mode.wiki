Collection of substitutions for [Prettify Symbols Mode (Continued)](https://github.com/ColinMoldenhauer/vsc-prettify-symbols-mode). Please add your own languages, recommendations, corrections and comments.

## How to use the examples

The language pages list substitutions that go into the `substitutions` array of a language entry in your `settings.json`:

```json
"prettifySymbols.substitutions": [{
    "language": "python",
    "substitutions": [
        { "ugly": "lambda", "pretty": "λ", "pre": "\\b", "post": "\\b" }
    ]
}]
```

The `ugly`, `pre` and `post` values are regular expressions inside a JSON string, so every backslash has to be written twice. See the [Settings](Settings) page for all options.

> **Note:** the settings prefix is `prettifySymbols`. The original extension used `prettifySymbolsMode`; if you copy snippets from elsewhere, rename the key.

Each language page starts with an animation: the sample script as plain code, with the extension enabled, and with a symbol revealed by the cursor. The animations are rendered from the rules listed on the page (not screen recordings), so what you see is what these rules produce.

## Language examples
* [Coq](Coq)
* [F#](F%23)
* [Haskell](Haskell)
* [Hy](Hy)
* [Latex](Latex)
* [OCaml](OCaml)
* [Python](Python)

## Font-specific examples
* [Fira Code Symbol Regular (for Fira Code and Fira Mono)](Fira-Code-Symbol-Regular)

## Resources
* [Settings](Settings)
* [Mathematical operators and symbols in Unicode](https://en.wikipedia.org/wiki/Mathematical_operators_and_symbols_in_Unicode)

---

Most of these pages were taken over from the wiki of the original project, [siegebell/vsc-prettify-symbols-mode](https://github.com/siegebell/vsc-prettify-symbols-mode/wiki), by Christian J. Bell and its contributors.
