![Coq example: plain code, extension enabled, clicking a symbol reveals the original](https://raw.githubusercontent.com/wiki/ColinMoldenhauer/vsc-prettify-symbols-mode/images/coq.gif)

Language setting:
```json
"language": ["coq", {"pattern": "**/*.v"}],
```

Basic substitutions:
```json
{ "ugly": "forall",      "pretty": "∀", "pre": "\\b", "post": "\\b" },
{ "ugly": "exists",      "pretty": "∃", "pre": "\\b", "post": "\\b" },
{ "ugly": "fun",         "pretty": "λ", "pre": "\\b", "post": "\\b" },
{ "ugly": "=>",          "pretty": "⇒", },
{ "ugly": ":=",          "pretty": "≜", },
```

Logical:
```json
{ "ugly": "False",       "pretty": "⊥", "pre": "\\b", "post": "\\b" },
{ "ugly": "True",        "pretty": "⊤", "pre": "\\b", "post": "\\b" },
{ "ugly": "/\\\\",       "pretty": "∧", },
{ "ugly": "\\\\/",       "pretty": "∨", },
{ "ugly": "<->",         "pretty": "⟷", },
{ "ugly": "->",          "pretty": "⟶", },
```

Top level:
```json
{ "ugly": "Defined[.]",  "pretty": "□", "pre": "\\b", "post": "(?:$|\\s)" },
{ "ugly": "Admitted[.]", "pretty": "😱","pre": "\\b", "post": "(?:$|\\s)" },
{ "ugly": "Proof[.]",    "pretty": "∵", "pre": "\\b", "post": "(?:$|\\s)" },
{ "ugly": "Qed[.]",      "pretty": "∎", "pre": "\\b", "post": "(?:$|\\s)" },
```