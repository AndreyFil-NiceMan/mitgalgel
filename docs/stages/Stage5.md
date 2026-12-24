# Stage 5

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

    subgraph elasticsearch["Elasticsearch — shared, N student indices"]
        index_1[(student-1)]
        index_n[(student-N)]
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

    subgraph namespace_1["Student 1 namespace — logging"]
        logstash_1["Logstash student 1"]
    end

    subgraph namespace_n["Student N namespace — logging"]
        logstash_n["Logstash student N"]
    end

    sender_1 -.->|Sender logs| logstash_1
    sender_n -.->|Sender logs| logstash_n
    group_1 -.->|Student 1 process-group logs| logstash_1
    group_n -.->|Student N process-group logs| logstash_n
    logstash_1 -.->|Writes student 1 logs| index_1
    logstash_n -.->|Writes student N logs| index_n
```

## Changes from Stage 4

Stage 5 adds one Logstash instance per student, deployed in that student's OpenShift namespace. Each instance collects logs from its student's sender deployment and process group in the shared NiFi instance. One shared Elasticsearch instance contains N student indices. For each student, sender logs and NiFi process-group logs go to the same student-specific index.

The diagram shows students 1 and N, with the same layout repeated for every student between them. Dotted arrows show log flow. Numbered resource names, including the `student-{number}` index pattern, are illustrative. Exact prefixes are pending definition.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and publishes the same metadata to every student topic in Kafka.

Each sender deployment runs in OpenShift, consumes metadata from its numbered Kafka topic, retrieves the corresponding image from `s3_provider` using the metadata key, and writes the image to its numbered bucket in the shared `s3_data`.

Each sender sends metadata to its matching process group in the shared NiFi instance. All N process groups use the same flow, and each writes to its student's PostgreSQL instance. The middleware processing steps are pending definition.

Logstash instance `i` collects logs from sender `i` and NiFi process group `i` and writes them to Elasticsearch index `i`. There are N Logstash instances in total, one per student, keeping each student's flow logs together.
