# Halden Credit: Complaint Desk Triage

This project compares two ways to route customer complaints to one of eight desks.
It uses TF-IDF with logistic regression and a Gemini LLM router. See the
[notebook](halden_triage.ipynb) for the workflow and the [memo](memo.md) for results
and the deployment recommendation.

## Setup

1. Place the supplied `halden_data_pack` folder in the project root. The data is
   not included in Git.
2. From the project folder on macOS, create a Python environment and install the
   packages used for these results (tested with Python 3.9):

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install pandas==2.3.3 scikit-learn==1.6.1 ipykernel==6.31.0 mlflow==3.1.4
   ```

3. Put the original `eval40.csv` next to the notebook, or regenerate it with the
   **same eval key** used for the original C3 and C4 results. The key is text
   chosen by the learner, not an assigned ID or an API key. The script ignores
   case and leading or trailing whitespace; keep everything else the same.

   ```sh
   python halden_data_pack/make_eval40.py halden_data_pack/eval_pool.csv 'YOUR_EVAL_KEY' eval40.csv
   ```

   For a public repo, ask the learner or TA for the original key through the
   private course channel. For a private repo, the LMS allows the key to be
   recorded here for the grader.

## Reproduce Without Gemini Calls

**Do not click Run All.** The notebook contains live Gemini request cells.
The steps below need no API key and do not create new MLflow runs.

1. Open the notebook in VS Code with the **Python** and **Jupyter** extensions,
   select `.venv` as the kernel, and run code cells **1-8** in order, skipping the
   Markdown cell. This repeats the audit, trains the classical router, and scores
   it on the 4,000 held-out complaints. Skip cell **9** to avoid logging a duplicate run.
2. Run cell **10** to load the eval-40 and verify the desk counts. Skip cells
   **12-17**. In a temporary code cell, load the saved Gemini answers from the
   original MLflow run. The check below makes sure they match the eval-40 in the
   same order before the scores are computed.

   ```python
   from pathlib import Path

   run_id = "a4a06b047c3f449682697230a78299b2"
   artifact = next(Path("mlruns").glob(f"*/{run_id}/artifacts/gemini_eval40_answers.csv"), None)
   if artifact is None:
       raise FileNotFoundError("The original Gemini MLflow artifacts are required.")
   gemini_results = pd.read_csv(artifact)
   pd.testing.assert_frame_equal(
       gemini_results[["complaint_id", "desk"]].reset_index(drop=True),
       eval40[["complaint_id", "desk"]].reset_index(drop=True),
   )
   ```

3. Run cells **18 and 19** as numbered in the original notebook (or find them by
   `classic_eval40 = router.predict(...)` and `comparison_rows = []` if you
   inserted a cell). These compare both routers on the same 40 complaints.

## Review The Saved Evidence

- **Classical run** `8f559f3be62448d79c255d391e2b327e`: parameters, held-out accuracy
  and macro-F1, and the `confusion_matrix.csv` artifact.
- **Gemini run** `a4a06b047c3f449682697230a78299b2`: eval-40 accuracy,
  unparseable answer count, `prompt_template.txt`, and `gemini_eval40_answers.csv`.
- **C5 prompt critique**: see the C5 notes in the notebook. The exact prompts and
  responses are in `c5_evidence.json` when shared through the course-approved
  private channel. No new request is needed. The file and the complaint preview
  in notebook cell **22** contain complaint text; do not publish them publicly.

The MLflow run data is under `mlruns/`. On the machine where the runs were
created, start the viewer from the project root with:

```sh
python -m mlflow ui --backend-store-uri ./mlruns --host 127.0.0.1 --port 5001
```

Open [localhost:5001](http://127.0.0.1:5001) and select **Halden Complaint Triage**.
On a copied checkout, use the files under `mlruns/<experiment-id>/<run-id>/`
directly if the MLflow UI cannot open an artifact saved at the original location.