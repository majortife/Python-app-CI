# Python-app-CI

A minimal Flask web application set up with AWS CodeBuild (`buildspec.yml`) for continuous integration, an AWS CodeDeploy specification (`appspec.yml`) for Linux file delivery, and a `Dockerfile` for containerized runs.

## Application

`app.py` serves a single endpoint:

- `GET /` returns `Hello, world! CI/CD works!`
- Runs on `0.0.0.0:5000`

## Repository Structure

```text
Python-app-CI/
├── .gitignore
├── app.py              # Flask application
├── appspec.yml         # AWS CodeDeploy file copy specification (Linux)
├── buildspec.yml       # AWS CodeBuild CI pipeline stages
├── Dockerfile          # Container definition for the Flask app
├── requirements.txt    # Python dependencies (flask)
└── README.md
```

## Pipeline Configuration

### AWS CodeBuild (`buildspec.yml`)
Uses spec version `0.2` with Python `3.11`:

1. **install:** Runs `pip install -r requirements.txt`.
2. **build:** Compiles `app.py` with `python -m py_compile app.py` to check syntax, then verifies the app imports cleanly with `python -c "from app import app; print('Flask app imported successfully')"`.
3. **post_build:** Logs completion (`CI pipeline completed successfully.`).
4. **artifacts:** Packages all repository files (`**/*`).

### AWS CodeDeploy (`appspec.yml`)
- Targets `linux` (`version: 0.0`).
- Copies `/` to `/home/ubuntu/python-app`.

## Running Locally

### With Python
```bash
git clone [https://github.com/majortife/Python-app-CI.git](https://github.com/majortife/Python-app-CI.git)
cd Python-app-CI
pip install -r requirements.txt
python app.py
```
The app listens on `http://127.0.0.1:5000/`.

### With Docker
```bash
docker build -t python-app-ci .
docker run -p 5000:5000 python-app-ci
```
The `Dockerfile` installs `requirements.txt`, copies the project into `/app`, exposes port `5000`, and runs `python app.py`.

## Notes
- `buildspec.yml` focuses on syntax and import verification; it does not build or push the Docker image.
- `app.py` runs Flask's built-in development server, which is intended for testing and learning rather than production traffic.
