## DNS

- https://nginx-ingress-test.razumovsky.me

## Deployment order

- terraform plan
- terraform apply
- .\Configure-Nginx-Ingress-HELM.ps1
- .\Configure-Cloudflare-Records.ps1
- .\Configure-CertManager-HELM.ps1
- .\Configure-Deployment.ps1
