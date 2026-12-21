# RQ3: Master-password practices

## Overview

This directory contains the analysis-ready data and Jupyter Notebook used to reproduce the quantitative analyses for RQ3 in the paper:

> *How do users manage their master passwords?*

The materials cover master-password use, creation and retention strategies, forgetting, external records, warning recall, and coordination across multiple password managers. The bundled CSV file contains the participant-level data used for the RQ3 analyses. The notebook uses these data to reproduce the quantitative results listed below from Section V-C and to generate complete versions of Fig. 3a and Fig. 3b.

## Contents

```text
rq3/
├── README.md
├── rq3.ipynb
└── data/
    └── master_password_practices.csv
```

## Requirements

- Python 3.10 or later
- Jupyter Notebook support in Visual Studio Code or another Jupyter-compatible environment
- `ipykernel`
- `pandas`
- `matplotlib`
- `scipy`

## Installation

Using the Python interpreter that will run the Notebook, install the required packages:

```powershell
python -m pip install ipykernel pandas matplotlib scipy
```

On Windows, if Python 3.10 is selected through the Python Launcher:

```powershell
py -3.10 -m pip install ipykernel pandas matplotlib scipy
```

## Running the Notebook

1. Open [`rq3.ipynb`](rq3.ipynb) in JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension. Set the kernel working directory to `analysis/rq3/` within the extracted artifact.
2. Select the Python kernel for the environment where `ipykernel`, `pandas`, `matplotlib`, and `scipy` are installed.
3. Run all cells from top to bottom.

## Expected Results

Running the Notebook reproduces the reported RQ3 quantitative results, including:

- 68.4% (225/329) reporting master-password use;
- the creation-strategy results in Fig. 3a, including 45.7% (101/221) modifying a familiar password or phrase;
- the retention-strategy results in Fig. 3b, including 65.2% (146/224) relying on memory;
- 34.3% (73/213) reporting that they had forgotten a master password;
- 40.7% (50/123) reporting forgetting among participants with an external record, compared with 25.6% (23/90) among those without one;
- 46.6% (76/163) recalling a warning about the consequences of losing a master password; and
- 34.9% (117/335) reporting use of more than one password manager, with the Q15 breakdown among 75 classifiable responses.

The notebook plots show all observed strategy combinations for Q11 and Q12. Some combinations are omitted from Fig. 3a and Fig. 3b in the paper to fit the page layout; these omissions affect only the figures, not the reported statistics.

## Data and Reproducibility Notes

- The CSV file uses UTF-8 encoding and a relative, package-contained path.
- The dataset contains 335 rows, one row per participant, and is derived from the released [online survey responses](../../source_data/online_survey.csv).
- Q11 and Q12 are multiple-selection questions. The released dataset stores selections using the survey's Unicode multiple-selection delimiter; the notebook decodes that delimiter directly.
- `Other`, blank values, `(pass)`, and `No answer.` are handled according to the question-specific denominator rules described in the notebook.
- An external record includes a digital note or document, a paper record, storage in another password manager, or entrusting the password to another person.
- Association analyses use Pearson's chi-squared test without continuity correction, consistent with the paper's reported test format.
- See the [analysis README](../README.md) for shared field definitions.

## Datasets

[`master_password_practices.csv`](data/master_password_practices.csv) contains one row per participant (335 rows) and is the only input to the RQ3 notebook. It retains the released [online survey responses](../../source_data/online_survey.csv) for the columns below, with simplified wording for the original Q11 and Q12 options.

### Data Format

| Column | Survey question | Meaning |
| --- | --- | --- |
| `pm_reported` | Q1 | Password managers reported by the participant. See the Possible Values section. Multiple selections are separated by the survey's multiple-selection delimiter. |
| `pm_count` | Q1 | Number of distinct password managers reported by the participant. See the Possible Values section. |
| `access_loss` | Q3 | Whether the participant experienced access loss. Uses the original survey response. |
| `recovery_outcome` | Q5 | Outcome of the recovery attempt. Uses the original survey response. |
| `master_password_use` | Q9 | Whether the participant uses a master password and how often they enter it. Uses the original survey response. |
| `warning_recalled` | Q10 | Whether the participant recalled a warning about forgetting the master password. Uses the original survey response. |
| `creation_strategies` | Q11 | Master-password creation strategies. See the Possible Values section. |
| `retention_strategies` | Q12 | Master-password retention strategies. See the Possible Values section. |
| `manual_entry_frequency` | Q13 | How often the participant manually enters the master password. Uses the original survey response. |
| `change_frequency` | Q14 | How often the participant changes the master password. Uses the original survey response. |
| `multiple_pm_management` | Q15 | How the participant manages master passwords across multiple password managers. Uses the original survey response. |
| `forgot_master_password` | Q16 | Whether the participant has forgotten the master password. Uses the original survey response. |
| `forget_count` | Q17 | How many times the participant has forgotten the master password. Uses the original survey response. |
| `most_recent_forgetting` | Q18 | When the participant most recently forgot the master password. Uses the original survey response. |

### Possible Values

The tables below describe the values present in the released CSV. `(pass)` means the question was skipped. For multiple-selection fields, the tables list individual options, not every combination of options.

#### `pm_reported` (Q1)

| Value | Meaning |
| --- | --- |
| `Third-party password managers` with product details | The participant reported one or more standalone password managers. |
| `Browser-integrated password managers` with product details | The participant reported one or more password managers built into a browser. |
| `Operating-system-integrated password managers` with product details | The participant reported one or more password managers built into an operating system. |

Each selected category is followed by the participant's product details in brackets.

#### `pm_count` (Q1)

| Value | Meaning |
| --- | --- |
| Integer | Number of distinct password managers reported by the participant. |

#### `creation_strategies` (Q11)

| Value | Meaning |
| --- | --- |
| `Started from a familiar password and modified it with a rule` | Started from a familiar password and modified it with a rule (e.g., added symbols/numbers, changed capitalization, added a suffix/prefix). |
| `Used personal information` | Used personal information (or part of it), such as names, birthdays, or phone numbers (yours or someone you know). |
| `Reused an existing password` | Reused an existing password that I also use for another account/service. |
| `Randomly generated password` | Used a randomly generated password. |
| `Used a passphrase` | Used a passphrase (a sequence of words), e.g., “correct-horse-battery-staple”. |
| `Used a keyboard pattern` | Used a keyboard pattern (e.g., 1qaz2ws, asdfgh). |

#### `retention_strategies` (Q12)

| Value | Meaning |
| --- | --- |
| `Keep it in mind` | Keep it in mind. |
| `Save it in a digital note or document` | Save it in a digital note or document (e.g., Notes app, Word document, text file). |
| `Write it down on paper` | Write it down on paper (e.g., a notebook/password book). |
| `Store it in another password manager` | Store it in another password manager. |
| `Share/entrust it to a trusted person` | Share/entrust it to a trusted person. |

For Q11 and Q12, `Other` is included in the question-specific denominators and shown in the notebook plots. Blank values, `(pass)`, and `No answer.` are excluded from the analyses.

