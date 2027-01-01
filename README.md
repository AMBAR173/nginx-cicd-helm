# nginx-cicd-helm

A Jenkins CI/CD example that lints, renders, and conditionally deploys an
NGINX Helm chart to a Kubernetes namespace.

## Repository layout

```text
Jenkinsfile
helm/
  hello-nginx/
    Chart.yaml
    values.yaml
    values-dev.yaml
    templates/
      deployment.yaml
      service.yaml
```

## Prerequisites

- Jenkins with a Kubernetes-capable agent
- Helm 3
- Kubernetes credentials and cluster access on the Jenkins agent
- The Helm chart and Jenkinsfile in the repository

## Local validation

From the repository root:

```sh
helm lint helm/hello-nginx --values helm/hello-nginx/values-dev.yaml
helm template hello-nginx helm/hello-nginx \
  --namespace hello-dev \
  --values helm/hello-nginx/values-dev.yaml
```

To render and deploy with the development values:

```sh
helm upgrade --install hello-nginx helm/hello-nginx \
  --namespace hello-dev \
  --create-namespace \
  --values helm/hello-nginx/values-dev.yaml \
  --atomic \
  --timeout 5m \
  --wait
```

## Jenkins behavior

The pipeline checks out the source, lints the chart, and renders the manifests
for branch validation. It deploys to the `hello-dev` namespace only when the
branch is `develop`. Other branches run lint and template stages but skip
deployment.