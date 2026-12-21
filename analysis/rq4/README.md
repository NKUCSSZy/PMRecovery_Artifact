# RQ4: Recovery-Method Comparison

## Overview

This directory contains the analysis-ready data and Jupyter Notebook used to reproduce the quantitative analyses for RQ4 in the paper:

> *How do password-manager recovery methods compare in usability?*

The materials cover SUS scores, operational convenience rankings, perceived likelihood of successful recovery rankings, and centered SUS comparisons across recovery methods. The notebook reproduces the reported results in Section V-D and Appendix D and generates versions of Fig. 4 and Fig. 6.

## Contents

```text
rq4/
├── README.md
├── rq4.ipynb
└── data/
    └── recovery_method_evaluations.csv
```

## Requirements

- Python 3.10 or later
- Jupyter Notebook support in Visual Studio Code or another Jupyter-compatible environment
- `ipykernel`
- `numpy`
- `pandas`
- `matplotlib`
- `scipy`

## Installation

Using the Python interpreter that will run the Notebook, install the required packages:

```powershell
python -m pip install ipykernel numpy pandas matplotlib scipy
```

On Windows, if Python 3.10 is selected through the Python Launcher:

```powershell
py -3.10 -m pip install ipykernel numpy pandas matplotlib scipy
```

## Running the Notebook

1. Open [`rq4.ipynb`](rq4.ipynb) in JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension. Set the kernel working directory to `analysis/rq4/` within the extracted artifact.
2. Select the Python kernel for the environment where `ipykernel`, `numpy`, `pandas`, `matplotlib`, and `scipy` are installed.
3. Run all cells from top to bottom.

## Expected Results

Running the Notebook reproduces the reported RQ4 quantitative results, including:

- SUS comparisons within each PM;
- operational-convenience ranking comparisons within each PM;
- perceived-likelihood-of-success ranking comparisons within each PM;
- centered SUS comparisons across recovery methods and their corresponding mechanisms in Fig. 4; and
- within-PM SUS distributions in Fig. 6.

## Data and Reproducibility Notes

- The CSV file uses UTF-8 encoding and a relative, package-contained path.
- The dataset contains 160 participant–method records from 40 offline-study participants. Each participant interacted with one assigned PM and evaluated all recovery methods available in that PM, with 10 participants per PM.
- Qualitative interview coding is not included in this quantitative notebook.
- See the [analysis README](../README.md) for shared field definitions and recovery-method abbreviations.

## Dataset

[`recovery_method_evaluations.csv`](data/recovery_method_evaluations.csv) contains one row per participant–method evaluation.

| Column | Meaning |
| --- | --- |
| `Index` | Participant identifier from the released offline-study workbooks. |
| `PM_name` | Assigned password manager: Bitwarden, 1Password, Dashlane, or LastPass. |
| `recovery_method` | Recovery-method abbreviation used in the source workbooks and paper. |
| `sus_01`–`sus_10` | The ten SUS item responses for the recovery method. |
| `sus_total` | Released SUS total score, checked against the ten item responses. |
| `convenience_rank` | Participant's rank for operational convenience; lower is better. |
| `expected_success_rank` | Participant's rank for perceived likelihood of successful recovery; lower is better. |
| `convenience_order_original` | Original convenience-ranking response used to calculate participant ranks. |
| `expected_success_order_original` | Original perceived-likelihood-of-success ranking response used to calculate participant ranks. |

### Ranking calculation

- Convert each participant's ordering into ranks starting at 1; lower ranks indicate better evaluations.
- If methods are tied, assign them the average of the positions they occupy. For example, `A > B, C > D` gives A = 1, B = 2.5, C = 2.5, and D = 4.
- Ignore parenthetical explanations before converting the ordering.
- For LP04's perceived-likelihood-of-success response, `Hint ≥ RB` is treated as Hint preceding RB, giving Hint rank 5 and RB rank 6.
- The ranking fields contain each participant's converted rank for the corresponding recovery method; mean ranks are calculated across the 10 participants assigned to each PM.

