# 为 Rclade 做贡献

[English](https://zengzichao.github.io/Rclade/CONTRIBUTING.EN.md) \|
[中文](https://zengzichao.github.io/Rclade/CONTRIBUTING.CN.md)

> **说明：** GitHub 仓库位于
> [https://github.com/zengzichao/Rclade，欢迎提交](https://github.com/zengzichao/Rclade%EF%BC%8C%E6%AC%A2%E8%BF%8E%E6%8F%90%E4%BA%A4)
> Issue 和 Pull Request。

感谢您有兴趣参与 Rclade 的开发！

## 报告问题

请在 <https://github.com/zengzichao/Rclade/issues> 提交 Issue。

报告 bug 时，请包含： - 最小可复现示例 - 您的 R
会话信息（[`sessionInfo()`](https://rdrr.io/r/utils/sessionInfo.html)） -
预期行为与实际行为

## 开发环境设置

``` bash
# 克隆仓库
git clone https://github.com/zengzichao/Rclade.git
```

``` r

# 安装开发依赖
install.packages(c("devtools", "testthat", "roxygen2", "knitr", "rmarkdown"))

# 安装其余运行时依赖（DESCRIPTION 的 Imports 字段）
install.packages(c("ape", "deeptime", "ggplot2", "rlang", "stringr", "viridisLite"))

# Bioconductor 依赖
tryCatch({
  library(BiocManager)
}, error = function(e) {
  install.packages("BiocManager")
})
BiocManager::install(c("ggtree", "treeio", "tidytree"))

# 以开发模式加载包
devtools::load_all(".")

# 运行测试
devtools::test()

# 检查包
devtools::check()

# 构建文档
devtools::document()
```

## 代码风格

- 遵循 [Google R Style
  Guide](https://google.github.io/styleguide/Rguide.html)
- 函数名和变量名使用 `snake_case`
- 所有导出函数都必须使用 roxygen2 编写文档
- 非导出函数添加 `@keywords internal`
- 修改 roxygen 注释后，运行 `devtools::document()` 以保持 `man/` 同步

## Pull Request 流程

1.  Fork 仓库
2.  创建功能分支（`git checkout -b feature/my-feature`）
3.  进行修改
4.  为新功能添加测试
5.  运行 `devtools::check()` 确保没有回归
6.  提交 Pull Request

## 测试

``` r

# 运行所有测试
devtools::test()

# 运行单个测试文件
testthat::test_file("tests/testthat/test-taxonomy.R")

# 检查测试覆盖率
covr::package_coverage()
```

## 文档规范

文档体系的完整地图见
[README.md](https://zengzichao.github.io/Rclade/README.md)，随包手册的目录结构与编写约定见
[inst/docs/README.md](https://zengzichao.github.io/Rclade/inst/docs/README.md)。修改用户可见行为时，请同步更新对应文档：

| 文档 | 路径 | 更新时机 |
|----|----|----|
| 语言入口与文档地图 | `README.md` | 项目简介、徽章、文档地图变化时 |
| 完整 README | `README.EN.md`、`README.CN.md` | 功能、参数表、CLI 选项、安装方式变化时（中英文同步） |
| 随包手册 | `inst/docs/en/`、`inst/docs/cn/` | 用法、教程、FAQ、函数参考变化时（中英文同步） |
| Vignette | `vignettes/*.Rmd` | 教程内容变化时；同时重建 `inst/doc/` 中的预构建 HTML |
| 函数手册 | `man/*.Rd` | 修改 roxygen 注释后运行 `devtools::document()` |
| 更新日志 | `NEWS.md`、`NEWS.EN.md`、`NEWS.CN.md` | 每个对外可见变更 |
| 在线文档配置 | `_pkgdown.yml` | 新增或调整导出函数分组、文章时 |
| 子目录技术说明 | `benchmark_results/README.md`、`evaluation/README.md`、`tests/functional/README.md` | 数据文件或测试覆盖变化时 |

编写约定：

- 中英文 README、NEWS、CONTRIBUTING 与 `inst/docs/{en,cn}/`
  的章节结构和文件名保持一致。
- `inst/docs/`
  每个页面以一级标题（`#`）开头，页尾保留统一导航页脚（语言切换 +
  文档首页）。
- 函数参考按模块组织；每个条目依次包含说明、**用法**、**参数**、**返回值**、**示例**。内部函数须明确标注并以
  `Rclade:::fn()` 形式调用。
- 所有相对链接必须指向仓库内实际存在的文件。

## 许可证

提交贡献即表示您同意您的贡献将在 MIT 许可证下授权。
