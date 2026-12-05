# FileShield

Educational static file threat analyzer. It checks files as data and never executes uploaded content.

## Features

- 25 MB upload limit, file hashes, heuristic 0-100 score, and coverage notes
- Built-in YARA-X rules for selected PDF, Office, PE, and PowerShell indicators
- Bounded in-memory ZIP member scanning
- Best-effort PDF and Office macro/embedded-content sanitization
- Random Forest and SHAP explanation demo

## Run on Windows

1. Install Python 3.14.
2. In this repository folder run `python -m venv .venv`, then `.venv\Scripts\activate`.
3. Run `python -m pip install -r requirements.txt`.
4. Run `python start_fileshield.py` and open `http://127.0.0.1:5000`.

To try the YARA demo, scan `samples/yara_demo.txt` from the source bundle. It is plain text for scanning only; do not run it.

## ML/SHAP note

Without `data/ml_training.csv`, the demo model uses synthetic examples made from FileShield indicators. This shows the SHAP workflow only; its prediction is not validated malware-detection accuracy.

## Limitations

This is an educational static analyzer, not antivirus software. YARA may produce false positives, a low score does not prove safety, archive inspection is bounded, and sanitization is best effort. Keep the Flask server local.

Download `FileShield_Submission.zip` above for the complete project source bundle.
