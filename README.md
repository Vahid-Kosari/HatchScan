## HATCHSCAN V2.2.3 — Windows / AutoCAD 2025
#### Detection engine unchanged from V2.2.2. Use a dedicated Python 3.12 venv.
python -m pip install -r requirements.txt
python batch.py Input Reports
Review reports before applying:
python batch.py Input Reports --output Cleaned --format both
Resume a V2.2.3 batch with matching SHA256 receipts:
python batch.py Input Reports --output Cleaned --format both --resume
Conversion only (no deletion or cleaning):
python batch.py RecoveryInput --convert-only --output RecoveryOutput --format dwg
Use only reviewed cleaned DXFs in RecoveryInput. Existing outputs without V2.2.3 receipts are never adopted automatically. Conversion-only retains input DXF regardless of format. Normal dwg mode removes intermediate DXF only after successful conversion. Keep AutoCAD idle; close working drawings first. Logs: batch.log in output or reports. Failed staged DWGs are retained in hatchscan-stage-* folders. Do not delete while open in AutoCAD. Close manually if necessary. SaveAs is not blindly retried. Resume verifies receipt hashes, not visual equivalence. Live Windows COM testing required. Default region (940,133,1100,330). Reference JSON files are examples, not approvals for other files.


This conversion needs AutoCAD installed and running without any command or intruption to it.
