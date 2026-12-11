# IPBeja Beamer presentation template

A standalone Beamer project using the report template's bundled EB Garamond font, institutional logo, and IEEE numeric/Biber bibliography setup. Slide layout is presentation-specific; the written-report margin, pagination, and line-spacing rules do not apply to slides.

## Build

Requirements: XeLaTeX, Biber, and TeX Live packages for Beamer, `fontspec`, `babel`, `biblatex`, `booktabs`, and `hyperref`.

```sh
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

Run the commands from this directory. The font and logo assets are bundled; EB Garamond is under SIL OFL 1.1 (`fonts/eb-garamond/OFL.txt`). No host font installation or custom `latexmkrc` path is required.

## Start a presentation

1. Replace the bracketed `title`, `subtitle`, `author`, and `institute` values in `main.tex`.
2. Edit `slides/sample.tex` or add topic `.tex` files and `\input` them from `main.tex`.
3. Add citations to `main.bib` and cite with `\textcite{key}` or `\parencite{key}`. The final references frame grows as needed.
4. Use short frames. Keep table text readable and render all slides to check fit.

## Included

- 16:9 slides, standard CambridgeUS theme, restrained IPBeja green palette, frame numbers, and no navigation buttons.
- The report template's bundled EB Garamond files and IPBeja logo.
- Native Beamer frames, sections, lists, tables, figures, and IEEE numeric citations via BibLaTeX/Biber.

`main.tex` is the entry point; `slides/` holds example content; `main.bib` is the bibliography. The template intentionally has no custom class, Pandoc template, Python conversion, or hard-coded machine-specific build configuration.
