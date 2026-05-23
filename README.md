# Microservices on Linode Kubernetes Engine

Deploy the [Google Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) sample application to **Linode Kubernetes Engine (LKE)** using **Helm** charts and **Helmfile** for release orchestration.

## Architecture

```mermaid
flowchart TB
    subgraph ingress["External access"]
        User([User])
    end

    subgraph lke["LKE cluster"]
        FE[frontend-service<br/>LoadBalancer]

        subgraph backend["Backend microservices"]
            PC[product-catalog-service]
            CUR[currency-service]
            CART[cart-service]
            REC[recommendation-service]
            SHIP[shipping-service]
            CHK[checkout-service]
            PAY[payment-service]
            EMAIL[email-service]
            AD[ad-service]
        end

        REDIS[(redis-cart-service)]
    end

    User --> FE
    FE --> PC
    FE --> CUR
    FE --> CART
    FE --> REC
    FE --> SHIP
    FE --> CHK
    FE --> AD

    REC --> PC
    CHK --> PC
    CHK --> SHIP
    CHK --> PAY
    CHK --> CUR
    CHK --> CART
    CHK --> EMAIL
    CART --> REDIS
```

| Service | Role |
| --- | --- |
| **frontend-service** | Web UI; exposed via LoadBalancer |
| **product-catalog-service** | Product listings |
| **currency-service** | Currency conversion |
| **cart-service** | Shopping cart (backed by Redis) |
| **recommendation-service** | Product recommendations |
| **shipping-service** | Shipping quotes |
| **checkout-service** | Order placement orchestration |
| **payment-service** | Payment processing |
| **email-service** | Order confirmation emails |
| **ad-service** | Contextual ads |
| **redis-cart-service** | Cart persistence |

## Prerequisites

- An LKE cluster and `kubectl` configured for it
- [Helm](https://helm.sh/) 3.x
- [Helmfile](https://github.com/helmfile/helmfile)

## Deploy

From the repository root, install or upgrade all releases:

```bash
helmfile sync
```

This applies the Redis chart and every microservice defined in `helmfile.yaml`, using per-service values under `values/`.

To remove releases:

```bash
helmfile destroy
```

## Repository layout

```
charts/
  microservice/   # Shared chart for application services
  redis/          # Redis for cart storage
values/           # Per-service Helm values
helmfile.yaml     # Release definitions
```

Individual services can also be installed with Helm directly; see `config.yaml` for examples.

## Notes

- Images are pulled from `gcr.io/google-samples/microservices-demo` (demo version `v0.8.0`).
- After deploy, get the storefront URL: `kubectl get svc frontend-service`
