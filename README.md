# Parallel EM Clustering: report and presentation

LaTeX sources of the report and the slides for [parallel-em-clustering](https://github.com/davide-dona/parallel-em-clustering), an implementation of the Expectation-Maximization (EM) clustering algorithm parallelized with MPI and OpenMP. The project was developed for the course "High Performance Computing for Data Science" at the University of Trento.

The compiled PDFs are in the code repository: [report](https://github.com/davide-dona/parallel-em-clustering/blob/Hybrid/report.pdf) and [presentation](https://github.com/davide-dona/parallel-em-clustering/blob/Hybrid/presentation.pdf).

## Contents

- `report/`: the report, starting from `main.tex`
- `presentation/`: the Beamer slides, starting from `presentation.tex`
- `media/`: the figures that both documents use

## Building

Both documents need a LaTeX distribution with `latexmk`, such as TeX Live. Each one is compiled from its own directory, because it loads its figures from `../media`:

```bash
(cd report && latexmk -pdf -outdir=build main.tex)
(cd presentation && latexmk -pdf -outdir=build presentation.tex)
```

The PDFs are written to `report/build/main.pdf` and `presentation/build/presentation.pdf`.

## Authors

- [Davide Donà](https://github.com/davide-dona)
- [Andrea Blushi](https://github.com/andreablushi)

Released under the [MIT License](LICENSE).
