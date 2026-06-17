# kubernetes-test

A simple Kubernetes deployment example using GitHub Actions to validate manifests, build a Docker image, push it to GHCR, and update the deployment manifest with the latest image tag.

## Files included

- `deployment.yaml` - Nginx Deployment with 2 replicas
- `service.yaml` - ClusterIP Service for the Nginx deployment
- `.github/workflows/deploy.yml` - GitHub Actions workflow for CI/CD

## Local execution steps

1. Install required tools:
   - `kubectl`
   - `docker`
   - `git`

2. Build the Docker image locally:
   ```bash
   docker build -t ghcr.io/<USERNAME>/nginx-demo:latest .
   ```

3. Push the image to GitHub Container Registry (or your chosen registry):
   ```bash
   docker push ghcr.io/<USERNAME>/nginx-demo:latest
   ```

4. Apply the Kubernetes manifests:
   ```bash
   kubectl apply -f service.yaml
   kubectl apply -f deployment.yaml
   ```

## GitHub Actions execution

1. Commit the manifests and workflow to the `main` branch.
2. Push to GitHub:
   ```bash
   git add deployment.yaml service.yaml .github/workflows/deploy.yml README.md
   git commit -m "Add Kubernetes manifests and CI/CD workflow"
   git push origin main
   ```
3. GitHub Actions will run automatically on push to `main`.

## Workflow behavior

- Validates `deployment.yaml` and `service.yaml` using `kubeval`
- Builds a Docker image with `docker/build-push-action`
- Pushes the image to `ghcr.io`
- Updates `deployment.yaml` with the new image tag and pushes the change back to `main`

## Notes

- Replace `<USERNAME>` with your GitHub username or registry owner.
- Ensure `GITHUB_TOKEN` is available in the Actions environment (the default token is used).
