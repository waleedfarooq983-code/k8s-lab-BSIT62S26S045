@'
# k8s-lab-BSIT62S26S045

**Name:** Waleed Farooq  
**Roll number:** BSIT62S26S045  
**GitHub username:** waleedfarooq983-code

## Files in this repository

- `index.html` - web page showing name and roll number
- `Dockerfile` - builds nginx image serving `index.html`
- `k8s/deployment.yaml` - Deployment with 3 replicas
- `k8s/service.yaml` - Service exposing port 80
- `.github/workflows/build.yml` - GitHub Actions workflow that builds the Docker image on push

## How to run

```bash
docker build -t myweb:1.0 .
kind create cluster --name labbsit62s26s045
kind load docker-image myweb:1.0 --name labbsit62s26s045
kubectl apply -f k8s/
kubectl get nodes
kubectl get pods
kubectl port-forward service/webbsit62s26s045 8083:80