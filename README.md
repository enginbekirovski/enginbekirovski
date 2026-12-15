# Hi, I'm Engin Bekirovski

M.Sc. student in **Computational Biology and Bioinformatics** at the University of Göttingen (from Winter Semester 2026/27). I did my B.Sc. in Molecular Biology and Genetics at Istanbul Technical University.

I work at the intersection of **machine learning, drug discovery and computational biomedicine**.

## Featured project

### [pde10a-virtual-screening](https://github.com/enginbekirovski/pde10a-virtual-screening)
Command-line tool that screens a molecular library against a trained PDE10A inhibitor classifier. It grew out of my undergraduate thesis on computational drug discovery.

```
input SMILES → clean → Lipinski Ro5 → applicability domain → ML probability → ranked hits + plots
```

- Python, RDKit, scikit-learn, XGBoost, LightGBM
- Soft-voting ensemble (ExtraTrees + XGBoost + LightGBM) on ECFP4/ECFP6, MACCS and physicochemical features
- Chunked, parallel featurization so large libraries run without loading everything into memory

## Other projects

- [projeler](https://github.com/enginbekirovski/projeler): small web tools I built for fellow students at ITU (GC content calculator, elective prerequisite checker, curriculum syllabi)

## Tools

Python · pandas · NumPy · RDKit · scikit-learn · XGBoost · LightGBM · Optuna · AutoDock Vina · Open Babel · HTML/CSS/JavaScript

## Languages

Turkish · English (C1) · German (A1, learning)
