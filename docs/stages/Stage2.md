# Stage 2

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
```

## Change from Stage 1

For N students, the senders move from N VMs to N `sender_service_deployment` instances in OpenShift, one per student. Each deployment uses the same code as `sender_service` in Stage 1.

Deployment names follow a consistent pattern with the student number, illustrated here as `sender_service_deployment-{number}`. Exact prefixes are pending definition. The diagram shows students 1 and N, with the same layout repeated for every student between them.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and copies the same metadata to all N student folders on the NFS share.

Each sender deployment reads metadata from the NFS folder matching its student number, uses its key to retrieve the corresponding image from the images bucket in `s3_provider`, and writes the image to its matching student bucket in the shared `s3_data`.

`s3_provider`, its two buckets, `provider_service`, the NFS share, and `s3_data` carry over from Stage 1.
