# Review instructions

## What Important means here

- Unsafe memory/concurrency patterns, broken capability boundaries (`--no-default-features` vs opt-in `remote-content`, `gpu-renderer`, `local-embeddings`), or remote-content privacy leaks (unsolicited network fetches, tracking pixels, external fonts/scripts).
- Compiler or linter regressions (`cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets --locked -- -D warnings`), broken Blitz patch queue (`scripts/blitz-patches.sh verify`), unused direct dependencies (`cargo machete`), or new unreviewed RustSec advisories (`cargo audit`).
- Incomplete localization catalogs (`lang/es/LC_MESSAGES/flectar-mail.po` containing untranslated, fuzzy, or obsolete messages) or leaked IMAP/SMTP/OAuth credentials in logs, tests, or error traces.
- Weakened, deleted, or skipped tests (Goodhart's Curse).
- Style preferences beyond `rustfmt`/`clippy` are `LOW` / Nit at most.

## Always check

- Workspace builds and passes lints across all feature combinations enforced in `.github/workflows/quality.yml`: default workspace targets, `-p flectar-mail --no-default-features`, `-p flectar-mail --no-default-features --features remote-content,gpu-renderer`, and `-p flectar-mail-core --features local-embeddings`.
- Changes touching UI strings update and validate `lang/es/LC_MESSAGES/flectar-mail.po` (`scripts/check-translations.sh` + `msgfmt --check` + zero untranslated/fuzzy/obsolete entries).
- Changes touching `crates/blitz-*` or vendor patches keep `bash scripts/blitz-patches.sh verify` clean and reproducible.
- Support scripts (`scripts/*.sh`, `scripts/*.py`) and structured assets (`**/*.json`, `**/*.xml`) remain syntactically valid.

## Keep it quiet

- Report at most 5 Nits.
- Skip `Cargo.lock` churn unless dependencies or security advisories changed.
- Every behavior claim must cite `file:line` and concrete evidence.
