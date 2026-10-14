![Python example: plain code, extension enabled, clicking a symbol reveals the original](https://raw.githubusercontent.com/wiki/ColinMoldenhauer/vsc-prettify-symbols-mode/images/python.gif)

```json
"prettifySymbols.substitutions": [{
    "language": "python",
    "substitutions": [
        { "ugly": "and", "pretty": "∧", "pre": "\\s|^", "post": "\\s|$" },
        { "ugly": "or", "pretty": "∨", "pre": "\\s|^", "post": "\\s|$" },
        { "ugly": "\\s?\\*\\*\\s?2", "pretty": "²", "post": "\\b" },
        { "ugly": "\\s?\\*\\*\\s?3", "pretty": "³", "post": "\\b" },
        { "ugly": "\\*", "pretty": "·", "pre": "[^\\*]|^", "post": "\\s|$" },
        { "ugly": ">=", "pretty": "≥", "pre": "[^=\\-<>]|^", "post": "[^=\\-<>]|$" },
        { "ugly": "<=", "pretty": "≤", "pre": "[^=\\-<>]|^", "post": "[^=\\-<>]|$" },
        { "ugly": "=", "pretty": "≔", "pre": "[^<>=!]|^", "post": "[^<>=]|$" },
        { "ugly": "==", "pretty": "=", "pre": "[^<>=!]|^", "post": "[^<>=]|$" },
        { "ugly": "!=", "pretty": "≠", "pre": "[^<>=!]|^", "post": "[^<>=]|$" },
        { "ugly": "lambda", "pretty": "λ", "pre": "\\b", "post": "\\b" },
        { "ugly": "True", "pretty": "⊤", "pre": "\\b", "post": "\\b" },
        { "ugly": "False", "pretty": "⊥", "pre": "\\b", "post": "\\b" },
        { "ugly": "math.sqrt", "pretty": "√", "pre": "\\b", "post": "\\(" },
        { "ugly": "sum", "pretty": "∑", "pre": "\\b", "post": "\\(" }
    ]
}]
```