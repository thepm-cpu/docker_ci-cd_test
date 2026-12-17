# Flask CI/CD to DigitalOcean

Push to `main`, and a Flask app is built, stored on Docker Hub and deployed to a DigitalOcean server. No manual steps.

```mermaid
flowchart LR
    A[Push to main] --> B[Build Docker image]
    B --> C[(Docker Hub)]
    C --> D[Connect to server over SSH]
    D --> E[Replace old container]
    E --> F[App on port 80]
```

## How it works

| Step | Detail |
|---|---|
| Build | `python:3.10-slim` image, runs as a non-root user |
| Tag | Each image gets `latest` and a timestamp, so every deploy can be traced |
| Deploy | Frees port 80, removes the old container, starts the exact image just built |

The whole pipeline is in [`docker-build.yml`](.github/workflows/docker-build.yml).

## Run it on your machine

```bash
docker compose up --build
```

Then open `http://localhost:5000` or `http://localhost:5000/about`.

## Set it up yourself

Change the image name `thepm002/docker_ci-cd_test` in the workflow to your own, then add these GitHub secrets:

| Secret | What it is |
|---|---|
| `DOCKER_USERNAME` | Docker Hub username |
| `DOCKER_PASSWORD` | Docker Hub access token |
| `DROPLET_IP` | Server address |
| `DROPLET_SSH_KEY` | Private SSH key for the server |

## Known limits

- The test step is a placeholder.
- The app is down for a few seconds while the container is replaced.
- It deploys as `root`. A separate deploy user would be safer.

---

Built by **Chibuzor Ossai**, DevOps and cloud engineer · [chibuzorossai.top](https://chibuzorossai.top) · [LinkedIn](https://www.linkedin.com/in/ossai-chibuzor-0859451ba) · ossaichibuzoralex@gmail.com
