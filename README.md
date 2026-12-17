# Flask container and CI demo

A minimal Flask application that returns `Hello from Flask!` at `/`. This repository demonstrates packaging the app as a Docker image and building and pushing it from GitHub Actions. The companion [Kubernetes manifests](https://github.com/ahirvishal/task-app-deploy-repo) live in a separate repository.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
flask --app app run
```

Open `http://127.0.0.1:5000/`.

## Run with Docker

```bash
docker build -t flask-app-demo .
docker run --rm -p 5000:5000 flask-app-demo
```

## CI workflow

On a push to `main`, `.github/workflows/docker.yml` checks out the repository, logs in to Docker Hub using `DOCKER_USERNAME` and `DOCKER_PASSWORD` repository secrets, then builds and pushes `vishalahir/flask-app:latest`. The workflow is a learning example; check its dependencies and image tagging before using it for production.
