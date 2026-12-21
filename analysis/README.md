# Analysis Materials

This directory contains the analysis-ready datasets and Jupyter Notebooks used to reproduce the quantitative results for RQ1–RQ4 in the paper. Each RQ directory includes its own README with the input files, field definitions, analysis scope, requirements, and expected results.

## Research questions

| Research question | Materials | Main analysis scope |
| --- | --- | --- |
| [RQ1: Access Loss and Recovery](rq1/README.md) | Four CSV files and `rq1.ipynb` | Access-loss prevalence and causes, association with master-password use, recovery outcomes and successful pathways, and reasons for and consequences of failed recovery. |
| [RQ2: Recovery Awareness](rq2/README.md) | Three CSV files and `rq2.ipynb` | Online and offline Recall and Precision, method-level recognition and misrecognition rates, and changes in recovery awareness after exploration. |
| [RQ3: Master-password Practices](rq3/README.md) | One CSV file and `rq3.ipynb` | Master-password use, creation and retention strategies, forgetting, external records, warning recall, and multiple-password-manager use. |
| [RQ4: Recovery-Method Comparison](rq4/README.md) | One CSV file and `rq4.ipynb` | SUS usability comparisons, operational convenience rankings, perceived likelihood of successful recovery rankings, and centered SUS comparisons. |

## Running the notebooks

Each RQ notebook is self-contained and uses relative paths to the data files in its own `data/` directory.

1. Open the relevant notebook in VS Code, JupyterLab, or another Jupyter-compatible environment.
2. Select a Python 3.10 or later environment with the packages listed in that RQ's README.
3. Set the notebook working directory to the corresponding RQ directory within the extracted artifact.
4. Start with a fresh kernel and run the cells from top to bottom. All cells should complete without errors; numerical outputs should agree with the paper at its reported precision, although figure layouts may differ.

See the individual RQ README for installation commands, dataset details, and reproduction notes.

## Data organization

- `rq1/data/`, `rq2/data/`, `rq3/data/`, and `rq4/data/` contain the analysis-ready datasets used by the corresponding notebooks.

## Shared online-survey fields

The online-survey analysis files use the following fields. RQ4 uses a separate field definition because its data come from the offline study.

| Field | Meaning |
| --- | --- |
| `Index` | Response identifier in the released online survey. |
| `PM_name` | Password manager or managers reported in the online survey. |

## Recovery-method abbreviations

These abbreviations are used across the released data and analysis materials. The table includes methods listed as Q8 answer options and additional methods coded from Q8 free-text responses. RQ4 uses the same abbreviations for the offline-study recovery methods where applicable.

| Abbreviation | Meaning |
| --- | --- |
| `EM` | Email reset. |
| `SMS` | SMS reset. |
| `SecQ` | Security questions. |
| `Bio` | Biometric reset using a fingerprint or Face ID. |
| `RC` | Recovery key, phrase, code, or one-time password. |
| `PKey` | Passkey. |
| `Assist` | Assistance from a family organizer or team administrator. |
| `RB` | Rollback to a previous vault using an old master password. |
| `Dev` | Authorization through an already logged-in device. |
| `EA` | Emergency access or a trusted-contact mechanism. |
| `Hint` | Master-password hint. |
| `EK` | Emergency Kit (1Password only). |
| `PA` | Provider-assisted recovery. |
