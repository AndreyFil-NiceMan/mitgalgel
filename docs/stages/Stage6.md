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

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Stage 6 introduces three incidents. Each affects only the selected student's environment, with one active incident per student. These are proposed requirements for the future API, UI, sender, provider, and `monitor_service` implementations.

### API GET Route Changed

To trigger the incident, `monitor_service` changes the API's image-query GET route while leaving the UI configured to call the original route. Illustrative paths are `/api/images` for the expected route and `/api/image` for the faulty route. The API remains running, but queries from the UI receive HTTP 404.

The route must be configurable so students can restore it without rebuilding the application. The student restores the API route expected by the UI and reloads or redeploys the API. Exact routes, configuration keys, and the reload mechanism remain to be defined.

The incident fix check verifies that the running API exposes the expected GET route and that a request through the same internal access path used by the UI returns the expected data. API readiness alone does not pass, and changing only the UI to call the faulty route does not demonstrate restoration of the intended API contract.

### Metadata Exists but the S3 Image Is Missing

To trigger the incident, `monitor_service` selects an image that has completed processing successfully. It confirms the metadata record exists in the student's PostgreSQL, the destination image is present, and the provider's original image is available. It records the image identity, metadata, source and destination keys, and expected content, then deletes only that object from the selected student's destination bucket in `s3_data`. The database record, provider source image, and other students' data remain unchanged.

The UI can still list the image metadata, but opening the image returns HTTP 404 because the API cannot retrieve the destination object. The API must distinguish this missing-object condition from a nonexistent metadata record, permissions errors, and connection failures. Its log, delivered through the student's Logstash to Elasticsearch, should identify the inconsistency and the affected image, bucket, and key. For example:

```text
Image retrieval failed: metadata exists but destination S3 object is missing.
image_id=123 bucket=student-1 key=images/photo-123.jpg
```

The intended recovery is a targeted sender replay command. The student identifies the missing image reference and asks the sender to reprocess its metadata through the normal processing path. The sender retrieves the original image from the provider's S3 and restores it to the student's destination bucket. Existing metadata must be handled safely through the sender and NiFi write path: preserve the original record without inserting duplicates or failing solely because the record already exists. The replay command, reference lookup, authorization, and duplicate-handling behavior remain to be designed and implemented.

The incident fix check verifies that the original metadata record retains the expected image reference and S3 key, the restored destination object matches the expected image content, and the same API request that previously failed now returns the correct image. The student must also be able to open it through the UI. Deleting or hiding the metadata, uploading an unrelated image, or masking the API error does not pass. Checks compare content rather than assuming a storage-specific object identifier is a content checksum.

### Provider Delivery Paused for One Student

To trigger the incident, `monitor_service` directs `provider_service` to pause delivery only to the selected student's Kafka topic. The shared provider remains running and continues delivering to other students. Its delivery controls are host-only and are not visible or accessible to students. Existing Kafka records are not deleted, and accumulated data may continue processing until the backlog drains.

The symptom is that no new data arrives after the backlog is consumed, even though the sender, NiFi, PostgreSQL, and API remain operational. Existing records and images remain visible; this incident does not clear previously processed data. Students should investigate incoming message activity and identify that the provider is no longer delivering new messages rather than assuming a downstream processing failure.

The student reports their diagnosis to the host. Once the host accepts it, the host resumes provider delivery only for that student through the monitor dashboard. The monitor cannot infer that a student correctly diagnosed the cause merely because delivery resumes; this part of the exercise requires host judgment. Host acceptance of the diagnosis must be recorded in current incident state, with the exact dashboard interaction still to be defined.

When the host clicks **Check solution**, the incident fix check verifies that the diagnosis was accepted, delivery is enabled for the selected student, and a fresh message delivered after resumption completes processing and becomes queryable through the UI/API. Checks do not silently resume delivery on the student's behalf. A provider process marked running or previously stored data alone does not prove recovery. The observation period and delivery-resumption behavior remain to be defined.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` runs the specific incident fix check and the complete Stage 6 pipeline check. Both must pass before the student is ready for another incident.

The pipeline check correlates fresh Kafka consumption with an image written to the student's destination S3 bucket and corresponding metadata committed through the student's NiFi process group to PostgreSQL. Queries through the UI/API must return the correct metadata and image. Fresh sender, NiFi, API, and applicable UI logs must reach the student's Elasticsearch index through their existing Logstash instance, using the [Stage 5 NiFi log collection path](Stage5.md#nifi-log-collection-and-student-routing). Existing records and historical logs alone do not prove recovery. The missing-image incident additionally requires verification of the specific restored object and original metadata record; the provider-pause incident requires fresh delivery after host-controlled resumption.

All checks use internal services only. Injection, replay, and verification leave the provider's source S3 buckets and other students' resources unchanged. Resetting an incident is done through **Redeploy stage**, with no undo incident action. Redeployment must restore the normal API route and the selected student's provider delivery state while following the documented stage data-cleanup rules and leaving Kafka topics and data untouched. Exact correlation methods and check timeouts remain to be defined during implementation.
