<!-- -*- mode: gfm -*- -->

## Overview

This article describes how to specify options that control a wide variety of rendering behaviors, including:

1.  Whether code is hidden, shown, or folded.
2.  How to treat warnings and errors in output.
3.  Specifying the size, alignment, and captions for figures.
4.  Declaring render-time notebook parameters
5.  Whether intermediate files (e.g. .md, .tex, and .ipynb) are preserved.

Most options can be specified at the document level or the cell level. You'll edit these options differently depending on whether you are using the standard Jupyter Notebook UI or Jupyter Markdown.

## Output

### Hiding and Showing Content

There are a number of tags available that control the display of cells in rendered documents:

| Options                         | Description                              |
|---------------------------------|------------------------------------------|
| `show-code` `hide-code`         | Show or hide cell code                   |
| `show-output` `hide-output`     | Show or hide cell output                 |
| `show-warnings` `hide-warnings` | Show or hide warnings / stderr           |
| `hide-cell`                     | Hide cell entirely (all code and output) |

These can all be set on document or per-cell level. For example, to hide all code and warnings at a document level:

``` yaml
---
title: "My document"
hide-code: true
hide-warnings: true
jupyter: python3"
---
```

To hide code and warnings for an individual cell:

```` python
```python tags=["hide-code", "hide-warnings"]
import pandas as pd
d = {'one' : [1., 2., 3., 4.],
     'two' : [4., 3., 2., 1.]}
df = pd.DataFrame(d)
df
```
````

### Code Folding

For HTML output, Quarto enables you to specify that code is included in the document but hidden by default using the `<details>` tag. For example:

<img src="images/code-fold-jupyter.png" width="501"/>

To specify that all cells within a document should use code folding, use the `fold-code` option:

``` yaml
---
title: "My Document"
format:
  html:
    fold-code: true
jupyter: python3
---
```

You can also set code folding on a per-cell basis with the `fold` attribute:

```` python
```python fold=true
import pandas as pd
d = {'one' : [1., 2., 3., 4.],
     'two' : [4., 3., 2., 1.]}
df = pd.DataFrame(d)
df
```
````

Pass a string for `fold` to use a custom caption for the `<details>` tag:

```` python
```python fold="View the code" 
1 + 1
```
````

### Allowing Errors

By default, rendering terminates when a runtime error is encountered while executing a cell. In some cases however you want to actually display errors and continue (e.g. if you are writing a tutorial and want to show errors explicitly). Use the `allow-errors` option to continue execution after errors (and print the error message in the output):

``` yaml
---
title: "My Document"
allow-errors: true
jupyter: python3
---
```

You can also use the `"allow-errors"` tag to do this on a per-cell basis:

```` python
```python tags=["allow-errors"]
1 / 0
```
````

## Figures and Tables

-   Figure sizes and formats

-   Figure alignment

-   Captions and sub-captions

## Execution

-   Preventing execution

-   Cacheing

-   Kernel lifetimes

## Parameters

-   Papermill parameter blocks

## Intermediates

-   `keep-md`

-   `keep-tex`

-   `keep-ipynb`

## 
