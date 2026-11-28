# IPBeja Beamer presentation template

This project is for slide presentations, not formal academic reports. The report template is `../mecc-report-template` and carries the IPBeja written-work layout settings.

Compile with XeLaTeX and Biber (`latexmk -xelatex main.tex`; Overleaf compiler: XeLaTeX). Replace the title, author, date and sample slide. Add your sources to `main.bib` and cite with APA author–date commands such as `\\parencite{key}`. Verify the course-specific requirements for presentations separately; the report norms' page layout and pagination rules are not applied to slides.

## Markdown -> PDF with Pandoc

The repo includes `pandoc-template.tex`, a Pandoc-facing copy of the template with all cover/front-matter variables wired to Markdown front matter and a `$body$` insertion point for the Markdown content. Use it from the repository root so relative paths (`fonts/`, `resources/`, `main.bib`) resolve.

```sh
pandoc presentation.md \
  --from=markdown \
  --to=beamer \
  --standalone \
  --template=pandoc-template.tex \
  --output=presentation.tex

latexmk -xelatex -interaction=nonstopmode -halt-on-error presentation.tex
```

### Required Markdown front matter

```markdown
---
title: "Título da apresentação"
subtitle: "Subtítulo opcional"
author:
  - "Nome completo 1"
  - "Nome completo 2"
institute: "Escola Superior de Tecnologia e Gestão\\\\Instituto Politécnico de Beja"
date: "Novembro 2026"
toc: true
---

# Introdução

## Contexto

- Ponto 1
- Ponto 2

## Objetivos

- Objetivo 1
- Objetivo 2

# Desenvolvimento

## Tópico

Conteúdo do slide...

### Subtópico

- Item
- Item

# Conclusão

- Conclusão 1
- Conclusão 2
```

### Notes

- `--to=beamer` generates Beamer frames; `#` becomes a frame title, `##` becomes a block/section within the frame.
- The template loads `longtable`, `booktabs`, `tikz` for Pandoc tables and diagrams.
- Fonts and ESTIG logo are loaded via relative paths; run from the repo root.
- Bibliography: add sources to `main.bib` and cite with `[@key]` in Markdown; the template prints references on the final frame.
- The `toc: true` front-matter variable adds a table-of-contents slide after the title page.
