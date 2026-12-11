# GitHub Issue Closure in pandas, NumPy, and Matplotlib

**DSCI 510 | Zhong Yuan**

This project follows 849 GitHub issues opened between January 1 and June 30, 2026 (UTC). It compares closure patterns across three Python projects and tests whether information available when an issue opens can predict closure within 30 days. Pull requests are excluded.

## Run the saved analysis

Download the repository with both `Notebook/` and `data/`. The saved analysis runs offline without a GitHub token. The tested environment used Python 3.13.5 on Windows and VS Code with the Python and Jupyter extensions.

From the repository root, run these commands in PowerShell.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

On macOS or Linux, use `python3.13 -m venv .venv` and `.venv/bin/python -m pip install -r requirements.txt`.

1. Open the repository folder in VS Code and select the Python interpreter in `.venv` as the notebook kernel.
2. Open [issue_analysis.ipynb](Notebook/issue_analysis.ipynb) and choose **Run All** to generate the tables, figures, and model evaluation.
3. To inspect the saved records and quality checks, run [data_collection.ipynb](Notebook/data_collection.ipynb) with both fetch settings left at `False`. This step is optional. It reads the saved JSON without rewriting the CSV files.

## Interactive issue explorer

Open [issue_analysis.ipynb](Notebook/issue_analysis.ipynb) in VS Code or Jupyter. To explore the saved data without training the model, run the first three code cells in order. The controls appear below the third code cell, before Q1. The explorer runs entirely inside the notebook.

1. Choose a **Repository**. Changing repositories refreshes the available labels and clears the previous label selection.
2. Set **Start (UTC)** and **End (UTC)**. Both dates are included and refer to when issues were opened.
3. Choose a **Label** or select **No labels** for unlabeled issues. Select **Reset** to restore all 849 issues.

The summary updates automatically with total, closed and open counts, closure share, and median days to closure. It also lists up to 10 of the most recently opened matches. Each issue counts once, even if it has several labels. The median excludes open issues and invalid durations. Filters leave the four analyses and their exported results unchanged.

**Try it.** Select the `pandas-dev/pandas` repository and the `Docs` label with the full date range. The saved snapshot contains 54 matching issues, 49 closed and 5 open, with a 90.7% closure share and a median of 6.70 days.

**If the controls do not appear**, check that the selected kernel uses the environment where you installed [requirements.txt](requirements.txt), including `ipywidgets`. Restart the kernel and rerun the first three code cells. You can also edit and run the fourth code cell to filter directly with `explore_issues()`. Its example output is independent of the live controls.

## Research questions and results

1. How do issue volume and the share closed by November 18, 2026 differ across repositories?
2. How long did closed issues take to close?
3. How do closure rates and durations vary among the eight most frequent labels in each repository?
4. Can a model predict at least one closure within 30 days, even if the issue later reopens?

| Repository | Issues | Closed at collection | Closure rate | Median days to close |
| --- | ---: | ---: | ---: | ---: |
| [pandas](https://github.com/pandas-dev/pandas) | 362 | 304 | 84.0% | 11.06 |
| [NumPy](https://github.com/numpy/numpy) | 252 | 195 | 77.4% | 3.01 |
| [Matplotlib](https://github.com/matplotlib/matplotlib) | 235 | 162 | 68.9% | 3.93 |

pandas had the highest closure rate and the longest median time to close. Medians include only closed issues with valid durations. Earlier issues had more time to close, and a closure can represent a duplicate or a declined request. Labels reflect the collection date and can overlap.

For the prediction task, the notebook reconstructs original titles from rename events and uses closure events to define the outcome. It compares a PyTorch multilayer perceptron with a baseline that predicts each repository's historical closure rate. On 163 test issues, the selected model achieved higher accuracy at a 0.5 threshold (74.23% vs. 69.33%), while the baseline ranked issues better by ROC-AUC (0.640 vs. 0.533).

## Required data files

Both notebooks use `RUN_NAME = '20261118T085917_431441Z'`. Keep these paths relative to the repository root, replacing `<run>` with that identifier.

| Path | Purpose |
| --- | --- |
| `data/<run>/manifest.json` | Collection status, date range, and quality checks |
| `data/<run>/selected_issues.json` | Input for offline cleaning in the collection notebook |
| `data/<run>/processed/issues.csv` | One row per issue for the analysis |
| `data/event_history/<run>/` | One JSON file per issue, required for question 4 |

The collection notebook also saves raw API pages and five additional CSV tables during a fresh collection. The analysis reads only the issue CSV and event histories.

## Collect fresh data

The collector uses the [GitHub Issues API](https://docs.github.com/en/rest/issues/issues) and [issue events API](https://docs.github.com/en/rest/issues/events). A fresh run can take time because each issue requires a separate event request and GitHub may limit request rates.

1. Ensure the repository root contains a `data/` directory. Create it before running the first cell if you downloaded only the notebooks.
2. For authenticated requests, copy `.env.example` to `.env` in the repository root and set `GITHUB_TOKEN` to your own token, or enter it at the hidden prompt. Keep `.env` out of Git.
3. Set the switches in the first code cell of the collection notebook and run all cells.

| FETCH_NEW_DATA | FETCH_EVENTS | Action |
| --- | --- | --- |
| False | False | Read the selected snapshot offline |
| True | False | Collect issues and export tables only |
| False | True | Download missing event histories for the selected snapshot |
| True | True | Collect a new snapshot and its event histories |

Each fresh collection creates a timestamped directory. Copy its name from the **Data source** output into `RUN_NAME` in the analysis notebook before using the new data. To resume an interrupted event download, set the collection notebook's `RUN_NAME` to that same name and use `False` and `True`, respectively.

A completed issue manifest does not guarantee that event downloads finished. Keep the original snapshot to reproduce the reported results. Issue states, labels, and titles can change between runs.
