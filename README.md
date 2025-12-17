# AIΩN Foundations — Paper III

## WARP Graphs: Computational Holography & Provenance Payloads

|  |  |  |
|--|--|--|
| **DOI** | `10.5281/zenodo.17963669` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.17963669.svg)](https://doi.org/10.5281/zenodo.17963669) |

**Status:** Published (Zenodo)

### Front Matter

WARP Graphs: Computational Holography & Provenance Payloads
James Ross (ORCID: [0009-0006-0025-7801](https://orcid.org/0009-0006-0025-7801))
Independent Researcher
AIΩN Foundations Series — Paper III
December 2025

---

## Overview

This repository contains the LaTeX source and compiled PDF for **Paper III** of the *AIΩN Foundations Series*.

Building on Papers I--II, Paper III formalises computational holography for deterministic WARP worldlines via a compact boundary encoding (initial state plus provenance payload). It introduces Boundary Transition Records (BTRs), slicing (partial materialisation), prefix forks, and wormholes, establishing replay, slicing, and compression as first-class semantic operations.

---

## Contents

- `paper/main.tex` — Primary LaTeX manuscript (Paper III)
- `paper/aion.cls` — AIΩN Foundations class file
- `paper/macros.tex` — Notation and helper macros
- `paper/diagrams.tex` — TikZ diagrams and global styles
- `paper/refs.bib` — Bibliography
- `Makefile` — Convenience build (latexmk + jobname/output directory)
- `pdf/` — Compiled PDF + LaTeX build artifacts

---

## Build Instructions

Requires:
- TeX Live or MiKTeX
- `latexmk` recommended (used by the Makefile)

Build from the repo root with:

```bash
make
```

Clean + rebuild:

```bash
make clean
make
```

The compiled paper appears in `./pdf/` as `aion-paper-03-computational-holography-provenance-payloads.pdf`.

---

## AIΩN Foundations Series

This paper is part of a six-paper foundational series:

1. [WARP Graphs: A Worldline Algebra for Recursive Provenance](https://github.com/flyingrobots/aion-paper-01-warp)
2. [WARP Graphs: Canonical State Evolution and Deterministic Worldlines](https://github.com/flyingrobots/aion-paper-02-worldlines)
3. **WARP Graphs: Computational Holography & Provenance Payloads** *(this repo)*
4. WARP Graphs: Rulial Distance & Observer Geometry
5. WARP Graphs: Ethics of Deterministic Replay & Provenance Sovereignty
6. The AIΩN Computer: Architecture & OS (JITOS)

---

## License

This repository contains the Paper III manuscript, figures, compiled PDF, and documentation. These materials are © 2025 James Ross and licensed under **Creative Commons Attribution 4.0 (CC BY 4.0)**; see `LICENSE` for details.

The AIΩN Runtime and JITOS software projects referenced by the paper are *not* part of this repository; they live in separate repositories under their own licenses.

---

## More on AIΩN

For updates, see the main AIΩN repository:
[github.com/flyingrobots/aion](https://github.com/flyingrobots/aion)
