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

Metadata files contain JSON and use the `.json` extension, for example `image-001.json`. The sender reads only files ending in `.json`.

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Each incident affects only the selected student's environment. A student can have one active incident at a time. The following checks are proposed requirements for the future `monitor_service` implementation.

| Incident | Fault injected | Incident fix check |
| --- | --- | --- |
| Stopped sender service | Stop `sender_service` on the student's VM so it no longer reads metadata from NFS. | Verify the correct service is running, remains running during the pipeline check, and successfully processes metadata. |
| Malformed JSON | `monitor_service` directs `provider_service` to deliver a `.json` metadata file with invalid JSON to the selected student's NFS folder. | Verify the corrected metadata is valid JSON, preserves the required fields and intended image key, and is successfully processed by the sender. |
| Incorrect filename | `monitor_service` directs `provider_service` to deliver a valid JSON metadata file to the selected student's NFS folder with an incorrect ending, such as `image-001.jsonERROR`, so the sender ignores it. | Verify the file is renamed to an accepted name ending in `.json`, its metadata is preserved, and the sender successfully processes it. |

All incidents that alter provider-delivered data are applied by `provider_service` during delivery under the direction of `monitor_service`. The monitor does not directly rewrite the delivered files. Other students receive valid metadata, and the provider's source S3 data remains unchanged. Stopping the sender service is a separate fault applied to the selected student's VM.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` checks both the specific incident fix and the complete Stage 1 pipeline for that student. Checks use internal services only.

The pipeline check must establish that the sender reads metadata from the student's NFS folder, retrieves the matching image from `s3_provider`, and writes the expected image to the student's destination bucket in `s3_data`. Both the incident fix check and the pipeline check must pass before the student is ready for another incident.

For the malformed JSON and incorrect filename incidents, success must be tied to processing the affected metadata. Deleting the faulty file alone does not pass. Verification must retain enough incident context to recognize the intended metadata and image even if the sender moves or removes a file after successful processing.

An image already present in the destination bucket is insufficient proof of success. The check must use evidence of a new successful processing attempt associated with the tested metadata, including the destination image write. The exact correlation mechanism, required metadata fields, service inspection method, and check timeout remain to be defined when the sender and monitor services are implemented.

Incident injection and solution checks must leave the provider's S3 buckets untouched. Resetting an incident is done through **Redeploy stage**; there is no undo incident action.

## Naming Conventions

Folder names, VM names, and bucket names each follow a consistent pattern in which only the student number changes. The names below illustrate these patterns. Exact prefixes are pending definition.

| Resource | Example pattern | Student 1 | Student N |
| --- | --- | --- | --- |
| NFS folder | `student-{number}` | `student-1` | `student-N` |
| VM | `sender-vm-{number}` | `sender-vm-1` | `sender-vm-N` |
| Bucket in `s3_data` | `student-{number}` | `student-1` | `student-N` |
