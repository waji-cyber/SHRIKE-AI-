# Shrike — AI Personal Assistant

This repository contains `main.py`, an AI personal assistant named Shrike.

## Quick start

Prerequisites: Python 3.9+ and `pip`.

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

Run:

```bash
python main.py
```

## Notes
- The top of `main.py` contains a setup hint for packages used.
- Adjust configuration constants inside `main.py` (like `UNLOCK_CODE`, `JARVIS_NAME`) before first run.
- The default unlock code is `2503060`; change `UNLOCK_CODE` in `main.py` if you want a custom code.

## Storing API keys (recommended)

Prefer using a project `.env` file and environment variables instead of hard-coding keys in `main.py`.

- Create a `.env` file in the project root with the key:

```text
GROQ_API_KEY=your_api_key_here
```

- Ensure `.env` is ignored by git (`.gitignore` contains `.env`).

- Install `python-dotenv` and load the variable in `main.py` near the top:

```python
pip install python-dotenv

from dotenv import load_dotenv
import os
load_dotenv()
GROQ_API_KEY = os.getenv("GROQ_API_KEY", GROQ_API_KEY)
```

This keeps secrets out of source control and makes local testing easier.

## Alternative: set key in the virtualenv activation script

If you specifically want the key available only when the `.venv` is activated, add it to the venv activation script (less recommended):

- On Windows PowerShell, edit `.venv\Scripts\Activate.ps1` and add:

```powershell
$env:GROQ_API_KEY = 'your_api_key_here'
```

- On Windows (cmd), edit `.venv\Scripts\activate.bat` and add:

```bat
set GROQ_API_KEY=your_api_key_here
```

- On macOS/Linux, edit `.venv/bin/activate` and add:

```bash
export GROQ_API_KEY="your_api_key_here"
```

Notes: do not commit these edits to the repository; anyone with access to the repo should not get your keys.

## Preparing for GitHub
Initialize a local git repository and push to GitHub:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## CI
A simple GitHub Actions workflow is included at `.github/workflows/python-app.yml` that checks Python syntax on push/PR.

## License
See the `LICENSE` file.
