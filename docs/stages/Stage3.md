# Stage 3

## Architecture

```mermaid
flowchart LR
    subgraph s3_provider["s3_provider"]
        metadata_bucket[(Image metadata bucket)]
        images_bucket[(Images bucket)]
    end

    subgraph openshift["OpenShift — N sender deployments"]
        sender_1["sender_service_deployment-1"]
        sender_n["sender_service_deployment-N"]
    end

    subgraph nfs_share["NFS share — N student folders"]
        folder_1["student-1"]
        folder_n["student-N"]
    end

    subgraph s3_data["s3_data — shared, N student buckets"]
        bucket_1[(student-1)]
        bucket_n[(student-N)]
    end

    metadata_bucket -->|Reads metadata| provider_service[provider_service]
    provider_service -->|Copies same metadata| folder_1
    provider_service -->|Copies same metadata| folder_n
    folder_1 -->|Reads metadata| sender_1
    folder_n -->|Reads metadata| sender_n
    images_bucket -->|Retrieves image using metadata key| sender_1
    images_bucket -->|Retrieves image using metadata key| sender_n
    sender_1 -->|Writes image| bucket_1
    sender_n -->|Writes image| bucket_n
    sender_1 -->|Writes metadata| postgresql_1[(postgresql-1)]
    sender_n -->|Writes metadata| postgresql_n[(postgresql-N)]
```

## Change from Stage 2

Stage 3 adds N PostgreSQL instances, one per student. Each sender deployment also writes image metadata to the PostgreSQL instance matching its student number.

PostgreSQL names follow a consistent numbering pattern, illustrated as `postgresql-{number}`. Exact prefixes are pending definition. The diagram shows students 1 and N, with the same layout repeated for every student between them.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and copies the same metadata to all N student folders on the NFS share.

Each `sender_service_deployment` runs in OpenShift and reads metadata from the NFS folder matching its student number. It uses the metadata key to retrieve the corresponding image from the images bucket in `s3_provider`, writes the image to its matching bucket in the shared `s3_data`, and writes the metadata to its matching PostgreSQL instance.
