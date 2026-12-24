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
    group_1 -.->|Processor logs in shared application log| nifi_log_collector["NiFi log collector and router"]
    group_n -.->|Processor logs in shared application log| nifi_log_collector
    nifi_log_collector -.->|Student 1 logs| logstash_1
    nifi_log_collector -.->|Student N logs| logstash_n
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

## NiFi Log Collection and Student Routing

From Stage 5 onward, a collector outside the student process groups reads NiFi's shared `logs/nifi-app.log`. Process groups do not automatically collect their processors' logs or create separate log files. The collector forwards each identifiable processor log through the owning student's Logstash to that student's Elasticsearch index. This collection path continues in Stage 6.

When `monitor_service` deploys or changes a student's flow, it records the mapping from each processor ID to the student's process group and identity, including processors in nested groups. Recreated processors require updated mappings. The collector extracts processor IDs from applicable log entries, resolves ownership, and attaches fields such as `student_id`, `process_group_id`, `processor_id`, and `source: nifi` before forwarding. Shared infrastructure messages and entries without reliable ownership remain in host logs rather than being assigned to a student by guesswork.

The collector must handle log rotation, preserve multiline stack traces, and collect from every NiFi node if the installation is clustered. Keeping it outside student process groups allows collection to continue when a group or processor stops. Its deployment location, internal forwarding protocol, buffering behavior, and exact processor-ID extraction must be validated against the installed NiFi 1.28.1 logs before implementation. Required images and dependencies must be available locally or through internal repositories.

Native logs provide the errors, warnings, and other messages processors actually emit; they are not a complete execution history for every FlowFile. Add `LogMessage` processors at selected success and failure paths to produce explicit progress messages with a student identity and processing reference. These processors write new messages to NiFi's application logging system; they do not read other processors' logs. Custom messages follow the same collection and Logstash route as native logs.

Processor stopped/running state, queue sizes, and processing counters are obtained through the internal NiFi API. A stopped processor cannot emit execution messages, so logs alone must not be used to determine whether it is running. Logging validation must confirm that a known processor event reaches only its owning student's index and that custom progress messages can be correlated with the pipeline checks.

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Stage 5 introduces four incidents. Each affects only the selected student's resources, with one active incident per student. These are proposed requirements for the future sender, NiFi flow, Logstash, and `monitor_service` implementations.

### Simulated Elasticsearch Storage Full

To trigger the incident, `monitor_service` creates an additional, clearly identifiable old log index for the selected student and applies a write block to that student's active log index. The old index contains illustrative historical logs; it does not consume enough storage to cause real disk pressure. Elasticsearch remains healthy, with no actual watermark change or red cluster condition. Other students' indices remain writable. The architecture diagram shows the normal active indices; this temporary old index exists only for the incident.

Logstash cannot write new logs to the blocked active index. The student investigates and deletes the designated old index. While the incident is active, `monitor_service` detects that deletion and removes the active index's write block, allowing delivery to resume. Deleting the old index does not itself automatically clear the block; this behavior is explicitly managed by the monitor as part of the simulation. Automatic detection performs this recovery action only; solution checks still run when requested by the host.

The incident fix check verifies that the exact old index recorded during injection no longer exists and that the intended active index exists and is writable. A fresh log must then pass through the student's Logstash and become searchable in that active index. Manually removing the block while retaining the old index, deleting the active index instead, or redirecting logs elsewhere does not pass. Index names, deletion-detection interval, and recovery timeout remain to be defined. Redeployment must remove the temporary old index and clear the simulated block for the selected student.

### Wrong Elasticsearch Details in Logstash's ConfigMap

To trigger the incident, `monitor_service` changes the Elasticsearch endpoint in the selected student's Logstash ConfigMap to an incorrect internal endpoint and reloads or restarts Logstash so it loads the faulty configuration. The endpoint must not route to an external service or another student's destination. Other connection settings remain unchanged.

Logstash reports connection failures, and new sender and NiFi logs stop appearing in the student's Elasticsearch index. The student corrects the endpoint and reloads or restarts Logstash.

The incident fix check verifies that the running Logstash uses the corrected endpoint and delivers a fresh sender log to the intended student's index. Editing the ConfigMap without loading it into the running process or demonstrating connectivity without actual log delivery does not pass. Exact ConfigMap names, keys, and the reload mechanism remain to be defined.

### Sender S3 Timeout Too Short

To trigger the incident, `monitor_service` reduces the S3 request timeout in the selected student's sender ConfigMap and reloads or restarts the sender. A controlled workload must reliably exceed the faulty timeout while succeeding with the intended healthy timeout. The S3 operation covered by the setting, timeout values, retry behavior, and workload remain to be defined and measured before implementation.

The sender's S3 operations time out, and its error logs pass through Logstash to the student's Elasticsearch index. The error log must include an explicit hint, for example:

> S3 request timed out. Hint: increase the S3 request timeout in the sender's ConfigMap, then reload or restart the sender.

The log should also identify the failed S3 operation, configured timeout, and measured elapsed time. The final message must name the actual ConfigMap key once it is defined. Injection must confirm that the timeout error and hint are searchable in the selected student's Elasticsearch index so the student can use them to investigate.

The student follows the hint, increases the timeout to the intended healthy value, and reloads or restarts the sender. The incident fix check verifies the running sender uses that value and successfully completes the same controlled workload without S3 timeout failures. Editing only the ConfigMap or removing the error log does not pass. Verification includes the expected image write to the student's destination S3 bucket, the corresponding metadata committed through NiFi to PostgreSQL, and a fresh success log delivered to Elasticsearch.

### Successful NiFi Operation Logged as ERROR

The student's NiFi flow includes a `LogMessage` processor on the successful PostgreSQL-write path. Its healthy configuration is:

| Property | Value |
| --- | --- |
| Log Level | `info` |
| Log Prefix | `student=${student_id}` |
| Log Message | `SUCCESS: Metadata saved to PostgreSQL successfully; student=${student_id}; reference=${processing_reference}` |

The flow must populate `student_id` and `processing_reference` before the log processor executes. The success message must be emitted only after the corresponding database write has succeeded.

To trigger the incident, `monitor_service` stops this processor in the selected student's group, waits for active tasks to finish, changes **Log Level** from `info` to `error`, and starts it again. The message and routing remain unchanged. Setting the log level to `error` changes severity only; it does not cause a processing failure or send the FlowFile to a failure relationship. Injection must confirm that a fresh, successful database write produces the explicit success message at `ERROR` level in the student's Elasticsearch index.

The student sees successful metadata writes accompanied by error-level success messages. After confirming the write succeeded, they open their process group in the NiFi UI, stop the affected `LogMessage` processor, wait for active tasks to finish, and open **Configure → Properties**. They change **Log Level** from `error` to `info`, apply the change, and start the processor. Students need permission to modify their own group's processors.

The incident fix check verifies that the exact processor is running with **Log Level** set to `info` and the expected success message preserved. A fresh processing attempt must commit the corresponding metadata to PostgreSQL and deliver that processor's success message through the collector and the student's Logstash to their Elasticsearch index at `INFO` level. Changing severity only in Logstash or Elasticsearch, deleting error logs, suppressing the message, or leaving the processor stopped does not pass. Historical `ERROR` entries from before recovery do not fail the check. Processor identification, log severity parsing, and correlation with the committed record must be validated during implementation.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` runs the specific incident fix check and the complete Stage 5 pipeline check for the selected student. Both must pass before the student is ready for another incident.

The pipeline check correlates fresh Kafka message processing with the expected image written to the student's destination bucket in `s3_data` and the corresponding metadata committed through the student's NiFi process group to PostgreSQL. It also verifies fresh sender and NiFi process-group logs reach the student's active Elasticsearch index through their Logstash instance. Existing images, database records, or historical logs alone do not prove recovery. Correlation, indexing visibility waits, and check timeouts remain to be defined during implementation.

All checks use internal services only. Incident injection and checks leave other students' resources and the provider's S3 buckets unchanged. Resetting an incident is done through **Redeploy stage**; there is no undo incident action.
