# Docker Setup Guide

## Prerequisites
- Docker Desktop installed and running

## Building the Image
docker build -t flask-cicd-app .

This uses the `Dockerfile` to:
- Start from a `python:3.11-slim` base image
- Install dependencies from `requirements.txt`
- Copy the application code
- Run the app via `gunicorn` (production WSGI server) on port 5000

## Running the Container
docker run -d -p 5000:5000 --name flask-container flask-cicd-app

Visit `http://localhost:5000` to confirm it's running.

## Useful Commands

| Command | Purpose |
|---|---|
| `docker ps` | List running containers |
| `docker logs flask-container` | View container logs |
| `docker stop flask-container` | Stop the container |
| `docker start flask-container` | Start it again |
| `docker rm -f flask-container` | Remove the container |

## .dockerignore

Excludes `venv/`, `__pycache__/`, `.env`, `.git/`, and `tests/` from the build context to keep the image lean.