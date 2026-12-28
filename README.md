# Bio-Inspired AI project: fetal ECG extraction

Morgan SANTALUCIA (morgan.santalucia@studenti.unitn.it) and Owen LE DILY (owen.ledily@studenti.unitn.it), Università degli Studi di Trento, 2026/2027

This project extracts the fetal ECG from abdominal recordings, using blind source separation seen as an optimization problem. Bio-inspired algorithms (PSO, ES, DE, GA) with a physiological fitness are compared with FastICA, a random search and no separation.

- `Final Report.pdf`: the report
- `Final Notebook.ipynb`: the whole pipeline, step by step
- `utils/`: functions used by the notebook and the scripts
- `PSO tuning/`: tuning of the PSO parameters (script, analysis, results)
- `results/`: final campaign (script, analysis, results)
- `csv/`: data, from the PhysioNet [Abdominal and Direct Fetal ECG Database](https://physionet.org/content/adfecgdb/1.0.0/) (under license)
- `requirements.txt`: Python packages
