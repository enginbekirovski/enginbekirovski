# Hi, I'm Engin Bekirovski

M.Sc. student in **Computational Biology and Bioinformatics** at the University of Göttingen (from Winter Semester 2026/27). I did my B.Sc. in Molecular Biology and Genetics at Istanbul Technical University.

I work at the intersection of **machine learning, drug discovery and computational biomedicine**.

## Featured projects

### [pde10a-drug-discovery-pipeline](https://github.com/enginbekirovski/pde10a-drug-discovery-pipeline)
My undergraduate thesis pipeline for finding candidate PDE10A inhibitors, from public bioactivity data to a short list of prioritised compounds.

```
ChEMBL curation → ML jury model → virtual screening → docking → ADMET profiling → ranking
```

- ML classifier with ROC-AUC 0.987 on a held-out test set
- 249,455 screened compounds narrowed to 173 predicted actives; top 100 docked with AutoDock Vina
- Python, RDKit, scikit-learn, XGBoost, LightGBM, Optuna

### [pde10a-virtual-screening](https://github.com/enginbekirovski/pde10a-virtual-screening)
The screening stage of that pipeline as a clean command-line tool, with chunked, parallel featurization so large libraries run without loading everything into memory.

## Other projects

- [projeler](https://github.com/enginbekirovski/projeler): small web tools I built for fellow students at ITU (GC content calculator, elective prerequisite checker, curriculum syllabi)

## Tools

Python · pandas · NumPy · RDKit · scikit-learn · XGBoost · LightGBM · Optuna · AutoDock Vina · Open Babel · HTML/CSS/JavaScript

## Languages

Turkish · English (C1) · German (A1, learning)
