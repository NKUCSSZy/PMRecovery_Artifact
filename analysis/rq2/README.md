# RQ2: Recovery Awareness

## Overview

This directory contains the analysis-ready data and Jupyter Notebook used to reproduce the quantitative analyses for RQ2 in the paper:

> *How aware are users of available password-manager recovery methods?*

The materials cover recovery-method awareness in the online survey, awareness before and after exploration in the offline study, familiar account-recovery conventions, and the relationship between reported methods and the recovery methods supported by each PM. The bundled CSV files contain the data used for the RQ2 analyses. The notebook uses these data to reproduce the reported statistics and figures in Section V-B, Fig. 2, and Appendix C (Fig. 5).

## Contents

```text
rq2/
|-- README.md
|-- rq2.ipynb
|-- data/
    |-- online_awareness.csv
    |-- offline_awareness.csv
    |-- recovery_methods.csv
```

## Requirements

- Python 3.10 or later
- Jupyter Notebook support in Visual Studio Code or another Jupyter-compatible environment
- `ipykernel`
- `pandas`
- `matplotlib`

## Installation

Using the Python interpreter that will run the Notebook, install the required packages:

```powershell
python -m pip install ipykernel pandas matplotlib
```

On Windows, if Python 3.10 is selected through the Python Launcher:

```powershell
py -3.10 -m pip install ipykernel pandas matplotlib
```

## Running the Notebook

1. Open [`rq2.ipynb`](rq2.ipynb) in JupyterLab, Jupyter Notebook, or VS Code with the Jupyter extension. Set the kernel working directory to `analysis/rq2/` within the extracted artifact.
2. Select the Python kernel for the environment where `ipykernel`, `pandas`, and `matplotlib` are installed.
3. Run all cells from top to bottom.

## Expected Results

Running the Notebook reproduces the reported RQ2 quantitative results, including:

- the online recovery-method awareness results in Section V-B;
- the online recognition and misrecognition rates for familiar recovery methods;
- the increase in offline recovery-method awareness after exploration shown in Fig. 2; and
- the method-level recognition and misrecognition rates shown in Appendix C (Fig. 5).

## Data and Reproducibility Notes

- All CSV files use UTF-8 encoding and relative, package-contained paths.
- The online dataset contains 489 participant-PM records from 335 participants. A participant who reported multiple password managers contributes one record for each PM.
- The offline dataset contains 80 records from 40 participants: one record immediately after registration and one record after exploration for each participant.
- A method is treated as supported when its reference cell contains `V`. `O` and `S` describe conditions on that support.
- See the [analysis README](../README.md) for shared field definitions and recovery-method abbreviations.

## Datasets

- [`online_awareness.csv`](data/online_awareness.csv)

  Extracted from the online survey's Q8 recovery-awareness responses. The dataset contains 489 participant–PM records from 335 participants and 22 normalized PM names.

  | Field | Preparation |
  | --- | --- |
  | `pm_reported` | Original password manager description provided by the participant. |
  | Q8 recovery-method columns | One column for each of the eight recovery methods listed in Q8. For the password manager in that row, `1` = selected; `0` = not selected. |
  | `Other` | Original free-text response to the Q8 `Other recovery methods` option. Blank if no text was provided. |
  | `Other_code` | Recovery methods identified in the `Other` response:<br>- one or more recovery-method codes, separated by `;` when multiple methods were identified;<br>- `NoIdentifiableMethod`: text was provided, but no recovery method could be identified;<br>- blank: no `Other` text was provided. |
  | `NoMethods` | Q8 `No recovery methods` option: `1` = selected; `0` = not selected. |

- [`offline_awareness.csv`](data/offline_awareness.csv)

  Extracted and coded from the offline records' Task 1 Q1-2 and Task 2 Q2-1 answers. The dataset contains 80 records from 40 participants, with one record immediately after registration and one record after exploration for each participant.

  | Field | Preparation |
  | --- | --- |
  | `participant_phase_id` | Participant ID from the released offline workbooks, followed by `a` for the record immediately after registration or `b` for the record after exploration (e.g., `BW01a`, `BW01b`). |
  | `original_description` | Recorded response: Task 1 Q1-2 for the record immediately after registration and Task 2 Q2-1 for the record after exploration. |
  | `original_description_en` | Duplicate of `original_description`, retained for compatibility with the existing dataset schema. |
  | Recovery-method columns | Whether the participant reported each of the 13 recovery methods at that stage: `1` = reported; `0` = not reported. |
  | `Other` | Additional recovery-method descriptions extracted from the recorded offline response and not represented by the recovery-method columns. Blank if none were recorded. |
  | `Other_extra_FP` | Number of additional false positives identified in `Other` and not already captured by the recovery-method columns. |

- [`recovery_methods.csv`](data/recovery_methods.csv)

  PM-level reference data from the password-manager recovery investigation. The investigation combined reviews of vendor documentation and help-center materials with account registration and controlled hands-on testing of recovery workflows. The dataset covers the 22 password managers reported in the online survey and provides the reference set used to evaluate recovery-method awareness.

  | Field | Meaning |
  | --- | --- |
  | Recovery-method columns | Recovery-method support status for the corresponding password manager. |

  **Recovery-support status coding:**

  | Code | Meaning |
  | --- | --- |
  | `V` | Supports vault recovery. |
  | `x` | Does not support the recovery method. |
  | `O` | Requires prior user setup or activation. |
  | `S` | Requires access to a specific previously configured or authenticated device. |
  | `A` | Does not depend on access to a specific device. |

  A cell may contain multiple codes, such as `V-O-S`: the method supports vault recovery, requires prior activation, and requires access to a specific previously configured or authenticated device.
