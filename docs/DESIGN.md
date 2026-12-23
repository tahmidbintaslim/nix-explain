# Output design system

The terminal output uses ANSI SGR codes only, so it follows the user's terminal theme. Colour is used only when stdout is a terminal; `--json` and piped output are plain. The Figma file mirrors these tokens: [nix-explain — Design System](https://www.figma.com/design/ErKVuTAR1KEP1DsijMJwQF) (variables, text styles, output components, example screens).

## Colour tokens

| Token | ANSI code | Used for | Reference hex (Figma) |
|-------|-----------|----------|-----------------------|
| `error` | `1;31` bold red | Headline (`error: …`) | `#F14C4C` |
| `location` | `1;36` bold cyan | `→ file:line:col` | `#29B8DB` |
| `muted` | `2` dim | Frame description, hidden-frame note | `#8B949E` |
| `cause` | `1;33` bold yellow | `Cause:` label | `#E5C07B` |
| `fix` | `1;32` bold green | `Fix:` label | `#23D18B` |
| `text` | default | Snippets, cause text, fix text | `#E6EDF3` |
| `surface` | terminal background | — | `#0D1117` |

## Type

One monospace face (the user's terminal font). Reference: JetBrains Mono 14/20 in Figma. Weight comes only from ANSI bold.

## Layout

```
error: <message>                      ← error

  → <file>:<line>:<col> <description> ← location + muted, indent 2
    <snippet line>                    ← text, indent 4

  N internal nixpkgs/store frame(s) hidden — use --raw to see everything   ← muted

Cause: <one sentence>                 ← cause label + text
Fix:                                  ← fix label
  <paste-ready fix>                   ← text, indent 2
```

- One blank line between blocks. Indents are 2 and 4 spaces.
- Glyph: `→` marks a location in your files. No other symbols or emoji.
- When no frame is local: `(no frame points into your files)`.
- When no rule matches: `No known rule matched. Please open an issue with this log so a rule can be added.`
