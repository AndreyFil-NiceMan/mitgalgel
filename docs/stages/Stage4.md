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

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Stage 4 introduces four incidents. Each affects only the selected student's resources, with one active incident per student. These are proposed requirements for the future sender, provider, and `monitor_service` implementations, using NiFi 1.28.1-compatible integration.

### Restrictive Kafka Consumer Throughput Quota

To trigger the incident, `monitor_service` lowers the Kafka consumer throughput quota for the selected student's consumer identity. Through the provider data-flow controls, it directs `provider_service` to deliver a controlled workload faster than this quota permits the sender to consume. Kafka throttles consumption and the student's consumer lag grows; the sender reads slowly rather than stopping entirely.

Each student must have a distinct quota identity so the change cannot throttle another student's sender. The effective quota mapping, healthy and faulty quota values, workload rate, and observation period remain to be defined and measured. The healthy quota must support the test input rate and allow the accumulated backlog to drain.

The student increases the consumer throughput quota to the intended healthy value. The incident fix check verifies the effective quota for the identity actually used by the running sender. Under the same controlled input rate, consumption must advance, throttling must decrease, and lag must drain below an agreed threshold within the check timeout. Changing sender CPU resources, lowering the provider rate, or skipping messages does not demonstrate this fix.

### Oversized Message Blocks Consumption

To trigger the incident, `monitor_service` directs `provider_service` to publish one oversized message to the selected student's topic. The message must fit the provider and Kafka size limits but exceed an explicit sender processing limit. The sender must log the affected topic, partition, and offset, and fail without committing past the message or automatically skipping it. Valid messages following it in that partition cannot progress; other partitions may continue processing.

Kafka fetch-size settings alone do not reliably create this fault because an oversized first batch can still be returned to allow consumer progress. The sender's size limit and retry behavior must therefore be defined explicitly. `monitor_service` records the faulty message's topic, partition, and offset, plus the valid messages immediately before and after it, to support precise verification. The provider's source S3 data remains unchanged, and other students receive valid messages.

The student skips only the faulty message by moving the consumer group's next offset in the affected partition to the offset immediately after it. Any required stop and restart of consumers must be coordinated so the change takes effect without losing other messages. The topic is not deleted or purged.

The incident fix check verifies that the intended group advanced past the recorded faulty message, that valid messages before it were processed, and that valid messages immediately after it complete the pipeline. Evidence must distinguish a precise skip from dropping additional valid messages; the final committed offset alone is insufficient. Other partitions' offsets must not be reset. Resetting the entire group to the latest offsets or creating a new group to bypass the backlog does not pass. Exact offset-management and processing-evidence mechanisms remain to be defined.

### Zero Consumers Because the Sender Has Zero Pods

To trigger the incident, `monitor_service` scales the selected student's sender deployment to zero replicas. Once its consumers leave the group, there are no active sender consumers and messages accumulate in the student's topic.

The student restores the expected replica count. The incident fix check verifies the deployment's desired replica count, that the expected sender pods are ready, and that the intended consumer group has active members with partition assignments. A nonzero desired replica count alone does not pass. Consumption must resume and the accumulated lag must drain below an agreed threshold under the controlled input rate. The healthy replica count and recovery timeout remain to be defined.

### NiFi PostgreSQL Writer Stopped

To trigger the incident, `monitor_service` stops the final PostgreSQL-writing processor inside the selected student's NiFi process group. Other students' process groups remain running. Metadata queues upstream of the stopped processor instead of being committed to the student's database.

The student starts the stopped processor. The incident fix check verifies that the correct processor is running, queued metadata progresses, and fresh metadata is successfully committed to the student's PostgreSQL instance. A processor marked running that continues to fail writes does not pass. Record the student's process group and processor identifiers when deploying the flow; exact processor type, queue thresholds, and check timeout remain to be defined.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` runs the specific incident fix check and the complete Stage 4 pipeline check for the selected student. Both must pass before the student is ready for another incident.

The pipeline check must correlate a fresh valid message consumed from the student's Kafka topic with the matching image written to the student's destination bucket in `s3_data` and the corresponding metadata committed through the student's NiFi process group to their PostgreSQL instance. Existing images or database rows and reduced Kafka lag alone do not prove recovery. For the oversized-message incident, the intentionally skipped message is exempt from processing; the valid messages following it must succeed.

Checks use internal services only and leave the provider's S3 buckets and other students' resources unchanged. Stage deployment and redeployment leave Kafka topics and data untouched; the deliberate incident publication and the student's targeted offset correction are separate incident actions. Resetting an incident is done through **Redeploy stage**, with no undo incident action. How redeployment clears incident-specific quota changes or recovers a group still blocked by the oversized message while preserving topic data remains to be defined before implementation.
