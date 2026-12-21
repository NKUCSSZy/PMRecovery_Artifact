# Study Data

This directory contains responses from the online survey (335 valid responses), aggregate online demographics, and records from the offline study (40 participants, 10 per PM). For exact question wording, see the [online survey](../instruments/online_survey.pdf) and the [offline study protocol](../instruments/offline-interview.pdf).

## Online survey

- [`online_survey.csv`](./online_survey.csv) contains 335 valid responses, with columns corresponding to the online survey questions. To reduce the risk of re-identification, responses to the **Personal Information** section are not released alongside individual survey answers. They are reported only as aggregate counts in [`online_survey_demographics_summary.csv`](./online_survey_demographics_summary.csv), which describes the sample without linking demographic information to individual responses.

- [`online_survey_demographics_summary.csv`](./online_survey_demographics_summary.csv) contains aggregate counts for the Personal Information questions from 335 valid online survey responses. Each row reports how many respondents fall into a category, such as an age group. The table has no participant identifiers and cannot be linked to individual responses in [`online_survey.csv`](./online_survey.csv).

| `variable` | Survey question and meaning |
| --- | --- |
| `Age` | Q19: Self-reported age range. |
| `Gender` | Q20: Self-reported gender. |
| `Education` | Q21: Highest level of education completed. |
| `IT_Proficiency` | Q22: Self-rated IT proficiency (labeled “Proficiency” in Table I of the paper). |
| `Continent` | Q23: Continent based on the respondent’s reported country or region. |

## Offline study

The offline study data are provided in four workbooks:

- [`bitwarden_interview.xlsx`](./bitwarden_interview.xlsx)
- [`1password_interview.xlsx`](./1password_interview.xlsx)
- [`lastpass_interview.xlsx`](./lastpass_interview.xlsx)
- [`dashlane_interview.xlsx`](./dashlane_interview.xlsx)

Each workbook contains the interview and questionnaire responses for one PM. See the [offline study protocol](../instruments/offline-interview.pdf) for the questions.

Recovery-method abbreviations follow the paper: `EM` = email reset, `Bio` = biometric reset, `RC` = recovery key/phrase/code, `PKey` = passkey recovery, `Assist` = assistance from a family organizer or team administrator, `RB` = roll back to an old vault, `Dev` = authorization via a logged-in device, `EA` = emergency access / trusted contacts, and `Hint` = master-password hint. The 1Password workbook spells out `Emergency Kit`, labeled `EK` in the paper.

### Column guide

| Columns | Question and values |
| --- | --- |
| `Index`, `Assigned_PM` | In-person participant ID and assigned password manager, respectively. |
| `Q3_English proficiency`, `Q4_IT proficiency` | Q3: English proficiency. Q4: IT proficiency. Both are self-reported. |
| `Q5-*` | Q5: How participants manage their passwords. For each choice, `1` means selected and `0` means not selected. |
| `Task 1 Q1-1`–`Q1-3`, `Task 2 Q2-1`–`Q2-2` | Free-text answers to the corresponding interview questions. |
| `<method>_SUS_01`–`<method>_SUS_10`, `<method>_SUS_Total` | Q7: For each recovery method, 10 item ratings (1–5) and the total SUS score (0–100). |
| `<method>_Overall_secure`, `<method>_Worry_about_unauthorized_vault_access`, `<method>_Reasonable_security-convenience_balance` | Q8: Three perceived-security ratings (1–5) for each recovery method. |
| `Task 3 Q3-1`–`Q3-5` | Post-task interview responses, including recovery-method rankings. |
| `Overall_satisfaction` | Overall satisfaction with the password manager’s recovery methods (0–100). |

The workbooks omit submission metadata and the in-person age and education fields. Blank cells are not zeros.

### System Usability Scale (SUS) scoring

For each recovery method:

1. For the positively worded items (1, 3, 5, 7, and 9), subtract 1 from each rating.
2. For the negatively worded items (2, 4, 6, 8, and 10), subtract each rating from 5.
3. Add the 10 adjusted scores.
4. Multiply the sum by 2.5 to get the SUS score (0–100).
