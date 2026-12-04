# FARM-NOTE — this checkout has no test suite

**This note is obsolete and is kept only because it was true here.** The `tests/` tree was
**not present in this repository** — it had been removed so the project fit an environment's
file-count limit — and on 2026-12-03 this repository was merged into `SYKhayyat/Shall`, where
the suite is. The canonical tree is the one with the tests in it.

What that means for anyone working here:

- **Do not claim the tests pass.** There is no suite to run.
- Verify what you can: `cargo build --all-targets`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo fmt -- --check`.
- Say plainly, in your final message, what you could not verify and why.
- Do not write a new test harness to compensate; keep changes small, reasoned,
  and explained in the commit message.

The upstream repository (with its suite) is `github.com/SYKhayyat/Shall`.
