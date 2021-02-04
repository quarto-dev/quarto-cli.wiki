<!-- -*- mode: gfm -*- -->

# Quarto

Quarto is an academic, scientific, and technical publishing system built on [Pandoc](https://pandoc.org).

In addition to the core capabilities of Pandoc, Quarto includes:

1.  Support for embedding output from Python, Julia, and R via integration with [Jupyter](https://jupyter.org/) and [knitr](https://yihui.org/knitr/) .
2.  A project system for rendering groups of documents at once.
3.  Flexible ways to specify rendering options, including project-wide options and per-format options.
4.  Cross references for figures, tables, equations, sections, listings, proofs, and more.
5.  Sophisticated layout for panels of figures, tables, and other content.
6.  Automatic installation of required LaTeX packages when rendering PDF output.

The overall design of Quarto is influenced heavily by [R Markdown](https://rmarkdown.rstudio.com/), however unlike R Markdown the architecture is language agnostic. In it's current iteration, Quarto can render plain markdown, Rmd documents, Jupyter Notebooks, and Jupyter Markdown.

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

-   [[Basic Usage]] covers the core mechanics of rendering markdown from the command line as well as how to specify different document formats.

-   [[Document Formats]] explains how to specify output formats and their options using YAML metadata.

-   [[Cross References]] describes how to create numbered references to figures, tables, equations, sections, listings, etc.

-   [[Figure and Table Layout]] outlines Quarto's layout primitives (e.g. for creating figure panels, side-by-side tables, etc.).

-   [[PDFs and LaTeX]] explains how to install and use [TinyTeX](https://yihui.org/tinytex/) (a TeX distribution based on [TexLive](https://tug.org/texlive/)).

-   [[Quarto Projects]] describes how to share YAML metadata across multiple documents, and render a group of documents with a single command.

-   [[Using with Jupyter]] covers rendering Jupyter Notebooks and Jupyter Markdown with Quarto.

-   [[Using with knitr]] covers rendering Rmd documents with Quarto.
