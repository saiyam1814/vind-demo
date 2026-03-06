# vind-demo

Sample application demonstrating CI/CD with [vind](https://github.com/loft-sh/vind) (vCluster in Docker).

## What's here

- Kubernetes manifests in `k8s/`
- GitHub Actions E2E workflow using [setup-vind](https://github.com/loft-sh/setup-vind)

## Local Development

```bash
# Create a vind cluster
vcluster use driver docker
vcluster create dev

# Deploy
kubectl apply -f k8s/deployment.yaml

# Verify
kubectl get pods
kubectl get svc
```

## CI/CD

The `.github/workflows/e2e.yaml` workflow:
1. Creates a vind cluster using `loft-sh/setup-vind@v1`
2. Deploys the app from `k8s/deployment.yaml`
3. Verifies 3 replicas are running
4. Tests service connectivity
