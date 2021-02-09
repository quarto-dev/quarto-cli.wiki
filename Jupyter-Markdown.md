## Introduction

To author dynamic Jupyter documents for Quarto, you use [Jupyter Markdown](https://jupytext.readthedocs.io/en/latest/formats.html#jupytext-markdown), which is a pure markdown representation of a Jupyter Notebook. Markdown notebooks are easier to use with version control and can be edited in your favorite markdown editor.

Jupyter Markdown is just standard markdown with a `jupyter` YAML metadata option to specify which kernel to use for execution:

You can also use Quarto to export conventional Jupyter Notebooks (.ipynb files). See the article on [[Exporting Notebooks]] for additional details.

To create a [Jupyter Markdown](https://jupytext.readthedocs.io/en/latest/formats.html#jupytext-markdown) file, just specify a kernel using the `jupyter` YAML metadata option, then add whatever markdown content and Python code you want to render. For example:

## Getting Started

### Python

If you already have Python/Jupyter installed in your environment, then you should have everything required to render Jupyter notebooks with Python kernels.

If you are in a fresh environment, install the core Quarto minimal requirements (as shown below) or if you like install the full `jupyter` package including the notebook, qtconsole, etc.:

``` {.shell}
# quarto minimal requirements
$ pip install jupyter_core nbformat nbclient ipykernel

# full jupyter install
$ pip install jupyter
```

### Julia

If you are using Julia, please see the [IJulia documentation](https://github.com/JuliaLang/IJulia.jl) on installing and using the Julia kernel.

Note that it's also strongly recommended that you use [Revise.jl](https://timholy.github.io/Revise.jl/stable/) to optimize away kernel startup time. See the documentation on [using Revise within Jupyter](https://timholy.github.io/Revise.jl/stable/config/#Using-Revise-automatically-within-Jupyter/IJulia-1) for additional details.

## Rendering

You can use Quarto to convert Jupyter notebooks to HTML, PDF, Word, or any of the over 40 Pandoc [output formats](https://pandoc.org/). To render a notebook, just provide it as an argument to `quarto render`:

``` {.bash}
$ quarto render notebook.ipynb # will render to html
$ quarto render notebook.ipynb --to pdf
$ quarto render notebook.ipynb --to docx
```

Note that if you prefer to author in markdown but still execute code using Jupyter, this workflow is also supported (see the [Jupyter Markdown](#jupyter-markdown) section below for details).

See the [[Basic Usage]] article for details on how to specify Pandoc output format options.

See the [[Jupyter Options]] article to learn how to customize rendering output (figures, visibility of code, etc.) and kernel execution.

## Authoring Modes

There are two major modes available for authoring Quarto documents with embedded Python code:

1.  Create a traditional Jupyter Notebook (.ipynb file) and edit it with Jupyter, Jupyter Lab, VS Code, or any other tool that supports authoring notebooks.
2.  Create a Jupyter Markdown (.md file) and edit it with your favorite text editor.

Both of these modes are described in more detail below (as well as a hybrid mode based on [Jupytext](https://jupytext.readthedocs.io/en/latest/)).

### Jupyter Notebook

Quarto documents use YAML metadata to provide title, author, and date information, as well as to specify output formats and their options. To add YAML metadata to a Jupyter notebook, just create a raw cell at the top of the notebook and include the metadata there. For example:

![](images/jupyter-metadata.png)

To render a notebook with Quarto, it's cells need to be executed. The following sections cover the two major ways to approach this.

#### Execute During Render

By default, Quarto executes all cells in sequence during `quarto render` (equivalent to the **Restart Kernel and Run All Cells** command in the JupyterLab). This is the behavior you get by default when executing a render from the command line:

``` {.bash}
$ quarto render notebook.ipynb
```

If cells are time-consuming to render, you can speed things up by using [Jupyter Cache](https://jupyter-cache.readthedocs.io/en/latest/). To do this, first install the `jupyter-cache` package:

``` {.bash}
$ pip install jupyter-cache
```

Then, add `cache: true` to the YAML metadata:

![](images/jupyter-cache-true.png)

The cache will be used whenever the contents of the notebook's code cells remains the same.

You can do a render without the cache or force re-population of the cache using command line arguments:

``` {.bash}
$ quarto render notebook.md --no-cache
$ quarto render notebook.md --refresh-cache
```

#### Execute in Notebook

You can also specify that cells should be executed within the interactive notebook only (`quarto render` in this case never executes code, but rather uses already generated cell outputs).

You can configure a document with this behavior by adding `execute: false` to the YAML metadata:

![](images/jupyter-execute-false.png)

Alternatively you can use the `--no-execute` flag to `quarto render`:

``` {.bash}
$ quarto render notebook.ipynb --no-execute
```

If you are using `execute: false` and you want to force execution for a given render, use this:

``` {.bash}
$ quarto render notebook.ipynb --execute
```

### Jupyter Markdown {#jupyter-markdown}

It is sometimes preferable to use a markdown representation for a Jupyter notebook. This might be for compatibility with version control systems, or because it contains lots of markdown prose that is more productively authored in a text editor.

To create a [Jupyter Markdown](https://jupytext.readthedocs.io/en/latest/formats.html#jupytext-markdown) file, just specify a kernel using the `jupyter` YAML metadata option, then add whatever markdown content and Python code you want to render. For example:

![](images/jupyter-md.png)

To render a Jupyter Markdown document (including executing all of its code cells):

``` {.bash}
$ quarto render notebook.md
```

If cells are time-consuming to render, you can speed things up by using [Jupyter Cache](https://jupyter-cache.readthedocs.io/en/latest/). To do this, first install the `jupyter-cache` package:

``` {.bash}
$ pip install jupyter-cache
```

Then, add the `cache` YAML metadata option:

![](images/jupyter-md-cache.png)

The cache will be used whenever the content for the notebook's code cells remains the same.

You can do a render without the cache or force re-population of the cache using command line arguments:

``` {.bash}
$ quarto render notebook.md --no-cache
$ quarto render notebook.md --refresh-cache
```

## Using Jupytext

Jupytext enables you to have multiple synchronized representations of a notebook (e.g. .ipynb and .md). To learn more about using Jupytext see the [project documentation](https://jupytext.readthedocs.io/en/latest/install.html).

If you render a document that has Jupytext synchronization enabled, Quarto will automatically call `jupytext —-sync` before rendering. For example:

``` {.bash}
$ quarto render notebook.md
[jupytext] Syncing ipynb,md...Done

Executing 'notebook.ipynb'
  Cell 1/2...Done
  Cell 2/2...Done
```

## Learning More

See the [[Basic Usage]] article for details on how to specify Pandoc output format options.

See the [[Jupyter Options]] article to learn how to customize rendering output (figures, visibility of code, etc.) and kernel execution.

## 
