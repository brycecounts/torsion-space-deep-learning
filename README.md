# Torsion-Space Deep Learning for Tau Filament Classification

A computational study of whether hierarchical learning in protein backbone torsion space reveals discriminative structural information beyond marginal angle distributions. Backbone dihedral angles are embedded using periodic sine and cosine mappings. A convolutional encoder extracts local features, with entry-level prediction obtained by aggregating window-level information. A Transformer-based multiple instance learning model is evaluated as an alternative aggregation strategy.

## Workflow

<img alt="Window-level encoder" src="https://github.com/user-attachments/assets/9910ef5d-e6f9-4e72-8bdf-2b13ef69d98e" />

<img alt="Entry-level aggregation" src="https://github.com/user-attachments/assets/128e2b64-a697-4675-b876-c2093b02fba3" />

## Run

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open `torsion_space_learning.ipynb` and run the cells in order. Internet access is needed for RCSB PDB queries. The live dataset may differ from the historical cohort.

## Reproducibility

The archived run used 175 PDB entries and 943 windows. Archived CNN and block-shuffling scores differ from the manuscript; exact reproduction has not been established. Entry-level splits do not establish independence across specimens or studies.
