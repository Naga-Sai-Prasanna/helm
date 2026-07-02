# Helm Chart

A Helm chart for packaging and deploying an application to Kubernetes, with environment-specific value overrides for `dev` and `prod`.

## Repository Structure

```
helm/
├── Chart.yaml               # Chart metadata (name, version, description)
├── values.yaml               # Default values used to render templates
└── templates/
    ├── deployment.yaml        # Deployment template
    ├── service.yaml           # Service template
    ├── values-dev.yaml        # Dev environment value overrides
    └── values-prod.yaml       # Prod environment value overrides
```

> ⚠️ **Note:** `values-dev.yaml` and `values-prod.yaml` currently live inside `templates/`. Helm renders **every** file in `templates/` as a Kubernetes manifest by default, so files meant purely as value overrides don't belong there — Helm will try to template and apply them as manifests, which will likely fail or produce unwanted objects. Standard convention is to keep them at the **chart root**, alongside `values.yaml`:
> ```
> helm/
> ├── Chart.yaml
> ├── values.yaml
> ├── values-dev.yaml
> ├── values-prod.yaml
> └── templates/
>     ├── deployment.yaml
>     └── service.yaml
> ```
> Move them out of `templates/` before deploying, then reference them with `-f` as shown below.

## Prerequisites

- A running Kubernetes cluster
- `kubectl` configured to point at the target cluster
- [Helm 3](https://helm.sh/docs/intro/install/) installed locally

## Usage

### Lint the chart
Validate the chart structure and template syntax before deploying:
```bash
helm lint .
```

### Render templates locally (dry run)
See the exact manifests Helm would generate, without applying anything:
```bash
helm template myrelease . -f values-dev.yaml
```

### Install — Dev
```bash
helm install myrelease-dev . -f values-dev.yaml -n <namespace> --create-namespace
```

### Install — Prod
```bash
helm install myrelease-prod . -f values-prod.yaml -n <namespace> --create-namespace
```

### Upgrade an existing release
```bash
helm upgrade myrelease-dev . -f values-dev.yaml -n <namespace>
```

### Preview an upgrade's diff (requires the `helm-diff` plugin)
```bash
helm diff upgrade myrelease-dev . -f values-dev.yaml -n <namespace>
```

## Verifying the Deployment

```bash
helm list -n <namespace>
helm status myrelease-dev -n <namespace>
kubectl get deployment,svc -n <namespace>
```

## Rollback

```bash
helm history myrelease-dev -n <namespace>
helm rollback myrelease-dev <revision> -n <namespace>
```

## Uninstall

```bash
helm uninstall myrelease-dev -n <namespace>
```

## Customizing Values

Override any value at install/upgrade time with `--set`, in addition to or instead of a values file:
```bash
helm install myrelease-dev . -f values-dev.yaml --set image.tag=1.5.0 -n <namespace>
```

## Notes

This README was generated from the chart's file listing. Once you share the contents of `Chart.yaml`, `values.yaml`, `deployment.yaml`, and `service.yaml`, I can fill in the actual chart name/version, configurable values (image repo/tag, replica count, resource limits, service type/port, etc.), and fix the `templates/` structure note above if it's intentional rather than a mistake.