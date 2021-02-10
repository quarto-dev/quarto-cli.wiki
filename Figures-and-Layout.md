<!-- -*- mode: gfm -*- -->

Quarto includes a number of features aimed at making it easier to work with figures and subfigures, as well as for laying out panels that contain multiple figures, tables, or other content.

In Pandoc markdown, a figure is created whenever a captioned image appears by-itself in a paragraph. For example:

``` markdown
![Elephant](elephant.png)
```

This results in the following treatment for various output types:

| HTML                                            | PDF                                            | Word                                            |
|-------------------------------------------------|------------------------------------------------|-------------------------------------------------|
| <img src="images/html-figure.png" width="200"/> | <img src="images/pdf-figure.png" width="200"/> | <img src="images/word-figure.png" width="200"/> |

Note that for LaTeX / PDF output figures are automatically numbered (you can arrange for figures to be numbered in other formats using [[Cross References]]).

## Linked Figures

When rendering with Quarto, you can enclose a figure within a link and it will still be treated within output as a captioned figure. For example:

``` markdown
[![Elephant](elephant.png)](https://en.wikipedia.org/wiki/Elephant)
```

## Figure Alignment

Figures and their captions are center aligned by default. Add the `fig.align` attribute to the image to use a different alignment. For example:

``` markdown
![Elephant](elephant.png){fig.align="left"}
```

## LaTeX Environments

There are a number of LaTeX packages that provide custom figure environments. For example, the [mdframed](https://ctan.org/pkg/mdframed?lang=en) package includes an `mdframed` environment used to enclose figures in a special border style. By default, Quarto uses the standard `figure` environment, but you can use the `fig.env` attribute to specify a custom one. For example:

``` markdown
---
title: "Sidenotes"
format:
  pdf:
    header-includes: |
      \usepackage{sidenotes}
---

![Elephant](elephant.png){fig.env="marginfigure"}
```

## Figure Divs

You can treat any markdown content you want as a figure by enclosing it in Pandoc div block with an identifier prefaced with \#`fig:`. For example, here we create a figure that includes an embedded iframe:

``` markdown
::: {#fig:elephant}

<iframe width="560" height="315" src="https://www.youtube.com/embed/SNggmeilXDQ"></iframe>

Elephant
:::
```

Note that the last paragraph in the div block is used as the figure caption.

## Subfigures

If you have several figures that appear as a group, you can create a figure div to enclose them. For example:

``` markdown
::: {#fig:elephants layout.ncol=2}

![Surus](surus.webp){#fig:surus}

![Hanno](hanno.webp){#fig:hanno}

Famous Elephants
:::
```

Again, the last paragraph provides the main caption, and the individual figures carry the sub-captions. Here is what this looks like when rendered as HTML:

<img src="images/elephant-subfigures.png" width="600"/>

Note that we also used a `layout.ncol` attribute to specify a two-column layout. The next section delves more into customizing figure layouts.

## Figure Panels

-   Layout

-   Subcaptions

## Table Panels

-   Layout

-   Subcaptions

## Complex Layouts

## Block Layout

### 
