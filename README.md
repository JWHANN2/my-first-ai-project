# Flask Hello World API

Minimal Flask API with one endpoint:

- `GET /` returns `Hello World`

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

Then visit `http://127.0.0.1:5000/`.

## Prepare for GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```
