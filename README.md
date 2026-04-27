# IMC01 — Beyond the Berkeley Landscape

A research-grade survey paper extending Asanović et al.'s 2006 *Landscape of Parallel Computing Research* with five post-2006 dwarfs (Tensor Contraction, Transformer Attention, Sparse ML / Embeddings, GNN Processing, Geometric Deep Learning) and an analysis of modern heterogeneous accelerators.

**Course:** CISC-719, Spring 2026 — Harrisburg University of Science and Technology  
**Authors:** Kenneth Peter Fernandes (Ph.D. student) and Majid Shaalan, Ph.D.

---

## Repository Structure

```
cisc-719-imc01-extending-the-berkeley-landscape/
├── paper/             LaTeX source, BibTeX, compiled PDF, AI usage log
├── references/        20 peer-reviewed PDFs organized by dwarf
├── .gitignore
└── README.md          ← you are here
```

---

## Build the Paper

```bash
cd paper/
pdflatex Beyond_the_Berkeley_Landscape.tex
bibtex   Beyond_the_Berkeley_Landscape
pdflatex Beyond_the_Berkeley_Landscape.tex
pdflatex Beyond_the_Berkeley_Landscape.tex
```

Output: `paper/Beyond_the_Berkeley_Landscape.pdf` (10 pages, IEEE conference format).

If you have `latexmk`: `latexmk -pdf Beyond_the_Berkeley_Landscape.tex` does the whole chain in one command.

Dependencies: `pdflatex`, `bibtex` (any TeX Live or MacTeX install). The IEEEtran class file is checked in alongside the source.

---

## What's Where

| Folder | Contents |
|--------|----------|
| `paper/` | `Beyond_the_Berkeley_Landscape.tex` (main source), `references.bib` (35 entries), `ai_usage_log.csv` (required deliverable) |
| `references/` | 20 peer-reviewed PDFs in 8 topic folders (`00_Foundational/` through `07_Critique_Sources/`). |

---

## Deliverables

| Deliverable | Location |
|-------------|----------|
| Survey paper (≥10 pp, IEEE format) | `paper/Beyond_the_Berkeley_Landscape.pdf` |
| AI usage log | `paper/ai_usage_log.csv` |
