The NuGet package is built from the [CosmosReplication](https://github.com/CosmosReplication/CosmosReplication/blob/main/src/CosmosReplication) project. This method is ideal if you want to integrate CosmosReplication directly into your .NET application. Simply add the package to your project using NuGet, and you can start using the library with full flexibility to customize and extend its functionality as needed.

Use this method if:

- You want tight integration with your existing .NET codebase.
- You need maximum flexibility and control over configuration.
- You prefer managing dependencies through NuGet.

## Setup Replication

1. Create a new host application

    ```bash
    dotnet new web -n ReplicationServiceHost
    ```

2. Add the package to host application

    ```bash
    dotnet add package CosmosReplication
    ```

3. Define replication configuration in appsettings.json

    ```json
    {   
      "ReplicationConfiguration": {
        "Name": "MyReplication",
        "CosmosAccounts": [
          {
            "AccountName": "cosmos-vgoyal",
            "AccountEndpoint": "https://cosmos-vgoyal.documents.azure.com:443/"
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

4. Modify Program.cs

    ```csharp
    using CosmosReplication;

    var builder = WebApplication.CreateBuilder(args);

    // Add and start replication service by providing configuration section name. Optionally health check tags
    builder.Services.AddCosmosReplication("ReplicationConfiguration", ["startup", "ready"]);

    var app = builder.Build();
    app.Run();
    ```

Health check is registered with tags `startup`, `ready` and `cosmosreplication`. Health check returns healthy if, all container replications are initialized and started.

## Setup Estimation

It is recommended setup replication estimator service in a different app/host then replication service.

```csharp
  using CosmosReplication;

  var builder = WebApplication.CreateBuilder(args);

  // Add and start replication estimator service by providing configuration section name.
  builder.Services.AddCosmosReplicationEstimator("ReplicationConfiguration", ["startup", "ready"]);
  builder.Services.AddHostedService<Worker>();

  var app = builder.Build();
  app.Run();
```

Worker.cs

```csharp
  public sealed class Worker : IHostedService
  {        
    private readonly IReplicationEstimatorService_replicationEstimatorService;
        
    public Worker(IReplicationEstimatorService replicationEstimatorService)
    {            
      _replicationEstimatorService = replicationEstimatorService ?? throw new ArgumentNullException(nameof(replicationEstimatorService));           
    }

    public async Task StartAsync(CancellationToken cancellationToken)
    {            
      await _replicationEstimatorService.StartAsync(cancellationToken);
    }

    public async Task StopAsync(CancellationToken cancellationToken)
    {
      await _replicationEstimatorService.StopAsync();
    }        
  }
```

To estimate pending changes. Metric with name `cosmosreplication.estimated_pending_changes` is published under meter `CosmosReplication` with following tags

- SourceAccount
- SourceDatabase
- SourceContainer
- TargetAccount
- TargetDatabase
- TargetContainer
- LeaseAccount
- LeaseDatabase
- LeaseContainer

Health check is registered with tags `startup`, `ready` and `cosmosreplication`. Health check returns healthy if, all container replication estimators are initialized and started.
