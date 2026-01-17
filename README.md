# mathutil

This latex package contains a few additional maths utilities, because we can never have too many maths utilities in our lives.

## Author
This package is maintained by Shiphrah Rowlands. 

## Example
Here's a minimal example showing the main features of `mathutil`.

The example can be found in `mathutil/doc.pdf`.

```tex
\documentclass{article}
\usepackage{mathutil}
\begin{document}
\[
	ext{Average: }\avg{x},\quad a \defeq b,\quad c \eqdef d,\quad 1\,\angstrom
\]

\begin{alignl}
	\text{Formular} &= x^2 +y^2 \\
	  &= \text{Calculation} \\
      &= \text{Done}
\end{alignl}

\end{document}
```
