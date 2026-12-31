![CI](https://github.com/Ashw-in2006/notes-app/actions/workflows/ci.yml/badge.svg)

# Notes app: Workora DevOps starter

A small Python web app for Workora DevOps Tasks 1 to 6. It keeps short notes and counts visits.
It is made up for practice.

## Run it on your computer

You need Python 3.10 or newer.

```
python -m venv .venv
.venv\Scripts\activate            (Windows)
source .venv/bin/activate         (Mac or Linux)
pip install -r requirements.txt -r requirements-dev.txt
python app.py
```

Then open http://localhost:8000

## Check it

```
pytest
flake8
```

Both should pass before you change anything.

## Routes

| Route | What it does |
|---|---|
| `GET /` | Home page |
| `GET /health` | Returns `{"status": "ok"}` and whether Redis is connected |
| `GET /version` | Returns the release number from `APP_VERSION` |
| `GET /visits` | Adds one to the visit counter and shows it |
| `GET /api/notes` | Lists all notes |
| `POST /api/notes` | Adds a note: `{"text": "Buy milk"}` (1 to 200 characters) |
| `GET /api/notes/<id>` | Shows one note |
| `DELETE /api/notes/<id>` | Deletes a note |

Try it from a second terminal:

```
curl -X POST -H "Content-Type: application/json" -d "{\"text\": \"Buy milk\"}" http://localhost:8000/api/notes
curl http://localhost:8000/api/notes
```

Notes are kept in memory, so they disappear when the app restarts. That is on purpose: the
visit counter is the part you make permanent with Redis in Task 3.

## Settings

The app reads its settings from environment variables:

| Variable | Default | Used for |
|---|---|---|
| `PORT` | `8000` | The port the app listens on |
| `APP_VERSION` | `dev` | The release number shown on `/version` (Task 4) |
| `REDIS_URL` | not set | For example `redis://redis:6379/0`. Without it, visits are counted in memory (Task 3) |

## What is not here yet

- No `Dockerfile`, `.dockerignore` or `compose.yaml` (Task 3)
- No release workflow yet (Task 4)
- No Kubernetes or Terraform files (Tasks 5 and 6)

You write these yourself. Never commit passwords, tokens or a real `.env` file.

## Team workflow

- [PR 1](https://github.com/Ashw-in2006/notes-app/pull/1): added the About page, its test and a PR template.
- [PR 2](https://github.com/Ashw-in2006/notes-app/pull/2): changed the home heading for teams.
- [PR 3](https://github.com/Ashw-in2006/notes-app/pull/3): changed the heading for students and resolved the conflict.
- [PR 4](https://github.com/Ashw-in2006/notes-app/pull/4): added the contributing guide.

PR 2 and PR 3 changed the same heading line in `app.py`. I combined them into "Workora notes app for students: team edition" because both details are useful.

## Continuous integration

Every push to main and every pull request into main runs the workflow in
`.github/workflows/ci.yml`. A pull request can only be merged when its check passes.

### What each step does

| Step | What it does, in plain words | Why it is there |
|---|---|---|
| on: push and pull_request | Starts the workflow for pushes and pull requests to main | Every change gets checked automatically |
| runs-on: ubuntu-latest | GitHub provides a fresh Linux computer | Each run starts clean |
| Check out the code | Copies the repository onto that computer | There is nothing to test without the code |
| Set up Python (with the pip cache) | Installs Python 3.13 and reuses downloaded packages | Same Python version every time, and faster installs |
| Install the packages | Installs what the app and its tests need | The new computer does not have them |
| Check the code style with flake8 | Looks for style problems and likely mistakes | Keeps the code clean and readable |
| Run the tests with pytest | Runs all the app's tests | Catches broken behaviour before merging |

### A failing run, then a passing run

- [Pull request that broke a test on purpose](https://github.com/Ashw-in2006/notes-app/pull/7)
- [The failed run](https://github.com/Ashw-in2006/notes-app/actions/runs/52915850153/job/163824056085?pr=7)
- [The passing run after the fix](https://github.com/Ashw-in2006/notes-app/actions/runs/52920615655/job/163839539401)

![Failing check](docs/failing-check.png)

I lowered the note limit to 100, so the 200-character note test failed. Restoring the limit to 200 fixed it.

### The required check

The protect-main ruleset requires the `test` check, so a pull request with a failing check cannot be merged.