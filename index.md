# Rclade

**Automated Deep-Time Phylogenetic Tree Collapsing and Visualization**

[English](https://zengzichao.github.io/Rclade/README.EN.md) \|
[中文](https://zengzichao.github.io/Rclade/README.CN.md)

Rclade provides a single-function pipeline for automated collapsing and
visualization of large phylogenetic trees with geological timescales. It
is designed for **deep-time phylogenomics** and **microbial evolution
studies**, enabling researchers to visualize taxonomic relationships
across geological time scales (Ga/Ma) with automatic clade collapsing
based on GTDB, Silva, or NCBI taxonomy.

## Documentation map

| Document | Contents |
|----|----|
| [English README](https://zengzichao.github.io/Rclade/README.EN.md) | Complete reference: features, installation, CLI, parameters, formats |
| [中文 README](https://zengzichao.github.io/Rclade/README.CN.md) | 完整中文参考：功能、安装、命令行、参数表、输入输出格式 |
| [Online documentation](https://zengzichao.github.io/Rclade/) | pkgdown site: function reference, vignettes, changelog |
| [Documentation index](https://zengzichao.github.io/Rclade/inst/docs/en/index.md) | Bundled English manual: getting started, tutorials, cookbook, FAQ, reference |
| [中文文档总览](https://zengzichao.github.io/Rclade/inst/docs/cn/index.md) | 随包发布的中文使用手册 |
| [Documentation directory guide](https://zengzichao.github.io/Rclade/inst/docs/README.md) | Structure and conventions of `inst/docs/` |
| [Changelog](https://zengzichao.github.io/Rclade/NEWS.md) | Release notes ([English](https://zengzichao.github.io/Rclade/NEWS.EN.md) · [中文](https://zengzichao.github.io/Rclade/NEWS.CN.md)) |
| [Contributing](https://zengzichao.github.io/Rclade/CONTRIBUTING.md) | Development setup, testing, documentation standards |
| [Reproducibility](https://zengzichao.github.io/Rclade/REPRODUCIBILITY.md) | Environment and benchmark reproduction protocol |

The GitHub repository is at <https://github.com/zengzichao/Rclade>.
Report issues at <https://github.com/zengzichao/Rclade/issues>.

## Installation from source

From the fixed GitHub release tag (requires the `remotes` package):

``` r

remotes::install_github("zengzichao/Rclade@v1.1.6")
```

Or from a downloaded release tarball (GitHub Releases / Zenodo archive):

``` r

install.packages("Rclade_1.1.6.tar.gz", repos = NULL, type = "source")
```

## Quick start

``` r

library(Rclade)
data(example_tree)
p <- plot_timetree(example_tree, rank = "phylum", add_timescale = FALSE)
print(p)
```

## Citation

Zeng Z (2026). Rclade: automated taxonomic collapsing and
geological-timescale annotation of time-calibrated phylogenetic trees in
R. bioRxiv. <doi:10.64898/2026.08.27.747462>

## License

MIT + file LICENSE
