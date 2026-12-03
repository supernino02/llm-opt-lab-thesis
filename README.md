# On Zeroth-Order Methods for Large Language Model Post-Training

Master’s thesis by Luca Ninivaggi, University of Genoa, with research carried out at the Italian Institute of Technology (IIT).

- [`thesis.pdf`](thesis.pdf): thesis manuscript.
- [`latex/`](latex/): LaTeX source, bibliography, and figure assets used by the manuscript.
- `presentations/technical/` and `presentations/shortened/`: reserved for the two slide decks.

## Build the thesis

With Tectonic installed, run the following from the repository root:

```sh
cd latex
tectonic main.tex
```

This produces `latex/main.pdf`. The figure assets and tables used by the manuscript are included in the repository. No experiment runs are needed to build it.

## Companion materials

- [llm-opt-lab](https://github.com/supernino02/llm-opt-lab): the reusable post-training pipeline.
- [Thesis experiment configurations](https://github.com/supernino02/llm-opt-lab/tree/thesis-configs/experiments/thesis): the recipes and reference measurements.
