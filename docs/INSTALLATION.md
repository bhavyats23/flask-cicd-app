# Installation Guide

## Prerequisites
- Python 3.11+
- Git
- Docker Desktop
- A GitHub account

## Local Setup

1. Clone the repository:
git clone https://github.com/bhavyats23/flask-cicd-app.git
cd flask-cicd-app

2. Create and activate a virtual environment:
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Mac/Linux

3. Install dependencies:
pip install -r requirements.txt

4. Run the app:
python app.py

5. Visit `http://localhost:5000` in your browser.

## Running Tests
pytest tests/

