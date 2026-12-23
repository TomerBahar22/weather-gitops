# Weather Platform: GitOps

Everything Argo CD runs on the weather app's EKS cluster: the app itself, its databases, monitoring, networking and security. One root application installs all the others, so the cluster can be rebuilt from Git every day.

| Repo | Contents |
|---|---|
| [**weather-app**](https://github.com/TomerBahar22/weather-app) | the app, its Dockerfile and the Jenkins pipeline |
| [**weather-gitops**](https://github.com/TomerBahar22/weather-gitops) (this one) | Helm chart and Argo CD applications |
| [**Terraform_weather-app**](https://github.com/TomerBahar22/Terraform_weather-app) | AWS infrastructure |

## Architecture

```mermaid
flowchart LR
    jenkins[Jenkins] -- "image tag" --> git[(This repo)]
    git --> root["Argo CD<br/>root app"]
    root --> platform["Platform<br/>Gateway, ExternalDNS, Karpenter"]
    root --> security["Security<br/>Istio, Kyverno, Vault, Falco"]
    root --> monitor["Monitoring<br/>Mimir, Loki, Tempo, Grafana"]
    root --> data["Data<br/>Redis, MongoDB, PostgreSQL"]
    root --> weather[Weather ApplicationSet]
    weather -- automatic sync --> stage[stage]
    weather -- manual sync --> prod[production]
```

## Stack and design decisions

| Decision | Why |
|---|---|
| App of apps, with sync waves and retries | One manifest starts everything, and retries cover controllers that are still starting |
| Stage syncs automatically, production by hand | Every change is tried in stage, and a person decides on production |
| One chart, with a small values file per environment | Stage and production differ only in tag, host, access and environment name |
| Canary releases with Argo Rollouts | A new version rolls out in steps, and repeated success rates below 95% stop it |
| Istio ambient mesh with STRICT mTLS | Pod traffic is encrypted without sidecars. The exceptions are the load balancer and one operator webhook |
| Kyverno checks Cosign signatures | Only images signed by the pipeline can run in the app namespaces |
| Vault with KMS auto-unseal, synced by Vault Secrets Operator | Secrets stay out of Git, and nobody has to unseal it after a rebuild |
| Mimir, Loki and Tempo, collected by Alloy | Metrics, logs and traces are linked in Grafana, so a log line opens its trace |
| Gateway API with an AWS load balancer | One load balancer is shared by both environments |
| CloudNativePG with backups to S3 | The cluster is destroyed daily, so PostgreSQL is restored from backup. The database cluster itself is defined in [**Terraform_weather-app**](https://github.com/TomerBahar22/Terraform_weather-app) |

## Layout

```
root-app.yaml    installs everything in applications/
applications/    Argo CD apps: db, monitor, platform, security, weatherapp
charts/          the weather chart and a small library chart
envs/            stage and production values; Jenkins updates the image tag here
manifests/       plain YAML, one folder per app
values/          settings for third-party charts
```

## Run

This repo needs the cluster from [**Terraform_weather-app**](https://github.com/TomerBahar22/Terraform_weather-app). To reuse it, replace the repo URL (a private GitLab address), the AWS account ID, the certificate ARN, the Cosign public key and the domain with your own.

1. Install Argo CD and give it read access to the repo.
2. Create the secrets that can't be in Git, such as the database passwords.
3. Apply the root app: `kubectl apply -f root-app.yaml`

Steps 1 and 2 are done by a bootstrap script that is not published.

Useful commands:

```bash
kubectl -n argocd port-forward svc/argocd-server 8080:443   # Argo CD
kubectl -n monitoring port-forward svc/grafana 3000:80      # Grafana
```

## Tear down

Delete the Argo CD applications first, then the HTTPRoutes and the Gateway so the load balancer is removed, and then the Karpenter NodePool so its nodes are removed. Only then destroy the cluster with Terraform.

## Status

**Done:** stage and production delivery, the databases, Vault, Istio mTLS, signature checks, and metrics, logs and traces.

**Known gap:** the `WeatherAppDown` alert still watches a Deployment, but the app now runs as an Argo Rollout, so the alert needs updating.

**Planned:** persistent storage for monitoring data, which is lost at each teardown.

> This is a public copy of a private working repo, so it starts with a single commit. Account IDs, certificate IDs and IP addresses are placeholders.
