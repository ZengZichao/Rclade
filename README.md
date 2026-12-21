# Rclade

**Automated Deep-Time Phylogenetic Tree Collapsing and Visualization**

[English](README.EN.md) | [中文](README.CN.md)

<!-- badges: start -->
[![R-CMD-check](https://github.com/zengzichao/Rclade/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/zengzichao/Rclade/actions/workflows/R-CMD-check.yaml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.1.6-green.svg)](https://github.com/zengzichao/Rclade/releases)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--6553--970X-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0001-6553-970X)
<!-- badges: end -->

Rclade provides a single-function pipeline for automated collapsing and
visualization of large phylogenetic trees with geological timescales. It is
designed for **deep-time phylogenomics** and **microbial evolution studies**,
enabling researchers to visualize taxonomic relationships across geological
time scales (Ga/Ma) with automatic clade collapsing based on GTDB, Silva, or
NCBI taxonomy.

## Documentation map

| Document | Contents |
|----------|----------|
| [English README](README.EN.md) | Complete reference: features, installation, CLI, parameters, formats |
| [中文 README](README.CN.md) | 完整中文参考：功能、安装、命令行、参数表、输入输出格式 |
| [Online documentation](https://zengzichao.github.io/Rclade/) | pkgdown site: function reference, vignettes, changelog |
| [Documentation index](inst/docs/en/index.md) | Bundled English manual: getting started, tutorials, cookbook, FAQ, reference |
| [中文文档总览](inst/docs/cn/index.md) | 随包发布的中文使用手册 |
| [Documentation directory guide](inst/docs/README.md) | Structure and conventions of `inst/docs/` |
| [Changelog](NEWS.md) | Release notes ([English](NEWS.EN.md) · [中文](NEWS.CN.md)) |
| [Contributing](CONTRIBUTING.md) | Development setup, testing, documentation standards |
| [Reproducibility](REPRODUCIBILITY.md) | Environment and benchmark reproduction protocol |

The GitHub repository is at https://github.com/zengzichao/Rclade.
Report issues at https://github.com/zengzichao/Rclade/issues.

## Installation from source

From the fixed GitHub release tag (requires the `remotes` package):

```r
remotes::install_github("zengzichao/Rclade@v1.1.6")
```

Or from a downloaded release tarball (GitHub Releases / Zenodo archive):

```r
install.packages("Rclade_1.1.6.tar.gz", repos = NULL, type = "source")
```

## Quick start

```r
library(Rclade)
data(example_tree)
p <- plot_timetree(example_tree, rank = "phylum", add_timescale = FALSE)
print(p)
```

## Citation

Zeng Z (2026). Rclade: automated taxonomic collapsing and geological-timescale annotation of time-calibrated phylogenetic trees in R. bioRxiv. doi:10.64898/2026.08.27.747462

## License

MIT + file LICENSE
