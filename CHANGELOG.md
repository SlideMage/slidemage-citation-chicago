# Changelog

## v1.0.3 (2026-12-07)

The format now also declares xstring (`needs_tex` in `citation.toml`), which biblatex-chicago loads. TeX Live's package manager installs no dependencies, so a TeX installation with biblatex-chicago but without xstring failed only when a deck was compiled; SlideMage now checks for it and offers to install it. A new CI check compiles the format and its manual slides on a minimal TeX Live, through SlideMage's package compile check. The format itself is unchanged.

## v1.0.2 (2026-12-06)

Two slides for the SlideMage manual (Part C, "Your citation formats"): how to cite with Chicago author-date and what the citations look like, then the reference list, both pictures compiled by SlideMage on each computer with the installed format. SlideMage adds them to the manual when the format is installed and removes them when it is uninstalled. This release needs SlideMage 1.3 or later; older SlideMage keeps offering v1.0.1. The format itself is unchanged.

## v1.0.1 (2026-12-03)

Declares the TeX package it needs (`needs_tex`: biblatex-chicago). SlideMage 1.1.0 and later check for it when the format is installed and at every start, and offer to install it when it is missing; older versions ignore the key. The format itself is unchanged.

## v1.0.0 (2026-11-06)

First release: the Chicago author-date citation format for SlideMage 0.13.0 or later.

- `SlideMage_citation_chicago.tex`: biblatex-chicago (`authordate`, the 17th edition's author-date system), adapted to SlideMage's slides (beamer's bibliography fonts and
  item icon, the footnote form of `\fullcite`).
- Tested with lualatex and biber on `@article`, `@book`, `@incollection`, `@report`, `@online` and a work with four
  authors, with `\parencite`, `\textcite`, `\cite` and `\fullcite` in a footnote.
