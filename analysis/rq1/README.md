# RQ1: Access Loss and Recovery

## Overview

This directory contains the analysis-ready data and Jupyter Notebook used to reproduce the quantitative analyses for RQ1 in the paper:

> *How do users experience access loss and recovery in password managers?*

The materials cover the access-loss prevalence, causes of access loss, recovery outcomes, successful recovery methods, failed recovery categories, and the association between master-password use and access loss. The bundled CSV files extracted from the original survey responses and recovery records contain the key data for the RQ1 analyses. The notebook uses these data to reproduce the reported statistics and figures.

## Contents

```text
rq1/
├── README.md
├── rq1.ipynb
└── data/
    ├── access_loss.csv
    ├── access_loss_causes.csv
    ├── successful_recovery_events.csv
    └── failed_recovery_events.csv
```

## Requirements

- Python 3.10 or later
- Jupyter Notebook support in Visual Studio Code or another Jupyter-compatible environment
- `ipykernel`
- `matplotlib`

## Installation

Using the Python interpreter that will run the Notebook, install the required packages:

```powershell
python -m pip install ipykernel matplotlib
```

On Windows, if Python 3.10 is selected through the Python Launcher:

```powershell
py -3.10 -m pip install ipykernel matplotlib
```

## Running the Notebook

1. Open [`rq1.ipynb`](rq1.ipynb) in JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension. Set the kernel working directory to `analysis/rq1/` within the extracted artifact.
2. Select the Python kernel for the environment where `ipykernel` and `matplotlib` are installed.
3. Run all cells from top to bottom.

## Expected Results

Running the Notebook reproduces the reported RQ1 quantitative results, including:

- 26.9% (90/335) reporting access loss;
- the seven cause counts in Fig. 1a;
- Pearson's $\chi^2(1)=10.49$, $p=0.001$ for the master-password-use association;
- 80 successful-only, 8 failed-only, and 2 both recovery outcomes;
- 88 successful recovery events and 10 failed recovery events; and
- the recovery-method counts in Fig. 1b and the three failed-recovery category counts.

## Data and Reproducibility Notes

- All CSV files use UTF-8 encoding and relative, package-contained paths.
- See the [analysis README](../README.md) for shared field definitions.

## Datasets

- [`access_loss.csv`](data/access_loss.csv)

  Prepared by extracting the response identifier (`Index`) and the answers to Q3 (access loss), Q5 (recovery outcome), and Q9 (master-password use) from the released [online survey responses](../../source_data/online_survey.csv). All 335 valid responses were retained, one row per participant.

  | Field | Preparation |
  | --- | --- |
  | `access_loss` (Q3) | Kept the original `Yes` or `No` answer. |
  | `recovery_outcome` (Q5) | Recoded the three answers as `successful_only`, `failed_only`, and `both`. Responses skipped because the participant had not experienced access loss were coded as `not_applicable`. |
  | `master_password_use` (Q9) | Grouping variable for the Q3–Q9 association analysis:<br>- `uses_master_password`: regular or rare master-password use (`Yes`)<br>- `does_not_use_master_password`: no master-password use (`No`)<br>- `unclassifiable`: `Not sure`; excluded from the comparison |

- [`access_loss_causes.csv`](data/access_loss_causes.csv)

  Prepared by extracting `Index` and Q4 (causes of access loss) from the released [online survey responses](../../source_data/online_survey.csv) for the 90 participants who answered `Yes` to Q3, one row per participant.

  | Column | Meaning |
  | --- | --- |
  | `q4_response` | Original Q4 answer, including any `Other` write-in text. |
  | `other_code` | Assigned label for the `Other` write-in; blank if `Other` was not selected. For figure readability, only some `Other` codes are included as separate categories in Fig. 1a. |

  **Q4 cause coding:** Each column encodes whether the participant selected the corresponding Q4 access-loss cause. `1` = selected; `0` = not selected.

  | Column | Meaning |
  | --- | --- |
  | `Forgotten master password` | `Memorize the master password, but forget it later`. |
  | `Device failure without synced backup` | `Device failure and no cloud sync was enabled (e.g., the device was corrupted and the vault was not synced)`. |
  | `Lost password note` | `Wrote down the master password, but lost the note`. |
  | `Vault failure due to unknown error` | `Could not open the vault due to an unknown error`. |
  | `Unauthorized password change` | `Someone else (e.g., an attacker) changed the master password without authorization`. |

- [`successful_recovery_events.csv`](data/successful_recovery_events.csv)

  Prepared from the Q6 recovery-step answers in the released [online survey responses](../../source_data/online_survey.csv) and the original event-level coding for Fig. 1b. The file contains 88 successful recovery events reported by 82 participants, one row per event.

  | Column | Meaning |
  | --- | --- |
  | `event_id` | The participant’s `Index` if they reported one successful recovery event; otherwise, `Index` followed by `a`, `b`, etc. (e.g., `105a`, `105b`). |
  | `q6_recovery_steps` | Original Q6 recovery-step answer. Both rows retain the full answer when it describes two events. |

  **Q6 recovery-method coding:** Each column encodes whether the successful recovery event used the corresponding recovery method, based on the participant's Q6 response describing how they recovered access. `1` = coded for this method; `0` = not coded for this method.

  | Column | Meaning |
  | --- | --- |
  | `Email-based recovery` | Recovery via email. |
  | `SMS or phone verification` | Recovery via SMS or phone verification. |
  | `Recovery codes` | Recovery using a recovery code. |
  | `Cloud synchronization` | Recovery using cloud synchronization. |
  | `Biometric verification` | Recovery via biometric verification. |
  | `Provider-assisted recovery` | Recovery with assistance from the provider. |
  | `Assistance by others` | Recovery with help from someone other than the provider. |

- [`failed_recovery_events.csv`](data/failed_recovery_events.csv)

  Prepared from the Q7 answers in the released [online survey responses](../../source_data/online_survey.csv) for the ten participants who reported failed recovery in Q5, one row per reported failed event.

  | Column | Meaning |
  | --- | --- |
  | `event_id` | Failed-event identifier, equal to `Index` in this file. |
  | `q7_time_spent` | Reported time spent on recovery attempts. |
  | `q7_steps_tried` | Original description of the recovery steps tried. |
  | `q7_failure_reason` | Original description of the main reason for failure. |
  | `q7_consequences` | Original description of the consequences of failed recovery. |

  **Q7 failed-recovery coding:** Each column encodes whether the failed recovery event belongs to the corresponding failure category. `1` = coded for this category; `0` = not coded for this category.

  | Column | Meaning |
  | --- | --- |
  | `unavailable_or_unconfigured_prerequisite` | A required recovery prerequisite was inaccessible or had not been configured. |
  | `loss_of_credentials_or_other_data` | Stored credentials or other valuable data were lost or became inaccessible. |
  | `manual_account_remediation` | The participant tried to restore access account by account by resetting or re-entering passwords. |
