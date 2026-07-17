# CI Workflow Documentation

## Overview

This project uses Jenkins to automatically build and test the application on every code push.

## Jenkins Setup

Jenkins runs as a Docker container:
docker run -d -p 9090:8080 -p 50000:50000 --name jenkins -v jenkins_home:/var/jenkins_home jenkins/jenkins:lts

Accessible at `http://localhost:9090`.

## Pipeline: `flask-cicd-ci`

- **Type:** Freestyle project
- **Source:** GitHub repo (`main` branch)
- **Trigger:** Poll SCM — checks for new commits every minute
- **Build steps:**
python3 -m venv venv
. venv/bin/activate
pip install -r requirements.txt
pytest tests/

## Workflow

1. Developer pushes code to GitHub
2. Jenkins detects the change via polling
3. Jenkins clones the latest code
4. Sets up a fresh virtual environment
5. Installs dependencies
6. Runs the test suite
7. Marks the build as passed/failed based on test results

## Branching Strategy

- `main` — stable branch, watched by Jenkins
- `develop` — integration branch for ongoing work
- `feature/*` — individual task branches, merged into `develop`, then synced to `main`