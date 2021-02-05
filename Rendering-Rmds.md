<!-- -*- mode: gfm -*- -->

## Overview

-   Quarto uses Rmd as it's native file format for R, and should generally be able to render any existing Rmd document.

-   Use standard [knitr options](https://yihui.org/knitr/) to control chunk execution and output.

-   Quarto uses it's own system of output formats rather than traditional R Markdown formats. So instead of this:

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

    Where `format` is any of the over 40 Pandoc output formats. In addition, you will eventually be able to create custom output formats as [[Quarto Extensions]].

## Enhancements

Beyond the base set of knitr options, Quarto provides a number of enhancements you can use in your Rmd documents:

-   knitr and R options in YAML

-   Code Folding

-   Figures and Layout

-   Cross References

## Rendering from R

### RStudio IDE

In RStudio v1.4 or later, documents that use `format` rather than `output` in their YAML metadata will be rendered with Quarto when **Knit** from the IDE.

### R Package

To install the quarto [R package](https://github.com/quarto-dev/quarto-r):

``` r
remotes::install_github("quarto-dev/quarto-r")
```

To render a document from within R:

``` r
library(quarto)
quarto_render("document.Rmd")
```

### Cache Control

Describe using `cache` and `cache_refresh` options during render.

### Intermediates

-   `keep-md`

-   `keep-tex`

## Figures and Tables

-   Labeling figures / tables

-   Subcaptions
