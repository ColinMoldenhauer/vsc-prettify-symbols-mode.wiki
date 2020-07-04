```json
"prettifySymbolsMode.substitutions": [{
    "language": "python",
    "substitutions": [
        { "ugly": "\\*\\*2", "pretty": "²", "post": "\\b" },
        { "ugly": "\\*\\*3", "pretty": "³", "post": "\\b" },
        { "ugly": "not in", "pretty": "∉", "pre": "\\b", "post": "\\b" },
        { "ugly": "in", "pretty": "∈", "pre": "\\b", "post": "\\b" },
        { "ugly": "for", "pretty": "∀", "pre": "\\b", "post": "\\b" },
        { "ugly": ">=", "pretty": "≥", "pre": "[^=\\-<>]|^", "post": "[^=\\-<>]|$" },
        { "ugly": "<=", "pretty": "≤", "pre": "[^=\\-<>]|^", "post": "[^=\\-<>]|$" },
        { "ugly": "=", "pretty": "←", "pre": "[^<>=!]|^", "post": "[^<>=]|$" },
        { "ugly": "lambda", "pretty": "λ", "pre": "\\b", "post": "\\b" },
        { "ugly": "True", "pretty": "⊤", "pre": "\\b", "post": "\\b" },
        { "ugly": "False", "pretty": "⊥", "pre": "\\b", "post": "\\b" },
        { "ugly": "math.sqrt", "pretty": "√", "pre": "\\b", "post": "\\(" },
        { "ugly": "sum", "pretty": "∑", "pre": "\\b", "post": "\\(" }
    ]
}]

```