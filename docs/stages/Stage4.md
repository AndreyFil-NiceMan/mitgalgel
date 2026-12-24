# Stage 4

## Architecture

```mermaid
flowchart LR
    subgraph s3_provider["s3_provider"]
        metadata_bucket[(Image metadata bucket)]
        images_bucket[(Images bucket)]
    end

    subgraph kafka["Kafka — N student topics"]
        topic_1["student-1"]
        topic_n["student-N"]
    end

    subgraph openshift["OpenShift — N sender deployments"]
        sender_1["sender_service_deployment-1"]
        sender_n["sender_service_deployment-N"]
    end

    subgraph s3_data["s3_data — shared, N student buckets"]
        bucket_1[(student-1)]
        bucket_n[(student-N)]
    end

    subgraph nifi["NiFi — one instance, N process groups"]
        group_1["student-1 process group"]
        group_n["student-N process group"]
    end

    metadata_bucket -->|Reads metadata| provider_service[provider_service]
    provider_service -->|Publishes same metadata| topic_1
    provider_service -->|Publishes same metadata| topic_n
    topic_1 -->|Consumes metadata| sender_1
    topic_n -->|Consumes metadata| sender_n
    images_bucket -->|Retrieves image using metadata key| sender_1
    images_bucket -->|Retrieves image using metadata key| sender_n
    sender_1 -->|Writes image| bucket_1
    sender_n -->|Writes image| bucket_n
    sender_1 -->|Sends metadata| group_1
    sender_n -->|Sends metadata| group_n
    group_1 -->|Processes and writes metadata| postgresql_1[(postgresql-1)]
    group_n -->|Processes and writes metadata| postgresql_n[(postgresql-N)]
```

## Changes from Stage 3

N numbered Kafka topics replace the N student folders on NFS. Each sender deployment consumes metadata from the topic matching its student number.

One shared NiFi instance contains N process groups, one per student. All process groups use the same flow, and each writes to its student's PostgreSQL instance.

The diagram shows students 1 and N, with the same layout repeated for every student between them. Topic and process group names use illustrative `student-{number}` patterns. Exact prefixes are pending definition.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and publishes the same metadata to every student topic in Kafka.

Each `sender_service_deployment` runs in OpenShift. It consumes metadata from its numbered Kafka topic, uses its key to retrieve the corresponding image from the images bucket in `s3_provider`, and writes the image to its numbered bucket in the shared `s3_data`.

Each sender also sends metadata to its matching process group in the shared NiFi instance. The process group processes the metadata and writes it to the matching PostgreSQL instance. The middleware processing steps are pending definition.
