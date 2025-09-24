This document provides instructions on how to use the Helm chart to deploy the CosmosReplication application to a Kubernetes cluster.

The CosmosReplication Helm chart is used to deploy the Cosmos DB replication and estimator services. It provides a flexible way to configure and manage the application in a Kubernetes environment.

## Chart Details

* **Chart Name:** `cosmosreplication`
* **Chart Version:** `0.1.0`
* **Application Version:** `0.0.7`

## Prerequisites

* Kubernetes 1.16+
* Helm 3.2.0+
* A running Kubernetes cluster
* A secret named `cosmosreplication-secrets` in the same namespace with the following keys:
  * `APPLICATIONINSIGHTS_CONNECTION_STRING`: The connection string for Azure Application Insights.
  * `COSMOSDB_CONNECTION_STRING`: The connection string for the Cosmos DB account.

## Installation

To install the chart with the release name `my-release`:

```bash
helm install my-release <path-to-chart> -f values.yaml
```

You can also provide your own `values.yaml` file to customize the configuration.

## Configuration

The following table lists the configurable parameters of the CosmosReplication chart and their default values.

### Global Settings

| Parameter | Description | Default |
| --- | --- | --- |
| `replicaCount` | Number of replicas for the replication processor. | `2` |
| `imagePullSecrets` | Secrets for pulling an image from a private repository. | `[]` |
| `nameOverride` | Override the chart name. | `""` |
| `fullnameOverride` | Override the full name of the release. | `""` |
| `serviceAccount.create` | Specifies whether a service account should be created. | `true` |
| `serviceAccount.automount` | Automatically mount a ServiceAccount's API credentials. | `true` |
| `serviceAccount.annotations` | Annotations to add to the service account. | `{}` |
| `serviceAccount.name` | The name of the service account to use. | `""` |
| `podAnnotations` | Annotations to add to the pods. | `{}` |
| `podLabels` | Labels to add to the pods. | `{}` |
| `podSecurityContext` | Security context for the pods. | `{}` |
| `securityContext` | Security context for the containers. | `{}` |
| `resources` | CPU/memory resource requests and limits. | `{}` |
| `nodeSelector` | Node labels for pod assignment. | `{}` |
| `tolerations` | Tolerations for pod assignment. | `[]` |
| `affinity` | Affinity for pod assignment. | `{}` |
| `volumes` | Additional volumes on the output Deployment definition. | `[]` |
| `volumeMounts` | Additional volumeMounts on the output Deployment definition. | `[]` |

### Replication Processor Settings

| Parameter | Description | Default |
| --- | --- | --- |
| `image.repository` | Image repository for the replication processor. | `goyalvaibhav/cosmosreplication` |
| `image.pullPolicy` | Image pull policy. | `IfNotPresent` |
| `image.tag` | Image tag. | `""` |
| `appSettings` | Application configuration that will be serialized to `appsettings.json`. | See `values.yaml` |
| `service.type` | Service type. | `ClusterIP` |
| `service.port` | Service port. | `80` |
| `ingress.enabled` | Enable ingress. | `false` |
| `ingress.className` | Ingress class name. | `""` |
| `ingress.annotations` | Ingress annotations. | `{}` |
| `ingress.hosts` | Ingress hosts. | `[{"host": "chart-example.local", "paths": [{"path": "/", "pathType": "ImplementationSpecific"}]}]` |
| `ingress.tls` | Ingress TLS configuration. | `[]` |
| `livenessProbe` | Liveness probe configuration. | `{"httpGet": {"path": "/healthz/live", "port": "http"}}` |
| `readinessProbe` | Readiness probe configuration. | `{"httpGet": {"path": "/healthz/ready", "port": "http"}, "timeoutSeconds": 5}` |
| `startupProbe` | Startup probe configuration. | `{"httpGet": {"path": "/healthz/startup", "port": "http"}, "initialDelaySeconds": 20, "timeoutSeconds": 5}` |

### Replication Estimator Settings

| Parameter | Description | Default |
| --- | --- | --- |
| `estimator.enabled` | Enable the replication estimator. | `true` |
| `estimator.replicaCount` | Number of replicas for the replication estimator. | `2` |
| `estimator.image.repository` | Image repository for the replication estimator. | `goyalvaibhav/cosmosreplication-estimator` |
| `estimator.image.pullPolicy` | Image pull policy. | `IfNotPresent` |
| `estimator.image.tag` | Image tag. | `""` |
| `estimator.appSettings` | Application configuration for the estimator. | See `values.yaml` |
| `estimator.ingress.enabled` | Enable ingress for the estimator. | `false` |
| `estimator.ingress.className` | Ingress class name for the estimator. | `""` |
| `estimator.ingress.annotations` | Ingress annotations for the estimator. | `{}` |
| `estimator.ingress.hosts` | Ingress hosts for the estimator. | `[{"host": "chart-example.local", "paths": [{"path": "/", "pathType": "ImplementationSpecific"}]}]` |
| `estimator.ingress.tls` | Ingress TLS configuration for the estimator. | `[]` |
| `estimator.livenessProbe` | Liveness probe configuration for the estimator. | `{"httpGet": {"path": "/healthz/live", "port": "http"}}` |
| `estimator.readinessProbe` | Readiness probe configuration for the estimator. | `{"httpGet": {"path": "/healthz/ready", "port": "http"}}` |
| `estimator.startupProbe` | Startup probe configuration for the estimator. | `{"httpGet": {"path": "/healthz/startup", "port": "http"}}` |

## Example `values.yaml`

Here is an example of a `values.yaml` file that can be used to configure the chart for a local development environment.

```yaml
image:
  repository: ghcr.io/cosmosreplication/cosmosreplication

resources:
  limits:
    cpu: 100m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 128Mi

securityContext:
  readOnlyRootFilesystem: true
  runAsNonRoot: true

env:
  - name: APPLICATIONINSIGHTS_CONNECTION_STRING
    valueFrom:
      secretKeyRef:
        name: cosmosreplication-secrets
        key: APPLICATIONINSIGHTS_CONNECTION_STRING
  - name: ReplicationConfiguration__CosmosAccounts__0__ConnectionString
    valueFrom:
      secretKeyRef:
        name: cosmosreplication-secrets
        key: COSMOSDB_CONNECTION_STRING

appSettings:
  ReplicationConfiguration:
    Name: "MyReplication"
    CosmosAccounts:
      - AccountName: "cosmos-vgoyal"
    ContainerReplications:
      - SourceAccount: "cosmos-vgoyal"
        SourceDatabase: "sourcedb"
        SourceContainer: "families"
        DestinationAccount: "cosmos-vgoyal"
        DestinationDatabase: "targetdb"
        DestinationContainer: "families"
        LeaseAccount: "cosmos-vgoyal"
        LeaseDatabase: "leasedb"
        LeaseContainer: "leasecontainer"
        BatchSize: 10
        MaxItemCount: 50

estimator:
  image:
    repository: ghcr.io/cosmosreplication/cosmosreplication-estimator
```
