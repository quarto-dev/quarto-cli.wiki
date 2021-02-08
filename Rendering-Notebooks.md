## Getting Started

### Python

If you already have Python/Jupyter installed in your environment, then you should have everything required to render Jupyter notebook with Python kernels.

If you are in a fresh environment, install the core Quarto minimal requirements (as shown below) or if you like install the full `jupyter` package including the notebook, qtconsole, etc.:

``` {.bash}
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

Note that if you prefer to author in markdown but still execute code using Jupyter, this work-flow is also supported (see the [Jupyter Markdown](#jupyter-markdown) section below for details).

See the [[Basic Usage]] article for details on how to specify Pandoc output format options.

See the [[Jupyter Options]] article to learn how to customize output (figures, visibility of code, etc.) and control kernel execution (rendering markdown without executing cells, caching, parameters, etc.).

## Authoring Modes

There are two major modes available for authoring Quarto documents with embedded Python code:

1.  Create a traditional Jupyter Notebook (.ipynb file) and edit it with Jupyter, Jupyter Lab, VS Code, or any other tool that supports authoring notebooks.
2.  Create a Jupyter Markdown (.md file) and edit it with your favorite text editor.

Both of these modes are described in more detail below (as well as a hybrid mode based on [Jupytext](https://jupytext.readthedocs.io/en/latest/)).

### Jupyter Notebook

Quarto documents use YAML metadata to provide title, author, and date information, as well as to specify output formats and their options. To add YAML metadata to a Jupyter notebook, just create a raw cell at the top of the notebook and include the metadata there. For example:

#### Cell Execution

### Jupyter Markdown {#jupyter-markdown}

-   Specifying the kernel

-   Code chunks

### Hybrid (Jupytext)

## 

## 
