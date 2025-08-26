The NuGet package is built from the [CosmosReplication](https://github.com/CosmosReplication/CosmosReplication/blob/main/src/CosmosReplication) project. This method is ideal if you want to integrate CosmosReplication directly into your .NET application. Simply add the package to your project using NuGet, and you can start using the library with full flexibility to customize and extend its functionality as needed.

Use this method if:

- You want tight integration with your existing .NET codebase.
- You need maximum flexibility and control over configuration.
- You prefer managing dependencies through NuGet.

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
          },
          {
            "SourceAccount": "cosmos-vgoyal",
            "SourceDatabase": "sourcedb",
            "SourceContainer": "families1",
            "DestinationAccount": "cosmos-vgoyal",
            "DestinationDatabase": "targetdb",
            "DestinationContainer": "families1",
            "LeaseAccount": "cosmos-vgoyal",
            "LeaseDatabase": "leasedb",
            "LeaseContainer": "leasecontainer"
          }
        ]
      }
    }
    ```

4. Modify Program.cs

    ```csharp
    using CosmosReplication;

    var builder = WebApplication.CreateBuilder(args);

    // Add and start replication service by providing configuration section name.
    builder.Services.AddCosmosReplication("ReplicationConfiguration");

    var app = builder.Build();
    app.Run();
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

    It is recommended setup replication estimator service in a different app/host then replication service.

      ```csharp
      using CosmosReplication;

      var builder = WebApplication.CreateBuilder(args);

      // Add and start replication estimator service by providing configuration section name.
      builder.Services.AddCosmosReplicationEstimator("ReplicationConfiguration");

      var app = builder.Build();
      app.Run();
      ```
