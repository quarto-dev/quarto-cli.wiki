<!-- -*- mode: gfm -*- -->

## Overview

Cross-references make it easier for readers to navigate your document by providing numbered references and hyperlinks to various entities like figures and tables. Every cross-referenceable entity requires a label (unique identifier) and caption (description). For example, this is a cross-referenceable figure:

``` markdown
![Elephant](elephant.png){#fig:elephant}
```

The presence of the caption (`Elephant`) and label (`#fig:elephant`) make this figure referenceable. This enables you to use the following syntax to refer to it elsewhere in the document:

``` markdown
See @fig:elephant for an illustration.
```

Here is what this would look like rendered to HTML:

<img src="images/crossref-figure.png" width="600"/>

Quarto enables you to create cross-references to figures, tables, equations, sections, code listings, theorems, proofs, and more. Cross references can also be applied to dynamic output from knitr and Jupyter. The inline reference text ("fig. 1" in the above example) can also be customized (e.g. "figure 1" rather than the abbreviation).

Quarto's syntax for cross-references is based on [pandoc-crossref](https://github.com/lierdakil/pandoc-crossref) (which is in turn based on this discussion: <https://github.com/jgm/pandoc/issues/813>). In addition, Quarto includes support for referencing raw HTML and LaTeX figures and tables, as well as referencing theorems and proofs.

## Figures

As described above, this is the markdown used to create a cross-referenceable figure and then refer to it:

``` markdown
![Elephant](elephant.png){#fig:elephant}

See @fig:elephant for an illustration.
```

### Subfigures

You may want to create a figure composed of multiple subfigures. To do this, enclose the figures in a div (with it's own caption) and give each figure it's own caption and label. You can then refer to either the entire figure in a reference or a single subfigure:

``` markdown
::: {#fig:elephants layout.ncol=2}

![Surus](surus.png){#fig:surus}

![Hanno](hanno.png){#fig:hanno}

Famous Elephants
:::

See @fig:elephants for examples. In particular, @fig:hanno.
```

Here is what this looks like when rendered as HTML:

<img src="images/crossref-subfigures.png" width="600"/>

Note that we also used a `layout.ncol` attribute to specify a two-column layout. See the article on [[Figures and Layout]] for more details on laying out panels of figures.

### Jupyter

Figures produced by Jupyter and knitr (see section below) can also be cross-referenced.

To reference figure output from a Jupyter code cell, add the `label` attribute to provide an identifier, and the `fig.cap` attribute to provide a caption. For example:

```` python
```python label="#fig:plot" fig.cap="Plot"
import matplotlib.pyplot as plt
plt.plot([1,23,2,4])
plt.show()
```

For example, see @fig:plot.
````

<img src="images/crossref-figure-jupyter.png" width="600"/>

You can also create multiple figures within a Jupyter code cell and reference them as subfigures. To do this use `fig.cap` for the main caption, and `fig.subcap` to provide an array of subcaptions. For example:

```` python
```python label="#fig:plots" fig.cap="Plots" fig.subcap=["Plot 1","Plot 2"] layout.ncol=2
import matplotlib.pyplot as plt
plt.plot([1,23,2,4])
plt.show()

plt.plot([8,65,23,90])
plt.show()
```

See @fig:plots for examples. In particular, @fig:plots-2.
````

<img src="images/crossref-subfigures-jupyter.png" width="600"/>

Note that subfigure reference labels are created automatically based on the main chunk label (e.g. `@fig:plots-1`, `@fig:plots-2`, etc.).

### knitr

To reference figure output from an Rmd code chunk, add a `#fig:` chunk label along with the `fig.cap` attribute:

```` markdown
```{r #fig:plot, fig.cap="Plot"}
plot(cars)
```

For example, see @fig:plot.
````

<img src="images/crossref-figure-r.png" width="600"/>

You can also create multiple figures within a knitr code chunk and reference them as subfigures. To do this use `fig.cap` for the main caption, and `fig.subcap` to provide a vector of subcaptions. For example:

```` markdown
```{r #fig:plots, fig.cap="Plots", fig.subcap=c("Plot 1", "Plot 2"), layout.ncol=2}
plot(cars)
plot(pressure)
```

See @fig:plots for examples. In particular, @fig:plots-2.
```
````

<img src="images/crossref-subfigures-r.png" width="600"/>

Note that subfigure reference labels are created automatically based on the main chunk label (e.g. `@fig:plots-1`, `@fig:plots-2`, etc.).

## Tables

To create a cross-referenceable table, add a caption to the table then include a `#tbl:` label in braces at the end of the caption. For example:

``` markdown
| Col1 | Col2 | Col3 |
|------|------|------|
| A    | B    | C    |
| E    | F    | G    |
| A    | G    | G    |

: My Caption {#tbl:letters}

See @tbl:letters.
```

<img src="images/crossref-table.png" width="216"/>

You may want to create a composition of several sub-tables. To do this, create a div with a main identifier, then apply sub-identifiers within the caption of contained tables. For example:

``` markdown
::: {#tbl:panel layout.ncol=2}
| Col1 | Col2 | Col3 |
|------|------|------|
| A    | B    | C    |
| E    | F    | G    |
| A    | G    | G    |

: First Table {#tbl:first}

| Col1 | Col2 | Col3 |
|------|------|------|
| A    | B    | C    |
| E    | F    | G    |
| A    | G    | G    |

: Second Table {#tbl:second}

Main Caption
:::

See @tbl:panel for details, especially @tbl:second.
```

<img src="images/crossref-subtable.png" width="600"/>

### Jupyter and knitr

You can also cross-reference tables created from code executed via knitr or Jupyter. To do this, add a `tbl.cap` attribute and include `#tbl:` labels within the captions of the sub-tables. For example:

```` markdown
```{r #tbl:tables, tbl.cap="Tables", layout.ncol=2}
library(knitr)
kable(head(cars), caption = "Cars {#tbl:cars}")
kable(head(pressure), caption = "Pressure {#tbl:pressure}")
```
````

<img src="images/crossref-subtable-knitr.png" width="600"/>

## Equations

## Sections

## Code Listings

## Theorems

## References

-   Referencing labels

-   Customizing reference text

-   Multiple references

## Options

-   Chapters

-   Caption/label format

-   Reference format

-   Numbering
