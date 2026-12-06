# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository implements a monitoring solution for LXD (Linux Containers) that scrapes LXD's native `/1.0/metrics` endpoint and integrates with Prometheus and Grafana via Kubernetes. It uses Helm charts for deployment, Gitea Actions for CI/CD automation, and OpenBao for secrets management.

## Architecture

The system follows this architecture:
- **Monitoring Stack**: Uses kube-prometheus-stack in the `monitoring` namespace
- **Data Source**: LXD's native `/1.0/metrics` endpoint via mTLS authentication
- **Deployment Method**: Helm chart deployed through Gitea Actions workflows
- **Secrets Management**: OpenBao (Vault) for storing kubeconfig and LXD client certificates
- **CI/CD**: Gitea Actions workflows for deploy and destroy operations

## Repository Structure

```
lxd-monitoring/
├── .gitea/
│   └── workflows/
│       ├── deploy.yaml            # Deploy workflow using OpenBao secrets
│       └── destroy.yaml           # Destroy workflow
├── helm-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── dashboards/
│   │   └── lxd-resources.json     # Grafana dashboard
│   └── templates/
│       ├── scrapeconfig.yaml      # ScrapeConfig for Prometheus
│       └── grafana-dashboard.yaml # Dashboard ConfigMap
└── README.md
```

## Key Components

### Helm Chart
- The `helm-chart/` directory contains a Helm chart that:
  - Creates a ScrapeConfig for Prometheus to fetch LXD metrics
  - Deploys a Grafana dashboard ConfigMap
- Uses values from `values.yaml` to configure the scrape target, interval, and TLS settings
- The dashboard is defined in `dashboards/lxd-resources.json`

### Gitea Workflows
- **Deploy Workflow** (`deploy.yaml`): 
  - Authenticates with OpenBao using AppRole
  - Fetches kubeconfig and LXD client certificate from OpenBao
  - Creates Kubernetes TLS secret for Prometheus to use
  - Deploys the Helm chart to the `monitoring` namespace

- **Destroy Workflow** (`destroy.yaml`):
  - Uninstalls the Helm release
  - Cleans up leftover dashboard ConfigMaps
  - Optionally deletes the LXD client certificate secret

## Common Commands

### Deployment
```bash
# Manual deployment (requires cluster access)
helm upgrade --install grafan-lxd-monitoring-direct ./helm-chart \
  --namespace monitoring --wait --timeout 3m
```

### Verification
```bash
# Check that all components exist
kubectl get secret lxd-metrics-tls -n monitoring
kubectl get scrapeconfig -n monitoring
kubectl get configmap -n monitoring -l grafana_dashboard=1

# Check Helm release status
helm list -n monitoring

# Check Prometheus targets (replace with your microk8s node IP)
curl http://<microk8s-node-ip>:30090/targets
```

### Destroy
```bash
# Manual destroy (requires cluster access)
helm uninstall grafan-lxd-monitoring-direct -n monitoring --wait
kubectl delete secret lxd-metrics-tls -n monitoring --ignore-not-found
```

## Secrets Management

The system uses OpenBao for secrets management:
- `homelab/data/microk8s` - kubeconfig for cluster access
- `homelab/data/lxd` - LXD client certificate and key for mTLS authentication
- Gitea org secrets: `VAULT_ADDR`, `VAULT_ROLE_ID`, `VAULT_SECRET_ID` for AppRole login

## Security Notes

- The setup reuses the full-access LXD client cert, so anyone who can read Secrets in `monitoring` or compromises Prometheus gets full control of LXD
- For better security, a metrics-only cert should be used instead
- The ScrapeConfig uses `insecureSkipVerify: true` because LXD's server cert is self-signed
- Never commit certificates, keys, role IDs, or secret IDs to the repository

## Key Files and Their Purpose

- `helm-chart/templates/scrapeconfig.yaml`: Defines how Prometheus should scrape LXD metrics
- `helm-chart/dashboards/lxd-resources.json`: Grafana dashboard for visualizing LXD metrics
- `.gitea/workflows/deploy.yaml`: CI/CD pipeline for deploying the monitoring solution
- `.gitea/workflows/destroy.yaml`: CI/CD pipeline for cleaning up the monitoring solution