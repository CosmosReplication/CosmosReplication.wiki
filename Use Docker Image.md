The Docker images are built from [CosmosReplication.Host](https://github.com/CosmosReplication/CosmosReplication/blob/main/src/CosmosReplication.Host) and [CosmosReplication.Estimator.Host](https://github.com/CosmosReplication/CosmosReplication/blob/main/src/CosmosReplication.Estimator.Host) projects. This approach allows you to run CosmosReplication as a standalone service in any environment that supports Docker. It’s quick to set up and does not require you to modify your application code.

Docker Images are available at

- `cosmosreplication`: [goyalvaibhav/cosmosreplication-estimator](https://hub.docker.com/r/goyalvaibhav/cosmosreplication) and [ghcr.io/cosmosreplication/cosmosreplication](https://github.com/CosmosReplication/CosmosReplication/pkgs/container/cosmosreplication)
- `cosmosreplication-estimator`: [goyalvaibhav/cosmosreplication-estimator](https://hub.docker.com/r/goyalvaibhav/cosmosreplication-estimator) and [ghcr.io/cosmosreplication/cosmosreplication-estimator](https://github.com/CosmosReplication/CosmosReplication/pkgs/container/cosmosreplication-estimator)

Use this method if:

- You want a fast, easy setup without code changes.
- You need to run CosmosReplication as a service, possibly in a containerized infrastructure.
- You want to avoid dependency management in your application.

## Setup Replication

The published image can be run directly with `docker run` or orchestrated with `docker-compose` / `Kubernetes`

Example docker run

```bash
docker run --rm \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e ASPNETCORE_URLS="http://+:8080" \
  -v /home/you/config/appsettings.Development.json:/app/appsettings.Development.json:ro \
  -p 8080:8080 \
  ghcr.io/cosmosreplication/cosmosreplication:latest
```

Example appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "CosmosReplication": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
  "ReplicationConfiguration": {
    "Name": "MyReplication",
    "CosmosAccounts": [
      {
        "AccountName": "cosmos-vgoyal",
        "AccountEndpoint": "https://cosmos-vgoyal.documents.azure.com:443/", 
        "ConnectionString":null,
        // If AccountEndpoint is provided then Azure Entra ID is used to authenticate with Azure CosmosDb account, else provide value for ConnectionString property. AccountEndpoint is recommended.        
      }
    ],
    "ContainerReplications": [
      {
        "SourceAccount": "cosmos-vgoyal",
        "SourceDatabase": "sourcedb",
        "SourceContainer": "families",
        "DestinationAccount": "cosmos-vgoyal",
        "DestinationDatabase": "targetdb",
        "DestinationContainer": "families",
        "LeaseAccount": "cosmos-vgoyal",
        "LeaseDatabase": "leasedb",
        "LeaseContainer": "leasecontainer",
        "BatchSize": 10,
        "MaxItemCount": 50
      }
    ]
  }
}
```

### Health check endpoints

- `GET /healthz/startup` — Startup health check. It will return healthy if all cotainer replications were initialized and started.
- `GET /healthz/ready` — Readiness probe. It will return healthy if all cotainer replications were initialized and started.
- `GET /healthz/live` — Liveness probe.

## Setup Estimation

You can configure docker container to push telemetry (Logs,Traces and Metrics) to OpenTelemetry exporter endpoint or Azure Monitor/Application Insights

- To push to OpenTelemetry exporter endpoint, set `OTEL_EXPORTER_OTLP_ENDPOINT` using environment variable or appsettings.json.
- To push to Azure Monitor/Application Insights, set `APPLICATIONINSIGHTS_CONNECTION_STRING` using environment variable or appsettings.json.

Gauge metric with name `cosmosreplication.estimated_pending_changes` is published with following tags

- SourceAccount
- SourceDatabase
- SourceContainer
- TargetAccount
- TargetDatabase
- TargetContainer
- LeaseAccount
- LeaseDatabase
- LeaseContainer

The published image can be run directly with `docker run` or orchestrated with `docker-compose` / `Kubernetes`

Example docker run

```bash
docker run --rm \
  -e ASPNETCORE_ENVIRONMENT=Development \
  -e ASPNETCORE_URLS="http://+:8080" \
  -e OTEL_EXPORTER_OTLP_ENDPOINT="" \
  -v /home/you/config/appsettings.Development.json:/app/appsettings.Development.json:ro \
  -p 8080:8080 \
  ghcr.io/cosmosreplication/cosmosreplication-estimator:latest
```

Example appsettings.json

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "CosmosReplication": "Information",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
  "ReplicationConfiguration": {
    "Name": "MyReplication",
    "CosmosAccounts": [
      {
        "AccountName": "cosmos-vgoyal",
        "AccountEndpoint": "https://cosmos-vgoyal.documents.azure.com:443/", 
        "ConnectionString":null,
        // If AccountEndpoint is provided then Azure Entra ID is used to authenticate with Azure CosmosDb account, else provide value for ConnectionString property. AccountEndpoint is recommended.        
      }
    ],
    "ContainerReplications": [
      {
        "SourceAccount": "cosmos-vgoyal",
        "SourceDatabase": "sourcedb",
        "SourceContainer": "families",
        "DestinationAccount": "cosmos-vgoyal",
        "DestinationDatabase": "targetdb",
        "DestinationContainer": "families",
        "LeaseAccount": "cosmos-vgoyal",
        "LeaseDatabase": "leasedb",
        "LeaseContainer": "leasecontainer",
        "BatchSize": 10,
        "MaxItemCount": 50
      }
    ]
  }
}
```
