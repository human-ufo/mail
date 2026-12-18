---
name: verify
description: Ejecuta la verificación local de formato, parches Blitz, lints, tests y catálogos de traducción de flectar-mail alineada con quality.yml.
---

# Verificación de `flectar-mail`

## 1. Formato, scripts de soporte y cola de parches Blitz

```bash
export PATH="$HOME/.cargo/bin:$PATH"
cargo fmt --all -- --check
find scripts -type f -name '*.sh' -print0 | xargs -0 -n1 bash -n
bash scripts/blitz-patches.sh verify
```

## 2. Compilación por features, Clippy estricto y suite de tests

- **En entornos headless (sin librerías dev X11):**
  ```bash
  cargo clippy -p flectar-mail-core --all-targets --locked -- -D warnings
  cargo test -p flectar-mail-core --all-targets --locked
  cargo clippy -p flectar-mail-core --all-targets --locked --features local-embeddings -- -D warnings
  cargo test -p flectar-mail-core --lib --locked --features local-embeddings
  ```
- **En estación gráfica / entorno con dependencias nativas instaladas (paridad completa con `quality.yml`):**
  ```bash
  cargo check --workspace --all-targets --locked
  cargo check -p flectar-mail --no-default-features --locked
  cargo check -p flectar-mail --no-default-features --features remote-content,gpu-renderer --locked
  cargo clippy --workspace --all-targets --locked -- -D warnings
  cargo test --workspace --all-targets --locked
  ```

## 3. Catálogo de traducciones y auditoría de dependencias (cuando aplique)

- Si cambiaron cadenas de UI o archivos `.po`:
  ```bash
  bash scripts/check-translations.sh
  msgfmt --check --check-header --check-format -o /tmp/flectar-mail-es.mo lang/es/LC_MESSAGES/flectar-mail.po
  test -z "$(msgattrib --untranslated --no-obsolete lang/es/LC_MESSAGES/flectar-mail.po)"
  test -z "$(msgattrib --only-fuzzy --no-obsolete lang/es/LC_MESSAGES/flectar-mail.po)"
  test -z "$(msgattrib --only-obsolete lang/es/LC_MESSAGES/flectar-mail.po)"
  ```
- Si cambió `Cargo.toml` o `Cargo.lock`: ejecutar `cargo machete --with-metadata` y `cargo audit --file Cargo.lock --deny warnings --ignore RUSTSEC-2025-0141 --ignore RUSTSEC-2024-0436 --ignore RUSTSEC-2026-0206 --ignore RUSTSEC-2026-0192` (verificando no añadir ignores fuera de `.github/workflows/quality.yml`).

## Evidencia requerida

- Reportar los comandos exactos corridos, el resultado de cada crate/feature y confirmar los checks remotos `Format, lint, and test`, `Optional embedding runtime` y `RustSec advisory scan` en el PR antes del merge.
- Si una misma verificación falla 3 veces consecutivas por la misma causa, detenerse y escalar con los intentos realizados y la hipótesis raíz.
