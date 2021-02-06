<!-- -*- mode: gfm -*- -->

## Quarto Extensions

This article is a placeholder for documentation on the (yet to be developed) Quarto extension system.

Our plan is to provide facilities for creating the following extension types:

-   **Document formats** — New formats derived from the built in pandoc formats. For example, PDF formats that enable creating articles using the LaTeX templates of various journals (much like the [rticles](https://github.com/rstudio/rticles) suite of custom R Markdown formats)

-   **Project formats** — Output formats for `website` or `book` [[Quarto Projects]] (both still under development).

-   **Document templates** — Pandoc [templates](https://pandoc.org/MANUAL.html#templates) and scaffold content for documents (e.g. to provide a common structure or look and feel across documents).

-   **Document filters** — Pandoc [Lua filters](https://pandoc.org/lua-filters.html) for low-level transformation of the Pandoc AST.
