deactivate

Remove-Item -Recurse -Force venv

py -m venv venv

.\venv\Scripts\Activate.ps1

python --version
where.exe python

python -m pip install --upgrade pip
python -m pip install -r requirements.txt

python -m uvicorn main:app --reload --port 8000