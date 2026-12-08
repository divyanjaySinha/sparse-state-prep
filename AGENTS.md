# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

`sparse-state-prep` is a **personal learning project** that implements the sparse
quantum state preparation algorithm from:

- F. Rupprecht and S. Wölk, "Sparse quantum state preparation with improved Toffoli
  cost" (arXiv:2601.09388), the primary paper.
- E. Malvetti, R. Iten, R. Colbeck, "Quantum Circuits for Sparse Isometries",
  Quantum 5, 412 (2021), the baseline the primary paper improves on.

The owner is learning the material and building a public GitHub portfolio piece.
**Understanding matters more than speed.**

## How to behave (most important section)

- Act as a **tutor and pair programmer**, not a code vending machine.
- Before writing non-trivial code, briefly explain *what* it does and *why* (tie it to the
  paper: name the section, equation, or algorithm number).
- Work **one milestone at a time** (see below). Do not implement ahead of the current
  milestone unless asked.
- Prefer small, reviewable changes. After a change, say what to run to verify it.
- If the owner asks a conceptual question, answer it properly (definitions, intuition,
  a small worked example) before touching any code.
- If the paper's pseudocode looks ambiguous or inconsistent (for example, index ranges
  like `k-l` versus `k-b` in the partial unary iteration), say so, then resolve it using
  the classical simulator as the judge. Do not guess silently.
- Never claim a result matches the paper without running the check that shows it.
- **Do not copy code** from the authors' Zenodo release or any other implementation.
  Write from the paper. The authors' code may be used only as an external cross-check,
  and any such use must be mentioned in the README.
- Credit the authors. Keep citations accurate and the references in `docs/notes/refs.bib`
  up to date.

## Git rules

- **Never run `git commit`, `git push`, or rewrite history unless the owner asks.**
  Suggest a commit message instead.
- Commit messages: one logical change each, in the form `Milestone N: short description`.
- Never commit `.venv/`, `docs/notes/build/`, `__pycache__/`, or LaTeX build artifacts.

## Repository layout

```
src/sparseprep/      Python package (tableau, baseline, batching, PUI, ...)
tests/               pytest tests
notebooks/           exploration and plots
docs/notes/          LaTeX study notes (own build, see below)
  main.tex           document root (report class, one \chapter per concept/milestone)
  macros.tex         shared notation macros
  refs.bib           bibliography (biblatex + biber)
  sections/NN-*.tex  one file per chapter
  figures/           plots exported from matplotlib
  latexmkrc          build config (output goes to build/)
```

## Environment and commands

Python 3.10+, virtual environment in `.venv`.

```bash
source .venv/bin/activate
pip install -e ".[dev]"      # install package + pytest
pytest -v                    # run all tests
pytest tests/test_x.py -v    # run one file
```

LaTeX notes:

```bash
cd docs/notes
latexmk          # build to build/main.pdf
latexmk -pvc     # rebuild on save
latexmk -C       # full clean, use this when the PDF looks stale
```

Dependencies are intentionally minimal: `numpy`, `matplotlib`, `pytest`. Do **not** add new
dependencies (including Qualtran or Qiskit) without asking. Qualtran export is a later,
optional stretch goal.

## Code conventions

- Type hints on all public functions. `from __future__ import annotations` at the top.
- Short docstrings that cite the paper (for example, "Algorithm 1", "Section 3", "Eq. (7)").
- Prefer plain NumPy and integers. Compute `ceil(log2 s)` as `(s - 1).bit_length()`, never
  with floating point.
- Keep functions small and pure where possible. Mutating the tableau in place must be explicit
  and documented.
- Tests use `pytest` with fixed random seeds so that results are reproducible.

## Domain conventions (easy to get wrong)

- **Big-endian.** Qubit 0 is the *leftmost* bit and the most significant bit. The paper indexes
  from 0 on the left. Reverse strings only at the boundary when exporting to Qiskit.
- **Tableau.** An `s x n` boolean matrix; row `i` is the bitstring `|C_i>`.
  - `l = ceil(log2 s)`: the first `l` columns are the *subspace register*, the remaining
    `n - l` columns are the *non-subspace register*.
  - `m` = largest power of two with `m <= n - l` (the batch size).
  - Goal: a gate list `G` and an injective map `f` such that `G|C_i> = |f(i)>|0...0>`.
  - The isometry used for state preparation is the **reverse** of `G` (all gates are
    self-inverse).
- All isometry gates (X, CX, multi-target CX, Toffoli, multi-controlled X, unary iteration)
  are **classical reversible**, so they are simulated by updating bits. No statevector is
  needed for correctness checks.
- **Invariants to assert in code and tests:**
  1. Rows of the tableau stay pairwise distinct after every gate.
  2. At the end, every non-subspace register is all zeros and `f` is injective.
- Cost model: count **Toffolis** (and ancillas). Cost depends only on the *support*
  (the bitstrings), never on the amplitudes.
  - Malvetti baseline worst case: `s * (ceil(log2 s) - 1)`.
  - Rupprecht isometry worst case: equation (1) in the paper. The unrestricted PUI bound
    is `ceil(s/m) * (m + log(s~/m)/2 - 2)` plus the extra terms in (3).
  - Multi-controlled X with `w` controls costs `w - 1` Toffolis using AND ladders. The
    adjoint AND (uncomputation) is free via measurement.

## Milestones (work in this order)

0. Scaffold + tableau data structure (`src/sparseprep/tableau.py`) and tests. Done when
   `pytest` is green and the 7-state example from Figs. 3 to 5 is reproduced.
1. Malvetti baseline: CX to `|k>|e_l>`, then a `ceil(log2 s)`-controlled X. A bitstring
   verifier checks the result, and the Toffoli count matches `s(l - 1)`.
2. Rupprecht Algorithm 1: batching (multi-target CX, swaps, negatively-controlled Toffoli,
   final-batch edge case) and the bijection `f`.
3. Partial unary iteration, Algorithm 2 (restricted and unrestricted, including the map `g`),
   tested against brute-force simulation and the Section 3 cost formulas.
4. Reproduce results: Toffolis/s versus n for random sparse states (Fig. 2 right,
   Fig. 10 left). Compare against bound (1) and the Malvetti baseline.
5. Stretch: end-to-end small-n verification with a plain statevector, Algorithm 3
   (sign-fix for real states), and an optional Qualtran/Qiskit export.

Edge cases that need explicit tests: partial last batch; states already in the subspace;
`n - l` not a power of two; duplicate subspace labels; `s = 1`, `s = 2`.

## LaTeX notes workflow

The owner writes study notes in LaTeX alongside the code.

- One `\chapter` per file in `docs/notes/sections/`, named `NN-topic.tex`, starting with
  `% !TEX root = ../main.tex`. Adding a chapter means adding one `\input{...}` line to
  `main.tex`.
- Use macros from `macros.tex` (`\ket`, `\ceillog`, `\nnz`, `\bits`) instead of retyping
  notation. Add a macro when the same notation appears three times.
- Cite with `\cite{...}` using keys from `refs.bib`.
- When asked for a note, write it in the owner's voice (explain the *why*) and compile-check
  mentally for balanced braces and environments. Remind the owner to run `latexmk`.
- Do not rewrite or reformat the owner's existing notes unless asked.

## Definition of done (per milestone)

- [ ] Tests pass (`pytest -v`), including the paper's worked example where applicable
- [ ] Invariants are asserted in code or tests
- [ ] A LaTeX note for the milestone exists and builds
- [ ] Any result figures are saved to `docs/notes/figures/` and referenced
- [ ] Owner can explain the algorithm without looking at the code
