# Datacom GitHub Actions

This repository was created for the Datacom Introduction to Cloud job simulation on Forage.

## What this project does

It contains my first GitHub Actions workflow, which runs automatically when code is pushed to the `main` branch. It can also be run manually from the Actions tab.

## Variables used

- `GREETING` — a custom environment variable defined in the workflow
- `GITHUB_ACTOR` — a built-in GitHub variable containing the username
- `GITHUB_REPOSITORY` — a built-in GitHub variable containing the repository name

## Workflow file

`.github/workflows/first-workflow.yml`
