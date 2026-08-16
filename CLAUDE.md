# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Personal study notebooks working through *Dive into Deep Learning* (d2l.ai). `d2l-en.pdf` at the repo root is the book being followed. There is no application, package, or test suite here — the notebooks *are* the deliverable, and "does it run top-to-bottom and produce the book's output" is the only correctness bar.

## Environment

Everything runs in the conda env `d2l` (Python 3.12.13), which is also the Jupyter kernel the notebooks are saved against. It is **not** on the default PATH — the bare `python3` has no torch or d2l installed.

```bash
conda activate d2l                    # or invoke ~/miniconda3/envs/d2l/bin/python directly
jupyter lab                           # or: jupyter notebook
```

Run a notebook headless (the closest thing to a test — non-zero exit means a cell raised):

```bash
cd "2 Preliminaries" && jupyter execute 2_4_calculus.ipynb
```

Note the `cd`: notebooks resolve data paths relative to the chapter directory (see below), so executing from the repo root writes files to the wrong place.

## Layout conventions

- Chapter directories are named `N Chapter Title` — **with spaces**, so shell commands must quote them (`"2 Preliminaries"`).
- Notebooks are `N_M_section_name.ipynb`, mirroring the book's section numbers (`2_4_calculus.ipynb` = §2.4).
- Notebooks contain **code cells only** — no markdown/prose cells — and executed outputs are committed along with the source. Preserve both when editing: don't add explanatory markdown cells, and don't strip outputs.
- Datasets are written to a repo-root `data/` directory via `os.path.join('..', 'data', ...)` from inside a chapter dir. `data/` is gitignored; notebooks recreate their own inputs (e.g. `2_2` writes `house_tiny.csv` itself), so nothing needs to be downloaded ahead of time.

## The main gotcha: version drift from the book

The installed stack is far newer than what the book text and the `d2l` pip package (1.0.3) assume — torch 2.13, pandas 3.0.5, numpy 2.5.2, matplotlib 3.11.1. Book code frequently needs small adaptations, and the existing notebooks already contain them. Examples in `2 Preliminaries/2_2_data_preprocessing.ipynb`:

- `inputs.fillna(inputs.mean(numeric_only=True))` — `numeric_only` is required now that the frame has non-numeric columns.
- `torch.tensor(inputs.to_numpy(dtype=float))` — `pd.get_dummies` yields boolean columns, which won't convert to a float tensor without the explicit `dtype`.

When transcribing code from `d2l-en.pdf`, expect to fix this class of breakage rather than assuming the book snippet runs as printed. Match the adaptation style already in the notebooks: minimal, in-place, no wrapper helpers.

## Re-implementing d2l library functions

`from d2l import torch as d2l` works and already provides everything (`d2l.plot`, `d2l.set_figsize`, `d2l.plt`, …). Even so, §2.4 defines `use_svg_display`, `set_figsize`, `set_axes`, and `plot` by hand. This is intentional — the book marks these `#@save` to show the reader what the library does. Keep hand-written versions when the book presents them that way instead of collapsing them to the packaged equivalents; the source of truth for what the packaged version does is `~/miniconda3/envs/d2l/lib/python3.12/site-packages/d2l/torch.py`.
