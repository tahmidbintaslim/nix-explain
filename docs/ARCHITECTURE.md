# Architecture

`nix-explain` reads a Nix error log and prints three things: the line in **your** files where it went wrong, a one-sentence cause, and a fix you can paste.

```
stdin / wrapped command ──► main.rs ──► lib::analyze() ──► Report ──► render() / to_json()
                                           │
                                           ├── trace::strip_ansi / headline / frames
                                           └── rules::diagnose
```

## Modules

| File | Job |
|------|-----|
| `src/main.rs` | Argument parsing (no clap), wrap mode vs pipe mode, exit codes, terminal and JSON output. |
| `src/lib.rs` | `analyze(text, workspace) -> Report`: strips colour, splits frames into yours and internal, removes repeated frames, runs the rules. |
| `src/trace.rs` | Parses Nix 2.34 traces into `Frame { desc, file, line, col, snippet, local }`, and finds the headline (first non-empty `error:` line). |
| `src/rules.rs` | Ordered list of regex rules. The first match wins and returns a `Diagnosis { rule, cause, fix }`. |

## Modes

- **Wrap**: `nix-explain -- nix build`. Runs the command with stdout inherited and stderr captured. Exits with the child's code. Stderr is buffered, so Nix's progress output appears only at the end.
- **Pipe**: `nix build 2>&1 | nix-explain`. Exits 1 when an error is found.
- When there is no error, the input is passed through unchanged.

## Which frames are yours

- A path in `/nix/store` or written as `«…»` is internal and hidden; the count is shown.
- A flake copied to the store appears as `/nix/store/<hash>-source/<rel>`. It counts as yours if `<rel>` exists in the current directory, and is shown as `<rel>`.
- Any other path is yours, shown relative to the current directory when it is inside it.

## Dependencies

`regex` and `serde_json` only. Rust 2021, built by `flake.nix` with `buildRustPackage`.
