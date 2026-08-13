# Scientific Note Agent Guide

## Purpose

This repository contains a durable scientific technical note. The priorities
are correctness, clarity, reproducibility, and preserving scientific meaning.

## Core rules

1. Treat `main.tex` as the canonical formal writeup.
2. Do not silently change scientific claims, conventions, calculations, or
   interpretation. Surface uncertainty and material tensions explicitly.
3. Keep reusable, parameter-independent understanding in this repository.
   Keep apparatus- or project-specific decisions in the consuming project.
4. Put supporting notebooks and calculations in `Notes/`, and reproducible
   figure/example sources in `Figure_source_files/`.
5. Record source paths and provenance when elevating material from a working
   notebook, project, discussion, or older note.
6. Do not create journal-submission, referee-response, or publication-package
   material unless the user explicitly changes this note into a paper.

## Agent state

`AGENTS/RESULTS.md`, when present, is provisional working memory. It may be
stale, incomplete, or wrong and never outranks the formal writeup or verified
calculations.

## Useful bundled skills

- `colleague`: scientific critique and working understanding.
- `coauthor`: bounded prose markup.
- `pi-structure`: structural critique.
- `pi-revision`: end-to-end markup review.
- `bibliography`: citation and bibliography work.
- `latex-build`: build verification.
- `paper-template-style`: repository and reproducibility hygiene inherited
  from the paper template.

