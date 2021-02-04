<!-- -*- mode: gfm -*- -->

Note that while Quarto uses Rmd as it's native file format for R, it uses it's own system of output formats rather than traditional R Markdown formats.

#### R Package

To install the quarto [R package](https://github.com/quarto-dev/quarto-r):

``` r
remotes::install_github("quarto-dev/quarto-r")
```

To render a document from within R:

``` r
library(quarto)
quarto_render("document.Rmd")
```
