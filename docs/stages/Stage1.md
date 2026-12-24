# Stage 1

## Architecture

```mermaid
flowchart LR
    subgraph s3_provider["s3_provider — shared"]
        metadata_bucket[(Image metadata bucket)]
        images_bucket[(Images bucket)]
    end

    provider_service["provider_service — shared"]

    subgraph nfs_share["NFS share — N student folders"]
        folder_1["student-1"]
        folder_n["student-N"]
    end

    subgraph vm_1["sender-vm-1"]
        sender_1[sender_service]
    end

    subgraph vm_n["sender-vm-N"]
        sender_n[sender_service]
    end

    subgraph s3_data["s3_data — shared, N student buckets"]
        bucket_1[(student-1)]
        bucket_n[(student-N)]
    end

    metadata_bucket -->|Reads metadata| provider_service
    provider_service -->|Copies same metadata| folder_1
    provider_service -->|Copies same metadata| folder_n
    folder_1 -->|Reads metadata| sender_1
    folder_n -->|Reads metadata| sender_n
    images_bucket -->|Retrieves image using metadata key| sender_1
    images_bucket -->|Retrieves image using metadata key| sender_n
    sender_1 -->|Writes image| bucket_1
    sender_n -->|Writes image| bucket_n
```

The diagram shows students 1 and N. Students 2 through N−1 follow the same layout.

## Data Flow

The NFS share contains N student folders. There are N VMs, each running one `sender_service`. Each sender reads metadata from its matching NFS folder, retrieves the corresponding images from the shared `s3_provider`, and writes them to its matching bucket in `s3_data`.

One shared `provider_service` reads only the metadata from `s3_provider` and copies the same metadata into every student folder. `s3_provider` has two buckets, one for image metadata and one for images.

## Naming Conventions

Folder names, VM names, and bucket names each follow a consistent pattern in which only the student number changes. The names below illustrate these patterns. Exact prefixes are pending definition.

| Resource | Example pattern | Student 1 | Student N |
| --- | --- | --- | --- |
| NFS folder | `student-{number}` | `student-1` | `student-N` |
| VM | `sender-vm-{number}` | `sender-vm-1` | `sender-vm-N` |
| Bucket in `s3_data` | `student-{number}` | `student-1` | `student-N` |
