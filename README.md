# Halden Credit: Complaint Desk Triage

This project compares two ways to route customer complaints to one of eight desks.
The notebook currently covers C1: data audit and train/test split.

## Run C1

1. Place the supplied `halden_data_pack` folder next to `halden_triage.ipynb`.
2. Run these commands from the project folder on macOS:

   ```sh
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install pandas scikit-learn ipykernel
   ```

3. Open `halden_triage.ipynb` in VS Code, select `.venv` as the notebook kernel, and click **Run All**.

C1 runs locally and does not need API keys.