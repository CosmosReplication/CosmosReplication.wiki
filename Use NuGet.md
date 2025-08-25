Consuming NuGet package offers most flexibility but requires more setup.
If you do need that flexibility and want to get sqtarted quickly use Helm Chart (Coming Soon) or Docker Image.

## 1. Create a new host application

```bash
dotnet new web -n ReplicationServiceHost
```

## 2. Add the package to host application

```bash
 dotnet add package CosmosReplication
```

## 3. Define replication configuration in appsettings.json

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

## 4. Modify Program.cs

```csharp
using CosmosReplication;

var builder = WebApplication.CreateBuilder(args);

// Add and start replication service by providing configuration section name.
builder.Services.AddCosmosReplication("ReplicationConfiguration");

var app = builder.Build();
app.Run();
```
