<!-- -*- mode: gfm -*- -->

A markdown file is denoted as Jupyter markdown via the inclusion of a `jupyter` entry in YAML front matter indicating the Jupyter kernel or Jupytext configuration for the document (e.g. `jupyter: python3`).

#### Python Package

To install the quarto [Python package](https://pypi.org/project/quarto/):

``` bash
$ pip install quarto
```

To render a document from within Python:

``` python
import quarto
quarto.render("document.ipynb")
```

### 
