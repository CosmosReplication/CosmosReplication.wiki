# CosmosReplication

## Overview

CosmosReplication is a tool designed to help developers setup Continous Replication from source container to target container.
It enables seamless and zero downtime cutover for applications to containers with optimized performance and cost.

| Continuous Replication | One-Time Migration |
|------------------|-------------|
| Conitnously copy all past and current changes in source container to target container.<br/>Appplication can cutover to target container with zero downtime.<br/>Ideal for live applications needing uninterrupted service. | Copy all data once from source container to target container.<br/>Downtime during cutover as you have to stop writes on source when copying data from source to target.<br/> Suitable for static datasets or when downtime is acceptable. |

### How to switch to target container with zero downtime

#### 1. Inital State - Application Using Source Container

```mermaid
graph TD
  subgraph System
    App[Application]
    Source[(Source)]    
  end
  App -- Reads & Writes --> Source
  %% Highlight: Replication arrows
  style Source fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
  style App fill:#e3f2fd,stroke:#2196f3  
```

#### 2. Setup and Start Replication Service

- Application still reads/writes to source container.
- ReplicationService captures all changes in source and writes to Target.

```mermaid
graph TD
  subgraph System
    App[Application]
    Source[(Source)]
    Target[(Target)]
    ReplicationService[Replication Service]
  end
  App -- Reads & Writes --> Source
  ReplicationService -- Capture changes --> Source
  ReplicationService -- Writes changes --> Target
  %% Highlight: Replication arrows
  style Source fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
  style App fill:#e3f2fd,stroke:#2196f3
  style Target fill:#e8f5e9,stroke:#43a047,stroke-width:2px
  style ReplicationService fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
```

#### 3. Cutover – Application Uses Target Container

- Application switches to target container (feature flag flip).
- Replication service continues replicating changes from source to target until teardown.

```mermaid
graph TD
  subgraph System
    App[Application]
    Source[(Source)]
    Target[(Target)]
    ReplicationService[Replication Service]
  end
  App -- Reads & Writes --> Target
  ReplicationService -- Capture changes --> Source
  ReplicationService -- Writes changes --> Target
  %% Highlight: App now points to Target
  style Source fill:#fff3e0,stroke:#fb8c00,stroke-width:2px
  style App fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
  style Target fill:#e8f5e9,stroke:#43a047,stroke-width:2px
  style ReplicationService fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
```

#### 4. Teardown

- Stop and delete replication service.
- Delete source container.

```mermaid
graph TD
  subgraph System
    App[Application]
    Source[(Source)]
    Target[(Target)]
    ReplicationService[Replication Service]
  end
  App -- Reads & Writes --> Target
  %% Source and ReplicationService shown as deleted (no connections)
  style App fill:#e3f2fd,stroke:#2196f3,stroke-width:2px
  style Target fill:#e8f5e9,stroke:#43a047,stroke-width:2px
  style Source fill:#eeeeee,stroke:#bdbdbd,stroke-dasharray:5 5
  style ReplicationService fill:#eeeeee,stroke:#bdbdbd,stroke-dasharray:5 5
```

## Getting Started

### 1. Create a new host application

```bash
dotnet new web -n ReplicationServiceHost
```

### 2. Add the package to host application

```bash
 dotnet add package CosmosReplication
```

### 3. Define replication configuration in appsettings.json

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

### 4. Modify Program.cs

```csharp
using CosmosReplication;

var builder = WebApplication.CreateBuilder(args);

// Add and start replication service by providing configuration section name.
builder.Services.AddCosmosReplication("ReplicationConfiguration");

var app = builder.Build();
app.Run();
```

## 🙏 Acknowledgements

This project is made possible thanks to the following open-source tools and libraries:

- [Azure Cosmos DB .NET SDK v3](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/sdk-dotnet-v3) – Change feed processor is heart and soul of this project.
- [RealDotNetDave/.editorConfig](https://gist.github.com/RealDotNetDave/dbae4d97358ba4515dd52e5b8ca87671) - Helps keep the codebase clean.
- [MinVer](https://github.com/adamralph/minver) - For versioning assemblies.

Special thanks to the maintainers and contributors of these projects for their incredible work.
