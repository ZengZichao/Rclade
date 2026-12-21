# Contributing to Rclade

[English](https://zengzichao.github.io/Rclade/CONTRIBUTING.EN.md) \|
[中文](https://zengzichao.github.io/Rclade/CONTRIBUTING.CN.md)

> **Note:** GitHub repository at <https://github.com/zengzichao/Rclade>.
> Issues and pull requests welcome.

Thank you for your interest in contributing to Rclade!

## Reporting Issues

Please submit issues at <https://github.com/zengzichao/Rclade/issues>.

When reporting a bug, please include: - A minimal reproducible example -
Your R session info
([`sessionInfo()`](https://rdrr.io/r/utils/sessionInfo.html)) - The
expected vs. actual behavior

## Development Setup

``` bash
# Clone the repository
git clone https://github.com/zengzichao/Rclade.git
```

``` r

# Install development dependencies
install.packages(c("devtools", "testthat", "roxygen2", "knitr", "rmarkdown"))

# Install the remaining CRAN runtime dependencies (DESCRIPTION Imports)
install.packages(c("ape", "deeptime", "ggplot2", "rlang", "stringr", "viridisLite"))

# Bioconductor dependencies
tryCatch({
  library(BiocManager)
}, error = function(e) {
  install.packages("BiocManager")
})
BiocManager::install(c("ggtree", "treeio", "tidytree"))

# Load the package in development mode
devtools::load_all(".")

# Run tests
devtools::test()

# Check the package
devtools::check()

# Build documentation
devtools::document()
```

## Code Style

- Follow [Google’s R Style
  Guide](https://google.github.io/styleguide/Rguide.html)
- Use `snake_case` for function names and variables
- Document all exported functions with roxygen2
- Add `@keywords internal` to non-exported functions
- Run `devtools::document()` after modifying roxygen comments to keep
  `man/` in sync

## Pull Requests

1.  Fork the repository
2.  Create a feature branch (`git checkout -b feature/my-feature`)
3.  Make your changes
4.  Add tests for new functionality
5.  Run `devtools::check()` to ensure no regressions
6.  Submit a pull request

## Testing

``` r

# Run all tests
devtools::test()

# Run specific test file
testthat::test_file("tests/testthat/test-taxonomy.R")

# Check test coverage
covr::package_coverage()
```

## Documentation Standards

See [README.md](https://zengzichao.github.io/Rclade/README.md) for the
full documentation map and
[inst/docs/README.md](https://zengzichao.github.io/Rclade/inst/docs/README.md)
for the layout and conventions of the bundled manual. When user-facing
behavior changes, update the corresponding documents:

| Document | Path | When to update |
|----|----|----|
| Language hub and documentation map | `README.md` | Project summary, badges, or documentation map changes |
| Full README | `README.EN.md`, `README.CN.md` | Features, parameter tables, CLI options, or installation change (both languages) |
| Bundled manual | `inst/docs/en/`, `inst/docs/cn/` | Usage, tutorials, FAQ, or function reference changes (both languages) |
| Vignettes | `vignettes/*.Rmd` | Tutorial content changes; rebuild the prebuilt HTML in `inst/doc/` as well |
| Function manual | `man/*.Rd` | Run `devtools::document()` after modifying roxygen comments |
| Changelog | `NEWS.md`, `NEWS.EN.md`, `NEWS.CN.md` | Every user-visible change |
| pkgdown configuration | `_pkgdown.yml` | Adding or regrouping exported functions or articles |
| Subdirectory technical notes | `benchmark_results/README.md`, `evaluation/README.md`, `tests/functional/README.md` | Data files or test coverage change |

Conventions:

- Keep the section structure and file names aligned across the
  English/Chinese README, NEWS, CONTRIBUTING, and `inst/docs/{en,cn}/`.
- Every page under `inst/docs/` starts with a single level-1 heading
  (`#`) and ends with a navigation footer (language switch +
  documentation home).
- Function reference pages are organized by module; each entry follows
  the order: summary, **Usage**, **Arguments**, **Value**, **Examples**.
  Internal functions must be explicitly marked and called as
  `Rclade:::fn()`.
- All relative links must point to files that exist in the repository.

## License

By contributing, you agree that your contributions will be licensed
under the MIT License.
