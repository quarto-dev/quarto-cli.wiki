<!-- -*- mode: gfm -*- -->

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
