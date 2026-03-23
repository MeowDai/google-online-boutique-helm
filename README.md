# Online Boutique Helm Charts

Helm-based Kubernetes deployment for Google Online Boutique ([microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)), with one reusable chart for stateless services and one dedicated chart for Redis.

## What This Repository Includes

- Release orchestration with helmfile.yaml
- Reusable service chart in microservice
- Redis chart in redis
- Per-service configuration files in values

## Services

- rediscart
- adservice
- cartservice
- checkoutservice
- currencyservice
- emailservice
- frontend
- paymentservice
- productcatalogservice
- recommendationservice
- shippingservice

## Prerequisites

- A running Kubernetes cluster
- kubectl configured to access that cluster
- Helm 3 installed
- Helmfile installed (recommended workflow)

## Deployment

Apply all releases:

    helmfile apply

Preview changes before apply:

    helmfile diff

Destroy all releases:

    helmfile destroy

## Verify Deployment

Check pods:

    kubectl get pods

Check services:

    kubectl get svc

Check frontend service:

    kubectl get svc frontend

If your environment does not provide an external LoadBalancer, use port-forward:

    kubectl port-forward svc/frontend 8080:80

Then open:

    http://localhost:8080

## Configuration Model

Common service defaults are defined in values.yaml.  
Each service overrides only what it needs through files in values.

Important configurable fields include:

- appName, appImage, appVersion
- appReplicas
- containerPort
- containerEnvVars
- serviceType, servicePort
- resourceLimits, resourceRequests
- livenessProbeType, readinessProbeType
- livenessHttpPath, readinessHttpPath
- livenessDelaySeconds, livenessPeriodSeconds
- readinessDelaySeconds, readinessPeriodSeconds

## Probe Behavior

- Most backend services use gRPC probes through deployment.yaml.
- frontend is configured to use HTTP probes in frontend-values.yaml.
- Redis uses exec probes in deployment.yaml.

## Charts

Microservice chart metadata: Chart.yaml  
Redis chart metadata: Chart.yaml

## Troubleshooting

Pod not becoming Ready:

    kubectl describe pod <pod-name>
    kubectl logs <pod-name>

Service communication issues:

- Confirm service DNS names match appName values.
- Confirm target ports match container ports.
- Confirm probe type matches protocol (grpc or http).

Frontend not reachable:

- Confirm frontend service type and port in frontend-values.yaml.
- Use port-forward for local clusters without external load balancers.

## Notes

This project is designed for simple, readable service-level customization while keeping deployment logic centralized in Helm templates and Helmfile orchestration.