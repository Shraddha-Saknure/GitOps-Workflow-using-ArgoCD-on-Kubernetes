# GitOps-Workflow-using-ArgoCD-on-Kubernetes
Objective: Implement GitOps by syncing Kubernetes deployment states directly from a Git repository.

Tools: K3s/Minikube, ArgoCD (Free), GitHub, Docker 

Mini Guide: 
1. Deploy ArgoCD on Kubernetes.
2. Push app deployment manifests to a Git repo.
3. Configure ArgoCD to auto-sync and deploy from Git.
4. Update versions via Git commits and observe changes.
  
Deliverables: 
1. Git repo with manifest files 
2. ArgoCD screenshots showing sync in action 
3. Video/notes explaining GitOps flow 
4. Resume line: "Implemented GitOps pipeline using ArgoCD and Kubernetes"

Implementation
1. Created Demo app for Argo CD with Deployment.yaml, service.yaml and configmap.yaml.
2. Installed Minikube and ArgoCD.
3. Exposed Port 8080 to localhost to Use ArgoCD UI Dashboard.
4. Deployed the applications using `applications/argocd-apps/demo-app-dev.yaml` and `applications/argocd-apps/demo-app-prod.yaml`.
5. Pushed The code changes to Git to Auto Sync with argoCD. Synced with the latest code commit.
6. Added development and production overlays for a multi-environment application setup.

## Validate the manifests

Render each environment locally with Kustomize (included in `kubectl`):

```powershell
kubectl kustomize applications\overlays\dev
kubectl kustomize applications\overlays\prod
```

The overlays preserve the base ConfigMap data while applying environment-specific values. Prometheus loads the Argo CD alert rules from the `prometheus-argocd-alerts` ConfigMap.

## Latest Argo CD health check

Captured on 2026-12-06 in the local Kind cluster: both applications are Healthy and Synced.

![Argo CD showing demo-app-dev and demo-app-prod as Healthy and Synced](screenshots/argocd-healthy-2026-12-06.png)

Author :
Shraddha Saknure
