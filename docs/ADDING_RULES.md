# Adding a rule

1. Capture a real failing log (prefer real Nix output over hand-written text):
   ```bash
   nix build 2>&1 | tee tests/fixtures/my-case.log
   ```
   Replace your home path with `/home/me/proj` so the fixture is portable.
2. Add a `rule(id, regex, explain)` entry to `RULES` in `src/rules.rs`.
   - Order matters: put specific rules **before** general ones (for example `rust-cargo-hash` before `hash-mismatch`).
   - `explain` returns `(cause, fix)`. The cause is one sentence. The fix is something the user can paste.
3. Add a unit test next to the rule, and a row to `CASES` in `tests/fixtures.rs`: rule id, a substring of the fix, the expected first local frame.
4. Run:
   ```bash
   cargo test && cargo clippy --all-targets && cargo fmt --check
   ```
5. Add the rule to the table in `README.md`.
