# Build the manuscript

The source contains its bibliography and TikZ figures. It does not require a separate BibTeX database.

Use a TeX Live installation with `latexmk`, `pdflatex`, Latin Modern, AMS packages, `mathtools`, `mathrsfs`, `enumitem`, TikZ, `booktabs`, `microtype`, `geometry`, `hyperref`, and `fancyhdr`.

```sh
cd paper
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error \
  -pdflatex='pdflatex -no-shell-escape %O %S' boundary_preparation_center.tex
```

The output is `boundary_preparation_center.pdf`. The release PDF has 28 pages and was built with TeX Live 2026, latexmk 4.88, and pdfTeX 1.40.29. Timestamps, TeX distributions, and font versions can affect the PDF hash. Check the final log for unresolved citations or references. To rebuild the earlier manuscript, use the same command in `archive/original/` with `witt_elementary.tex`.

To verify a release checkout before recompiling, run `sha256sum --check SHA256SUMS` from the repository root.
