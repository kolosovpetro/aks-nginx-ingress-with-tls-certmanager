# AKS with NGINX Ingress and Let's Encrypt Cert Manager

This project sets up an Azure Kubernetes Service (AKS) cluster using Terraform, integrated with NGINX Ingress and Let's
Encrypt certificate management. The infrastructure and Kubernetes resources are designed for secure, automated
deployment of web applications using HTTPS and DNS automation via Cloudflare.

- https://nginx-ingress-test.razumovsky.me

## Overview

The repository includes:

- Terraform modules for AKS, networking, and supporting Azure resources.
- Helm charts for deploying:
    - NGINX Ingress Controller
    - Let’s Encrypt Issuer (via cert-manager)
- PowerShell scripts for automating DNS record creation in Cloudflare.
- Kubernetes manifests for:
    - Sample deployments and services
    - Ingress resources for routing
    - TLS certificates managed by cert-manager

## Deployment order

- terraform plan
- terraform apply
- .\Configure-Nginx-Ingress-HELM.ps1
- .\Configure-Cloudflare-Records.ps1
- .\Configure-CertManager-HELM.ps1
- .\Configure-Deployment.ps1

## Prerequisites

- Azure CLI
- Terraform
- PowerShell Core
- Helm
- kubectl

## Deployment Flow

1. Deploy infrastructure via Terraform.
2. Install NGINX Ingress Controller using Helm.
3. Set up Cloudflare credentials and run PowerShell script to create DNS A records.
4. Install cert-manager and configure a ClusterIssuer for Let’s Encrypt.
5. Deploy applications, Kubernetes services, and ingress routes with `cert-manager.io` annotations.
6. Verify TLS certificates are issued and HTTPS is enabled.

## Notes

- RBAC permissions may require up to 15 minutes to propagate in Azure.
- Ensure Cloudflare API tokens have permissions to create DNS records.
- You can monitor certificate issuance via `kubectl describe certificate`.

## DNS

- https://nginx-ingress-test.razumovsky.me
