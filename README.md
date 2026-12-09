
# <p align="center">Athena Extension</p>

Syntax highlighting for Athena DSL (`.ath`) files in Zed, through [tree-sitter-athena](https://github.com/Jeck0v/tree-sitter-athena). Also ships an optional "Athena DSL" theme.

## Local install

Zed → `zed: install dev extension` → pick this folder.

`languages/athena/highlights.scm` is a copy of `tree-sitter-athena/queries/highlights.scm`: change both together, and bump `rev` in `extension.toml` when the grammar changes.
