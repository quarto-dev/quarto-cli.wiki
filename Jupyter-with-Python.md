## Getting Started

-   Package requirements (`jupyter_core`, `nbclient`, etc.):

    -   `pip install quarto`

-   Rendering a notebook from the shell

    -   `quarto render document.ipynb`

-   Rendering a notebook from Python

    -   `quarto.render("document.ipynb")`

## Authoring Modes

Discuss considerations around choosing an authoring mode.

### Jupyter Notebook

-   YAML front matter as raw block
-   Controlling execution (basics)

### Jupyter Markdown

-   Specifying the kernel
-   Code chunks
-   Using Jupytext

## Figures and Tables

-   Labeling figures / tables

-   Subcaptions

## Parameters

-   Using papermill parameters
