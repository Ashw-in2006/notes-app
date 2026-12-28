# Contributing

## Run the app and checks
    python -m venv .venv
    .venv\Scripts\activate
    python -m pip install -r requirements.txt -r requirements-dev.txt
    python -m pytest
    flake8
    python app.py

## Branch names
Use a short name that says what the branch is for, such as `feature/about-page` or `docs/contributing`.

## Commit messages
Say what the commit does, as an order: "Add an about page". Keep it to about 50 characters, with one idea per commit.

## Pull requests
Say what changed, why, and how you checked it. Tests and flake8 must pass.

## Merging
Nobody pushes straight to `main`. Open a pull request, review the files changed, merge it, then delete the branch.