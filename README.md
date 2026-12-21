# Paper Artifact

## Overview

This artifact accompanies **The Master Password Alone Is Not Enough: Understanding Users’ Experiences, Practices, and Perceptions of Password Manager Recovery**.

The paper investigates how users lose and recover access to password-manager vaults, what they know about available recovery methods, how they manage master passwords, and how they evaluate recovery usability. It combines an online survey of **335 PM users**, an investigation of the recovery methods supported by **22 password managers** reported in that survey, and an offline study of **40 participants** using four representative PMs: Bitwarden, 1Password, Dashlane, and LastPass.

The artifact provides the released study responses, study instruments, recovery-method reference data, analysis-ready datasets, and four Jupyter Notebooks. Readers can inspect the questions and responses behind the findings, examine the data preparation and coding documented for each research question, and rerun the quantitative analyses and figures listed below.

For a direct reproduction path, start with [Getting started](#getting-started). For a particular result, use the [research-question and result map](#research-questions-and-results). The [artifact appendix](NDSS27_AE_Appendix_PMRecovery.pdf) provides the formal NDSS artifact-evaluation roadmap and validation procedure.

## Artifact organization

```text
artifact/
├── README.md
├── NDSS27_AE_Appendix_PMRecovery.pdf
├── source_data/
│   ├── README.md
│   ├── online_survey.csv
│   ├── online_survey_demographics_summary.csv
│   ├── bitwarden_interview.xlsx
│   ├── 1password_interview.xlsx
│   ├── dashlane_interview.xlsx
│   └── lastpass_interview.xlsx
├── instruments/
│   ├── README.md
│   ├── online_survey.pdf
│   └── offline-interview.pdf
└── analysis/
    ├── README.md
    ├── rq1/                 # Access loss and recovery
    ├── rq2/                 # Recovery awareness
    ├── rq3/                 # Master-password practices
    └── rq4/                 # Recovery-Method Comparison
```

Each RQ directory contains a README, a notebook named `rqN.ipynb`, and a `data/` directory containing its CSV inputs.

| Materials | Purpose | Detailed documentation |
| --- | --- | --- |
| Artifact appendix | Provide the NDSS artifact-evaluation roadmap, requirements, installation and configuration instructions, major claims, and evaluation steps. | [Artifact Appendix PDF](NDSS27_AE_Appendix_PMRecovery.pdf) |
| Study instruments | Establish what participants were asked and the tasks they completed. Includes the online survey in PDF format and the offline task protocol, questionnaires, and interview guide. | [Instruments README](instruments/README.md) |
| Released study data | Provide the survey responses, aggregate online demographics, and four PM-specific offline-study workbooks. | [Source-data README](source_data/README.md) |
| Analysis materials | Provide the inputs and notebooks for reproducing the RQ1–RQ4 quantitative results. Includes the PM-level recovery-method reference dataset used in RQ2. | [Analysis README](analysis/README.md) |

## Research questions and results

Section, appendix, and figure references below refer to the paper.

| Research question | Reproduced analyses and figures | Entry point |
| --- | --- | --- |
| **RQ1: Access Loss and Recovery** — How do users experience access loss and recovery in password managers? | Section V-A and Fig. 1: access-loss prevalence and causes, association with master-password use, recovery outcomes and successful pathways, and reasons for and consequences of failed recovery. | [RQ1 README](analysis/rq1/README.md) · [Notebook](analysis/rq1/rq1.ipynb) |
| **RQ2: Recovery Awareness** — How aware are users of available password-manager recovery methods? | Section V-B, Fig. 2, and Appendix C (Fig. 5): online and offline Recall and Precision, method-level recognition and misrecognition rates, and changes in recovery awareness after exploration. | [RQ2 README](analysis/rq2/README.md) · [Notebook](analysis/rq2/rq2.ipynb) |
| **RQ3: Master-Password Practices** — How do users manage their master passwords? | Section V-C and Fig. 3: master-password use, creation and retention strategies, forgetting, external records, warning recall, and management across multiple PMs. | [RQ3 README](analysis/rq3/README.md) · [Notebook](analysis/rq3/rq3.ipynb) |
| **RQ4: Recovery-Method Comparison** — How do password-manager recovery methods compare in usability? | Section V-D, Fig. 4, and Appendix D (Fig. 6): System Usability Scale (SUS) comparisons, operational-convenience and perceived-likelihood-of-success rankings, within-PM SUS distributions, and centered SUS comparisons across recovery methods and mechanisms. | [RQ4 README](analysis/rq4/README.md) · [Notebook](analysis/rq4/rq4.ipynb) |

## Study data and analysis inputs

### Online survey

The released [online survey responses](source_data/online_survey.csv) contain 335 valid responses and supply the participant-level data for RQ1 and RQ3 and the online component of RQ2. The [survey PDF](instruments/online_survey.pdf) provides the corresponding question wording.

The analysis files use different units of observation where needed. RQ1 separates participant responses from recovery events because one participant may describe more than one event. The RQ2 online dataset contains 489 participant–PM records because participants could report multiple password managers. RQ3 retains one record per participant and applies the question-specific inclusion and denominator rules documented in its notebook.

### Offline study

The four [offline-study workbooks](source_data/README.md#offline-study) cover 40 participants, with 10 assigned to each PM. Participants registered an account, reported their initial recovery awareness, explored available recovery methods, and evaluated all available recovery methods for their assigned PM. The [offline study protocol](instruments/offline-interview.pdf) documents the tasks and questions.

These records support both **RQ2 and RQ4**. RQ2 uses awareness responses immediately after registration and after exploration. RQ4 uses method-specific SUS responses and the operational-convenience and perceived-likelihood-of-success orderings. Each participant interacted with only one assigned PM; the RQ4 data do not represent the same participants evaluating all four PMs.

### Recovery-method reference data

The [RQ2 reference dataset](analysis/rq2/data/recovery_methods.csv) records recovery-method support and conditions for the 22 password managers reported in the online survey. It was prepared through vendor-documentation review and controlled hands-on investigation and provides the reference set against which online and offline awareness is assessed. The [RQ2 README](analysis/rq2/README.md) defines the support codes and their interpretation.

### Analysis-ready datasets

The notebooks read the bundled CSV files in their respective `data/` directories. These files contain the extracted responses, recoded fields, and analysis labels used for the reported results. The individual RQ READMEs describe their preparation, fields, and coding rules.

| Analysis | Bundled inputs and units of observation |
| --- | --- |
| [RQ1](analysis/rq1/README.md#datasets) | Four CSVs: 335 participant records, 90 access-loss cause records, 88 successful recovery events, and 10 failed recovery events. |
| [RQ2](analysis/rq2/README.md#datasets) | Three CSVs: 489 online participant–PM records, 80 offline participant–phase records, and a 22-PM recovery-method reference table. |
| [RQ3](analysis/rq3/README.md#datasets) | One CSV containing 335 participant records. |
| [RQ4](analysis/rq4/README.md#dataset) | One CSV containing 160 participant–method evaluations from 40 participants, covering 16 PM–method combinations. |

## Getting started

### 1. Prepare a Python environment

Use **Python 3.10 or later** with notebook support in VS Code, JupyterLab, or another Jupyter-compatible environment. The following command installs the combined analysis dependencies for all four notebooks into the Python environment that will run them:

```powershell
python -m pip install ipykernel numpy pandas matplotlib scipy
```

If using the Windows Python Launcher to select Python 3.10:

```powershell
py -3.10 -m pip install ipykernel numpy pandas matplotlib scipy
```

In VS Code, install the Python and Jupyter extensions and select this environment as the notebook kernel. The individual RQ READMEs list the smaller package set required for each notebook. Reading the released CSV files, workbooks, and instruments does not require running Python. The workbooks are not runtime inputs to the notebooks, so spreadsheet-reading packages are not needed for reproduction.

### 2. Run a notebook

1. Choose a research question from the [result map](#research-questions-and-results) and read its README for the analysis scope and expected results.
2. Open the corresponding notebook and select the Python environment prepared above.
3. Set the notebook working directory to that RQ directory, such as `analysis/rq1/` within the extracted artifact. Keep its `data/` directory alongside the notebook.
4. Start with a fresh kernel and run all cells from top to bottom. Results appear as printed statistics, tables, and plots in the notebook.
5. Compare the outputs with the paper sections and figures identified in the result map and the RQ README.

The notebooks can be run independently; there is no required order between RQ1–RQ4. All analysis inputs are bundled with the artifact, and execution does not require online accounts, access to password-manager services, or repeating the participant study. The released source workbooks do not need to be manually converted before running the notebooks.

### 3. Inspect the underlying materials

To trace a result back to the study, use the RQ README to identify the input fields and preparation rules, consult the released responses in [source_data/](source_data/README.md), and read the corresponding questions in [instruments/](instruments/README.md). Shared online-survey identifiers and recovery-method abbreviations are documented in the [analysis README](analysis/README.md).

## Expected outputs and interpretation

The notebooks report counts, percentages, descriptive summaries, statistical comparisons, and figures appropriate to each RQ. All cells should complete without errors, and numerical outputs should agree with the paper at its reported precision; figure layouts may differ. Examples of results to check include:

- **RQ1:** 26.9% (90/335) reporting access loss; 88 successful and 10 failed recovery events; and the cause and recovery-method distributions in Fig. 1.
- **RQ2:** online mean Recall of 29.5% and Precision of 52.1% across 489 participant–PM records; offline mean Recall increasing from 12.5% to 68.3% and Precision from 45.4% to 93.1%; and method-level recognition and misrecognition rates in Figs. 2 and 5.
- **RQ3:** 68.4% (225/329) reporting master-password use among classifiable responses, the creation and retention distributions in Fig. 3, and the reported forgetting and external-record comparisons.
- **RQ4:** verification of all 160 SUS totals against the item responses; within-PM SUS tests yielding p = 0.014, 0.024, 0.020, and 0.008 for Bitwarden, 1Password, Dashlane, and LastPass, respectively; ranking comparisons; and the centered SUS and within-PM distributions in Figs. 4 and 6. Pooled centered SUS means are +7.69 for logged-in-device recovery and −11.20 for emergency access.

The RQ3 notebook displays all observed creation- and retention-strategy combinations; some combinations were omitted from the paper’s Fig. 3 to fit the page layout. RQ4 centers each SUS score by subtracting that participant’s mean across all recovery methods evaluated within the same PM. Its centered comparisons should therefore be interpreted relative to participants’ within-PM evaluations. Detailed scoring, exclusions, statistical procedures, and expected outputs are documented in each RQ’s materials.

## Release and reproduction scope

- **Quantitative reproduction:** The four notebooks reproduce the quantitative analyses identified above from the bundled analysis-ready datasets. Data extraction and manual coding are documented in the RQ READMEs; the notebooks do not automatically rebuild every analysis CSV from the source responses or repeat qualitative coding.
- **Additional offline measures:** The source workbooks also release three perceived-security ratings per recovery method, overall satisfaction, and interview responses. Their presence does not imply that each field is analyzed by the RQ4 notebook, which covers SUS, operational-convenience rankings, perceived-likelihood-of-success rankings, and centered SUS comparisons. Qualitative interview coding is outside that notebook’s scope.
- **Privacy:** Individual online demographic responses are omitted from the released survey records. The separate [demographic summary](source_data/online_survey_demographics_summary.csv) provides aggregate counts without participant identifiers. The offline workbooks omit submission metadata and age and education fields; see the [source-data README](source_data/README.md) for release details.
- **Data handling:** CSV files use UTF-8 encoding. Preserve the directory structure and Unicode text when extracting or editing the artifact. Blank cells and skipped responses must be interpreted according to the dataset documentation rather than treated as zeros.
