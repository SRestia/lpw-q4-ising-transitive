# Rebuilding the paper

From the `paper` directory, run the following twice with XeLaTeX:

~~~sh
xelatex -no-shell-escape -halt-on-error lpw-q4-ising.tex
~~~

The proof is purely mathematical. No computation is needed to check it.

To check the distributed files before rebuilding, run `sha256sum -c SHA256SUMS.txt` at the repository root.
