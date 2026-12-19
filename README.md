# My Personal Website

## Overview

Personal website, built using HTML, CSS and Go.

## Run locally
### Pre requisites

- [Go](https://go.dev/doc/install)
- (Optional) [Air](https://github.com/air-verse/air)

### Installation

To run this project locally, follow these steps:

1. **Clone the repository**:
```bash
git clone https://github.com/yourusername/your-repo.git
cd your-repo
```

2. Install dependencies
```bash
go mod download
```

3. Run the application
```bash
go run main.go
# or use air
air
```

## Deployment

Pushes to `main` deploy two Helm releases in the `apps` namespace using the `rojandinc/web` chart:

- `rojandincse`: the website (`environment/values.yaml`), exposed only as a ClusterIP Service on port 80.
- `anubis`: [Anubis](https://anubis.techaro.lol) (`environment/anubis/values.yaml`), which owns the Ingress for `rojandinc.se` and `www.rojandinc.se` and proxies to the website.

Traffic flow: Cloudflare Tunnel -> Traefik -> `anubis:8080` -> `rojandincse-web:80`.

### Anubis prerequisites

Create the signing key Secret and bot policy ConfigMap once before deploying:

```bash
kubectl -n apps get secret anubis-key >/dev/null 2>&1 || \
  kubectl -n apps create secret generic anubis-key \
    --from-literal=ED25519_PRIVATE_KEY_HEX="$(openssl rand -hex 32)"

kubectl -n apps create configmap anubis-bot-policy \
  --from-file=botPolicy.yaml=environment/anubis/botPolicy.yaml \
  --dry-run=client -o yaml | kubectl apply -f -
```

After changing `environment/anubis/botPolicy.yaml`, re-apply the ConfigMap and restart Anubis:

```bash
kubectl -n apps rollout restart deployment/anubis
```
