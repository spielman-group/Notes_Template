# Spielman scientific note

This repository is a template for a durable scientific writeup: an explanation
of reusable scientific understanding that is more polished than a working
notebook but is not necessarily a journal paper.

## Note metadata

- **Title:** Replace with note title
- **Status:** seed
- **Last reviewed:** YYYY-MM-DD
- **Scope:** Replace with the scientific question this note answers
- **Related projects:** None yet
- **Provenance:** List the notebooks, discussions, and prior writeups used here

## Repository layout

- `main.tex` and `main.bib`: canonical writeup and bibliography.
- `Notes/`: calculations, notebooks, and supporting material needed to make
  this particular writeup self-contained and reproducible.
- `Figure_source_files/`: scripts, source data, and art files that generate the
  figures used by the writeup.
- `References/`: locally retained reference material and its provenance.
- `AGENTS/`: provisional agent-produced working state and reports.

General working notebooks that have not been elevated into a formal writeup
belong in the language-specific collections under `~/Code`, rather than here.
Project-specific parameters, hardware selections, measurements, and decisions
belong in the consuming project. Projects may link to this repository and
should treat it as the canonical source for the reusable scientific content.

## Writing and reproducibility

State assumptions, conventions, validity limits, and uncertainty explicitly.
Keep example calculations parameterized where practical. Figures should be
reproducible from their source directories, and generated build products
should not replace their underlying source files.

