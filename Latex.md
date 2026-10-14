![Latex example: plain code, extension enabled, clicking a symbol reveals the original](https://raw.githubusercontent.com/wiki/ColinMoldenhauer/vsc-prettify-symbols-mode/images/latex.gif)

Language setting:
```json
"language": ["latex",  {"pattern": "**/*.{tex}"}],
```
Basic math symbols :
```json
{ "ugly": "\\\\forall",             "pretty": "∀" },
{ "ugly": "\\\\exists",             "pretty": "∃" },
{ "ugly": "\\\\nexists",            "pretty": "∄" },
{ "ugly": "\\\\nexi",               "pretty": "∄" },
{ "ugly": "\\\\leq",                "pretty": "≤" },
{ "ugly": "\\\\geq",                "pretty": "≥" },
{ "ugly": "\\\\in",                 "pretty": "∈", "post": "(?![a-zA-Z])" },
{ "ugly": "\\\\subseteq",           "pretty": "⊆" },
{ "ugly": "\\\\subset",             "pretty": "⊂" },
{ "ugly": "\\\\supseteq",           "pretty": "⊇" },
{ "ugly": "\\\\supset",             "pretty": "⊃" },
{ "ugly": "\\\\cup",                "pretty": "∪" },
{ "ugly": "\\\\cap",                "pretty": "∩" },
{ "ugly": "\\\\times",              "pretty": "×" },
{ "ugly": "\\\\infty",              "pretty": "∞" },
{ "ugly": "\\\\bot",                "pretty": "⊥"  },
{ "ugly": "\\\\top",                "pretty": "⊤" },
{ "ugly": "\\\\land",               "pretty": "∧" },
{ "ugly": "\\\\lor",                "pretty": "∨" },

```

Arrows :
```json                
{ "ugly": "\\\\leftarrow",          "pretty": "←" },
{ "ugly": "\\\\longleftarrow",      "pretty": "⟵" },
{ "ugly": "\\\\Leftarrow",          "pretty": "⇐" },
{ "ugly": "\\\\Longleftarrow",      "pretty": "⟸" },
{ "ugly": "\\\\rightarrow",         "pretty": "→" },
{ "ugly": "\\\\longrightarrow",     "pretty": "⟶" },
{ "ugly": "\\\\Rightarrow",         "pretty": "⇒" },
{ "ugly": "\\\\Longrightarrow",     "pretty": "⟹" },
{ "ugly": "\\\\iff",                "pretty": "⇔" },
{ "ugly": "\\\\leftrightarrow",     "pretty": "↔" },
{ "ugly": "\\\\uparrow",            "pretty": "↑" },
{ "ugly": "\\\\downarrow",          "pretty": "↓" },
{ "ugly": "\\\\Uparrow",            "pretty": "⇑" },
{ "ugly": "\\\\Downarrow",          "pretty": "⇓" },
```

Greek letters :
```json
{ "ugly": "\\\\alpha",              "pretty": "α" },
{ "ugly": "\\\\beta",               "pretty": "β" },
{ "ugly": "\\\\gamma",              "pretty": "γ" },
{ "ugly": "\\\\delta",              "pretty": "δ" },
{ "ugly": "\\\\Delta",              "pretty": "Δ" },
{ "ugly": "\\\\eta",                "pretty": "η" },
{ "ugly": "\\\\varepsilon",         "pretty": "ε" },
{ "ugly": "\\\\rho",                "pretty": "ρ" },
{ "ugly": "\\\\sigma",              "pretty": "σ" },
{ "ugly": "\\\\Sigma",              "pretty": "Σ" },
{ "ugly": "\\\\sum",                "pretty": "Σ" },
{ "ugly": "\\\\theta",              "pretty": "θ" },
{ "ugly": "\\\\Theta",              "pretty": "Θ" },
{ "ugly": "\\\\phi",                "pretty": "φ" },
{ "ugly": "\\\\varphi",             "pretty": "ϕ" },
{ "ugly": "\\\\Phi",                "pretty": "Φ" },
{ "ugly": "\\\\lambda",             "pretty": "λ" },
{ "ugly": "\\\\mu",                 "pretty": "μ" },
{ "ugly": "\\\\psi",                "pretty": "ψ" },
{ "ugly": "\\\\pi",                 "pretty": "π" },
{ "ugly": "\\\\Pi",                 "pretty": "Π" },
{ "ugly": "\\\\omega",              "pretty": "ω" },
{ "ugly": "\\\\Omega",              "pretty": "Ω" },
```

Mathbb : 
```json
{ "ugly": "\\\\mathbb{A}",          "pretty": "𝔸" },
{ "ugly": "\\\\mathbb{B}",          "pretty": "𝔹" },
{ "ugly": "\\\\mathbb{C}",          "pretty": "ℂ" },
{ "ugly": "\\\\mathbb{D}",          "pretty": "ⅅ" },
{ "ugly": "\\\\mathbb{E}",          "pretty": "𝔼" },
{ "ugly": "\\\\mathbb{F}",          "pretty": "𝔽" },
{ "ugly": "\\\\mathbb{G}",          "pretty": "𝔾" },
{ "ugly": "\\\\mathbb{H}",          "pretty": "ℍ"  },
{ "ugly": "\\\\mathbb{I}",          "pretty": "𝕀" },
{ "ugly": "\\\\mathbb{J}",          "pretty": "𝕁" },
{ "ugly": "\\\\mathbb{K}",          "pretty": "𝕂" },
{ "ugly": "\\\\mathbb{L}",          "pretty": "𝕃" },
{ "ugly": "\\\\mathbb{M}",          "pretty": "𝕄" },
{ "ugly": "\\\\mathbb{N}",          "pretty": "ℕ" },
{ "ugly": "\\\\mathbb{O}",          "pretty": "𝕆" },
{ "ugly": "\\\\mathbb{P}",          "pretty": "ℙ" },
{ "ugly": "\\\\mathbb{Q}",          "pretty": "ℚ" },
{ "ugly": "\\\\mathbb{R}",          "pretty": "ℝ" },
{ "ugly": "\\\\mathbb{S}",          "pretty": "𝕊" },
{ "ugly": "\\\\mathbb{T}",          "pretty": "𝕋" },
{ "ugly": "\\\\mathbb{U}",          "pretty": "𝕌" },
{ "ugly": "\\\\mathbb{V}",          "pretty": "𝕍" },
{ "ugly": "\\\\mathbb{W}",          "pretty": "𝕎" },
{ "ugly": "\\\\mathbb{X}",          "pretty": "𝕏" },
{ "ugly": "\\\\mathbb{Y}",          "pretty": "𝕐" },
{ "ugly": "\\\\mathbb{Z}",          "pretty": "ℤ" },               
```