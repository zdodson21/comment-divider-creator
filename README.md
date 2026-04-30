# Comment Divider Creator

Easily create "comment dividers" for your code.

## Example Purpose

Comment dividers can help to visually separate different sections of a text file, especially when syntax highlighting of comments gets involved.

```latex
\begin{document}

% ! --------------------------- HEADER --------------------------- ! %

\begin{section}

\end{section}

% ! ---------------------------- LIST ---------------------------- ! %

\begin{itemize}
  \item Item 1
  \item Item 2
\end{itemize}

\end{document}
```

## Fields

- *Divider Label* - The text used to label the divider
- *Divider Style* - The symbol used to pad the spacing of the divider. Options:
  - `-`
  - `=`
  - `#`
  - `_`
  - `*`
- *Comment Style* - The symbol used for writing comments in the language you are using. Options:
  - `//`
  - `/*`
  - `#`
  - `<!`
  - `%`
- *Extra Symbol* - Support for the [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) VSCode extension. Options:
  - `!`
  - `?`
  - `*`
  - `TODO`
  - `None`
- *Minimum String Length* - How long the comment string must at least be. Dictates how many divider padding characters (if any) are added.
