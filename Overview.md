CosmosReplication is a tool designed to help developers setup Continous Replication from source container to target container.
It enables seamless and zero downtime cutover for applications to containers with optimized performance and cost.

| Continuous Replication | One-Time Migration |
|------------------|-------------|
| Conitnously copy all past and current changes in source container to target container.<br/>Appplication can cutover to target container with zero downtime.<br/>Ideal for live applications needing uninterrupted service. | Copy all data once from source container to target container.<br/>Downtime during cutover as you have to stop writes on source when copying data from source to target.<br/> Suitable for static datasets or when downtime is acceptable. |

## How to switch to target container with zero downtime

### 1. Inital State - Application Using Source Container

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

### 2. Setup and Start Replication Service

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

### 3. Cutover – Application Uses Target Container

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

### 4. Teardown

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
