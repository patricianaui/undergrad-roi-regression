# undergrad-roi-regression

A supervised regression study predicting 5-year post-graduation median earnings (`EARN_MDN_5YR`) for U.S. Bachelor's degree programs using program major, institutional control, learning modality, campus status, cohort size, and median federal student debt.

## Repository Contents
* **`undergrad_roi_regression.ipynb`** — Complete self-contained Jupyter Notebook containing dataset documentation, data cleaning, dataset splitting, models training and tuning, and error analysis.
* **`README.md`** — Project overview, setup instructions, and teammate workflow guide.

## How to Run
1. Open `undergrad_roi_regression.ipynb` in **Google Colab** (or a local Jupyter environment with `pandas`, `numpy`, `scikit-learn`, `matplotlib`, and `seaborn` installed).
2. Run all cells sequentially (`Runtime > Run all`). The first code cell automatically downloads the dataset (`Most-Recent-Cohorts-Field-of-Study.csv`) via `gdown`—no manual CSV upload is required.

## Team GitHub Workflow (For Members)
* **Commit incrementally using your own GitHub account:** Every member's individual contribution is graded via this repository's commit history.
* **How to push from Colab:** Go to **File > Save a copy in GitHub**, select this repository, and write a clear commit message (see **Commit Convention** below for guidelines). Coordinate in group chat before pushing so you do not overwrite a teammate's edits.

## Commit Convention
To keep our project history clean and readable, please format all commit messages using the **Conventional Commits** structure: 
> ### `<type>(<scope>): <short description>`.
1. **Type**: Choose the type that best describes your change: `feat` for a new feature, `fix` for a bug fix or error correction, `docs` for documentation, `refactor` for code cleanup or restructuring without changing behavior, `style` for formatting, spacing, or lint fixes with no logic changes, `chore` for maintenance, dependencies, or updates.
2. **Scope**: Put the affected file, module, or notebook section in parentheses, such as `(section 4)` or `(dataset)`.

## Group Members
* Naui, Patricia — Project Lead, Dataset Cleaning & Preprocessing, Compliance (Sections 1–4, 8)
* Liberato, Enzo — Data Splitting & Models Analysis (Sections 5, 7)
* Medina, Rhyss — Regression Model A Training, Tuning, Verification (Section 6A)
* Montes, Luis — Regression Model B Training, Tuning, Comparison (Section 6B)
