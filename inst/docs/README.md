# Rclade Documentation

This directory contains the complete bilingual user manual shipped with the
Rclade R package.

| Language | Entry point | Reference index |
|----------|-------------|-----------------|
| English | [en/index.md](en/index.md) | [en/reference/index.md](en/reference/index.md) |
| 中文 | [cn/index.md](cn/index.md) | [cn/reference/index.md](cn/reference/index.md) |

## Structure

Both language trees contain the same pages:

| Page | Purpose |
|------|---------|
| `index.md` | Documentation home and navigation |
| `getting-started.md` | Guided first run |
| `installation.md` | Installation options and verification |
| `core-concepts.md` | Taxonomy formats, MRCA collapsing, timescales, colors, special identifiers |
| `tutorials.md` | End-to-end workflows |
| `cookbook.md` | Copy-paste recipes for common tasks |
| `faq.md` | Frequently asked questions and troubleshooting |
| `reference/index.md` | Function reference grouped by module |
| `reference/*.md` | One page per module |

## Conventions

- Every page starts with a single level-1 heading (`#`).
- Every page ends with a navigation footer linking to the other language and to
  the documentation home.
- The English and Chinese trees mirror each other file-for-file. When a page
  changes, update both languages in the same change.
- Function entries in `reference/` follow the order: summary, **Usage**,
  **Arguments**, **Value**, **Examples**. Internal (non-exported) functions are
  explicitly marked and must be called as `Rclade:::fn()`.
- The generated function manual lives in `man/` (built from roxygen2 comments);
  the module reference here covers all exported functions.
- Documentation belonging to the package repository (READMEs, changelog,
  contribution guide) is linked from the top-level `README.md`.
