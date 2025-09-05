# rhsso-postgres Database

This repository contains Kubernetes manifests for provisioning a PostgreSQL database.

## Resources
- Deployment: `rhsso-postgres`
- Service: `rhsso-postgres`
- Secret: `rhsso-postgres-db-secret`
- PVC: `rhsso-postgres-pvc`

## OpenShift GitOps
This repo is annotated for auto-discovery by OpenShift GitOps (Argo CD).

ArgoCD App: `rhsso-postgres-db`  
Namespace: `openshift-gitops`
