# Stage 6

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

    subgraph pod_1["Student 1 API + UI pod"]
        api_1["API student 1"]
        ui_1["UI student 1"]
    end

    subgraph pod_n["Student N API + UI pod"]
        api_n["API student N"]
        ui_n["UI student N"]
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

    ui_1 -->|Sends query| api_1
    api_1 -->|Queries metadata| postgresql_1
    postgresql_1 -->|Returns metadata with image key| api_1
    api_1 -->|Requests image using key| bucket_1
    bucket_1 -->|Returns image| api_1
    api_1 -->|Returns results and image| ui_1

    ui_n -->|Sends query| api_n
    api_n -->|Queries metadata| postgresql_n
    postgresql_n -->|Returns metadata with image key| api_n
    api_n -->|Requests image using key| bucket_n
    bucket_n -->|Returns image| api_n
    api_n -->|Returns results and image| ui_n

    api_1 -.->|API logs| logstash_1
    ui_1 -.->|UI logs| logstash_1
    api_n -.->|API logs| logstash_n
    ui_n -.->|UI logs| logstash_n
```

## Changes from Stage 5

Stage 6 adds N pods, one per student, with each pod running that student's API and UI together. Each UI sends queries to its matching API. Each API queries its student's PostgreSQL instance and uses the returned image key to retrieve the image from that student's bucket in the shared `s3_data`.

Each student's API and UI send logs through the same Logstash instance introduced for that student in Stage 5, alongside the sender and NiFi process-group logs. No additional Logstash instances are added in Stage 6. Each student's single Logstash runs in their OpenShift namespace and writes to their existing Elasticsearch index.

The diagram shows students 1 and N, with the same layout repeated for every student between them. Numbered resource names are illustrative. Exact prefixes are pending definition. Dotted arrows show log flow.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and publishes the same metadata to every student topic in Kafka.

Each sender deployment runs in OpenShift, consumes metadata from its numbered Kafka topic, retrieves the corresponding image from `s3_provider` using the metadata key, and writes the image to its numbered bucket in the shared `s3_data`.

Each sender sends metadata to its matching process group in the shared NiFi instance. All N process groups use the same flow, and each writes to its student's PostgreSQL instance. The middleware processing steps are pending definition.

Logstash instance `i` runs in student `i`'s OpenShift namespace and collects logs from sender `i` and NiFi process group `i`.

API `i` and UI `i` share one pod and send their logs through that same Logstash instance `i` to Elasticsearch index `i`. There are N Logstash instances in total, one per student. Each student index combines logs from that student's sender deployment, NiFi process group, API, and UI.

Student `i` submits a query through UI `i` to API `i`. The API queries PostgreSQL instance `i`, uses the returned key to fetch the image from bucket `i` in `s3_data`, and returns the results and image to UI `i`. All UIs and APIs operate within the air-gapped network.
