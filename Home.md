<!-- -*- mode: gfm -*- -->

# Quarto

Quarto is an academic, scientific, and technical publishing system built on [Pandoc](https://pandoc.org).

In addition to the core capabilities of Pandoc, Quarto includes:

1.  Support for embedding output from R and Python via integration with [knitr](https://yihui.org/knitr/) and [Jupyter](https://jupyter.org/).
2.  A project system for rendering groups of documents at once.
3.  Flexible ways to specify rendering options, including project-wide options and per-format options.
4.  Cross references for figures, tables, equations, sections, listings, proofs, and more.
5.  Sophisticated layout for panels of figures, tables, and other content.
6.  Automatic installation of required LaTeX packages when rendering PDF output.

The overall design of Quarto is influenced heavily by [R Markdown](https://rmarkdown.rstudio.com/), however unlike R Markdown the architecture is language and compute engine agnostic. In it's current iteration, Quarto can render plain markdown, R Markdown, Jupyter Notebooks, and Jupyter Markdown.

Quarto is currently in alpha development, so not generally recommended for everyday use!

## Installation

You can install an alpha-build of the Quarto CLI (command-line interface) from here:

<https://github.com/quarto-dev/quarto-cli/releases/tag/v0.1.35>

You can verify that Quarto has been installed correctly with:

``` bash
$ quarto help
```

To install the development version of the Quarto CLI, git clone this repo then run the configure script for your platform (`configure-linux.sh`, `configure-macos.sh`, or `configure-window.cmd`). For example:

``` bash
$ git clone https://github.com/quarto-dev/quarto-cli
$ cd quarto-cli
$ ./configure-macos.sh
```

## Getting Started

See the following articles to learn more about how to use Quarto:

-   [[Basic Usage]]

-   [[Cross References]]
