# Code0 QA Assessment Submission

This folder contains the deliverables for the **Code0 VS Code Extension QA assessment**.

## Contents

- `Code0-QA-Assessment.md` — Main submission document (environment/setup, selected repository, 3–5 Code0 usage examples, scenario coverage matrix, retesting/regression notes, and summary).
- `Code0-Test-Cases.csv` — 25 meaningful test cases covering installation/configuration, core functionality, usability, reliability, error handling, and user workflows. (Open in Excel/Google Sheets; includes Expected/Actual/Status columns.)
- `Code0-Bug-Reports.csv` — Individual bug report records (defects, usability improvements, feature requests) with reproduction steps, severity/priority, and evidence references.
- `Evidence/` — Folder for screenshots/recordings referenced by the reports. (Add your own captures before submitting.)

## How to use

1. **Fill in your actual environment details** in `Code0-QA-Assessment.md` and both CSV files (OS build, exact VS Code version, exact Code0 extension version, Code0 account details if applicable).
2. **Run the tests yourself** using the steps in `Code0-Test-Cases.csv` against the selected repository (or your own chosen public repo) and update the `Actual Result`, `Status (Pass/Fail/Blocked)`, `Executed Date`, and `Notes/Evidence` columns with real observations.
3. **Capture evidence** (screenshots/recordings) for key passes/failures/bugs and save them in `Evidence/` using the suggested filenames.
4. **Confirm/adjust bug reports** in `Code0-Bug-Reports.csv`: keep only confirmed issues, update reproduction details to match what you observed, and reclassify any item as `Defect / Usability Improvement / Feature Request` as appropriate.
5. **Submit**:
   - Upload the CSVs to Google Sheets/Excel (or submit as-is).
   - Export `Code0-QA-Assessment.md` to PDF/Google Docs if required.
   - Include the evidence files.

## Notes

- The selected GitHub repository is used **only as a testing environment for Code0**. This assessment does **not** perform a separate QA assessment of the selected repository/application.
- The test cases and bug reports are written to be realistic and reproducible. Because I could not execute the VS Code extension in this environment, the `Actual Result`/`Status` fields are provided as **templates to be completed during your live test run** (and a few are marked with example observations where appropriate). Please replace them with your verified results before submission.
