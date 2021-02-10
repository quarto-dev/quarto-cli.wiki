<!-- -*- mode: gfm -*- -->

## Overview

Cross-references make it easier for readers to navigate your document by providing numbered references and hyperlinks to various entities like figures and tables.

Every cross-referenceable entity requires a label (unique identifier) and caption (description). For example, this is a cross-referenceable figure:

``` markdown
![Elephant](elephant.png){#fig:elephant}
```

The presence of the caption (`"Elephant")` and the label (`#fig:elephant`), make this figure referenceable. This means that you can use the following syntax to refer to it elsewhere in the document:

``` markdown
See @fig:elephant for an illustration.
```

Here is what this would look like rendered to HTML:

<img src="images/crossref-figure.png" width="600"/>

Quarto enables you to create cross-references to figures, tables, equations, sections, code listings, theorems, proofs, and more. Cross references can also be applied to dynamic output from knitr and Jupyter.

Quarto's syntax for cross-references is based on [pandoc-crossref](https://github.com/lierdakil/pandoc-crossref) (which is in turn based on this discussion: <https://github.com/jgm/pandoc/issues/813>). In addition, Quarto includes support for referencing raw HTML and LaTeX figures and tables, as well as referencing theorems and proofs.

### Labels and Captions

-   Figures

    -   Subfigures

-   Tables

    -   Subtables

-   Equations

-   Sections

-   Listings

-   Theorems

### References

-   Referencing labels

-   Customizing reference text

-   Multiple references

### Options

-   Chapters

-   Caption/label format

-   Reference format

-   Numbering
