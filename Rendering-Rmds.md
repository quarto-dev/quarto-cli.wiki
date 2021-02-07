<!-- -*- mode: gfm -*- -->

## Overview

For R users, Quarto is designed to be highly compatible with existing [R Markdown](https://rmarkdown.rstudio.com/) documents:

-   Quarto uses Rmd as it's native file format for R, and should generally be able to render any existing Rmd document without changes.

-   Quarto uses standard [knitr options](https://yihui.org/knitr/) to control chunk execution and output.

Quarto also introduces a number of [enhancements](#enhancements) for Rmd files that are described below.

An important point of divergence is that Quarto uses it's own system of output formats rather than traditional R Markdown formats. So instead of this:

``` yaml
---
output: 
  html_document:
    toc: true
---
```

You write this:

``` yaml
---
format:
  html:
    toc: true
---
```

Where `format` is any of the over 40 Pandoc output formats. In addition, you will eventually be able to create custom output formats as [[Quarto Extensions]]. A new system of standard and custom formats is used in Quarto so that formats can be entirely language agnostic.

## Rendering from R

#### RStudio IDE

In RStudio v1.4 or later, documents that use `format` rather than `output` in their YAML metadata will be rendered with Quarto when executing the **Knit** command from the IDE.

#### R Console

You can render from the R console using the **quarto** R package. To install the R package:

``` r
remotes::install_github("quarto-dev/quarto-r")
```

Then, to render a document:

``` r
library(quarto)
quarto_render("document.Rmd")
```

#### Intermediates

You can control whether to keep intermediate `.md` and/or `.tex` files using the `keep-md` and `keep-tex` options:

``` yaml
---
format:
  pdf:
    toc: true
    keep-md: true
    keep-tex: true
---
```

## Enhancements

Beyond the base set of knitr options, Quarto provides a number of enhancements you can use in your Rmd documents.

### Options in YAML

In R Markdown documents the setup chunk is often used to set document-wide knitr and/or R options. This works perfectly well, but does have the disadvantage of being somewhat awkward to share across all documents within a project.

In Quarto documents, you can provide these options in YAML. For example:

``` yaml
knitr:
  opts_chunk:
    fig.width: 6
    fig.height: 4
r-options:
  width: 70
  digits: 5
```

Note that these options can also be provided on a per-format basis.

### Code Folding

For HTML output, Quarto enables you to specify that code is included in the document but hidden by default using the `<details>` tag. For example:

<img src="images/code-fold.png" width="498"/>

To specify that all chunks within a document should use code folding, use the `fold-code` option:

``` yaml
---
format:
  html:
    fold-code: true
---
```

You can also set code folding on a per-chunk basis with the `fold` attribute:

```` r
```{r fold=TRUE}
summary(cars)
```
````

Pass a string for `fold` to use a custom caption for the `<details>` tag:

```` r
```{r fold="View the code"}
summary(cars)
```
````

### Cache Control

You can use standard [knitr cache attributes](https://bookdown.org/yihui/rmarkdown-cookbook/cache.html) to cache time consuming code chunks. In addition, you can use `quarto` command line options (or their equivalent arguments to the `quarto_render` function) to control caching behavior without changing the document's code.

Use these command line options to force the use of caching on all chunks, disable the use of caching on all chunks, or to force a refresh of the cache even if it has not been invalidated:

``` bash
$ quarto render document.Rmd --cache 
$ quarto render document.Rmd --no-cache 
$ quarto render document.Rmd --cache-refresh 
```

Or from R using the **quarto** package:

``` r
library(quarto)
quarto_render("document.Rmd", cache = TRUE)
quarto_render("document.Rmd", cache = FALSE)
quarto_render("document.Rmd", cache_refresh = TRUE)
```

You can also specify these options within a document's YAML metadata (the main advantage of this over the knitr setup chunk is that could specify caching for an [entire project](https://github.com/quarto-dev/quarto-cli/wiki/Quarto-Projects) in one place). For example:

``` yaml
---
project:
  name: myproject
cache: true
```

### Figures and Layout

Quarto includes a number of enhancements to figure handling, including a comprehensive system for laying out multi-row/column figure panels. See the articles on [[Figures and Layout]] for additional details.

### Cross References

Quarto has a built-in system for cross-references to figure, tables, equations, sections, theorems, etc. See the article on [[Cross References]] for additional details.
