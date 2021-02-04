<!-- -*- mode: gfm -*- -->

# Quarto

Quarto is an academic, scientific, and technical publishing system built on [Pandoc](https://pandoc.org).

In addition to the core capabilities of Pandoc, Quarto includes:

1.  Support for embedding output from Julia, Python, and R via integration with [Jupyter](https://jupyter.org/) and [knitr](https://yihui.org/knitr/) .
2.  A project system for rendering groups of documents at once.
3.  Flexible ways to specify rendering options, including project-wide options and per-format options.
4.  Cross references for figures, tables, equations, sections, listings, proofs, and more.
5.  Sophisticated layout for panels of figures, tables, and other content.
6.  Automatic installation of required LaTeX packages when rendering PDF output.

The overall design of Quarto is influenced heavily by [R Markdown](https://rmarkdown.rstudio.com/), however unlike R Markdown the architecture is language agnostic. In it's current iteration, Quarto can render plain markdown, Rmd documents, and Jupyter Notebooks.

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

See [[Basic Usage]] to learn the core mechanics of rendering markdown from the command line as well as how to specify different document formats.

The article on [[Document Formats]] explains how to specify multiple output formats and their options using YAML metadata.

If you are using Quarto with Julia or Python, read the [[Using with Jupyter]] article to learn how to render Jupyter Notebooks with Quarto.

If you are using Quarto with R, read the [[Using with knitr]] article to learn how to render Rmd documents. Note that while Quarto uses Rmd as it's native file format for R, it uses it's own system of output formats rather than traditional R Markdown formats.

Advanced features of Quarto are covered in these articles:

-   [[Quarto Projects]] describes how to share YAML metadata options across documents and render all of the documents in directory with a single command.

-   [[Cross References]] describes how to create numbered references to figures, tables, equations, sections, listings, etc.

-   [[Figure and Table Layout]] documents Quarto's layout primitives for creating sophisticated figure panels, side-by-side tables, etc.

-   [[PDFs and LaTeX]] explains automatic TeX package installation as well as how to install and use [TinyTeX](https://yihui.org/tinytex/) (a TeX distribution based on [TexLive](https://tug.org/texlive/)).
