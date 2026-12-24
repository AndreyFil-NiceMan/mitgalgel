# Incident Compatibility

Incidents belong to a shared catalog. The stage document where an incident is introduced describes its original scenario, not an exclusive stage restriction. The host can select any incident supported by the current stage, including incidents introduced in earlier or later stage documents.

This catalog defines planned compatibility. The repository currently contains documentation; it does not implement incident injection or checks.

## Compatibility Rules

Each incident definition must record its supported stages, required components and behaviors, target resources, trigger, student recovery action, incident fix check, and redeployment cleanup. Compatibility requires all of these to work in the selected stage. Component presence alone is insufficient.

The dashboard lists incidents supported by the current stage. Before enabling an incident for a student, the monitor must verify that the required configuration keys, identities, endpoints, permissions, and resource mappings exist in that student's deployment. Show a concrete reason when a supported incident is unavailable, such as an undefined sender endpoint. The API must enforce the same eligibility rules before injection. An active incident prevents another injection for that student.

Supported-stage lists must be reviewed whenever architecture or incident mechanisms change. Similar faults that need different targets or delivery mechanisms require explicit variants with their own trigger, recovery, and checks. For example, malformed NFS files cannot be injected into Kafka without defining a Kafka variant. Incorrect PostgreSQL settings in the sender cannot be reused as incorrect NiFi settings without a separate variant.

## Supported Stages

The following lists are architectural support targets, subject to the prerequisites described here and in the linked definitions.

| Incident | Definition introduced in | Supported stages | Required components and behavior |
| --- | --- | --- | --- |
| Sender service stopped on VM | [Stage 1](stages/Stage1.md#incidents-and-solution-checks) | 1 | Sender runs as a controllable service on the student's VM. |
| Malformed JSON delivered to NFS | [Stage 1](stages/Stage1.md#incidents-and-solution-checks) | 1, 2, 3 | Provider delivers `.json` files to the student's NFS folder; sender supports repair and retry. |
| Incorrect NFS filename | [Stage 1](stages/Stage1.md#incidents-and-solution-checks) | 1, 2, 3 | Sender filters NFS files by the `.json` extension. |
| Invalid input-format ConfigMap value | [Stage 2](stages/Stage2.md#invalid-configmap-value) | 2, 3, 4, 5, 6 | Sender deployment loads an input-format key from a ConfigMap and exits on unsupported values. In Kafka stages, the setting must govern JSON message parsing rather than NFS file selection. |
| Sender out of memory | [Stage 2](stages/Stage2.md#out-of-memory) | 2, 3, 4, 5, 6 | Sender container has configurable memory limits and a measured workload that reliably triggers `OOMKilled`. |
| Sender Service port mismatch | [Stage 2](stages/Stage2.md#service-port-mismatch) | 2, 3, 4, 5, 6 | Sender exposes a defined application endpoint through a Kubernetes Service. Availability remains conditional until this endpoint and its purpose are defined. |
| Wrong PostgreSQL details in sender ConfigMap | [Stage 3](stages/Stage3.md#incorrect-postgresql-connection-details) | 3 | Sender connects directly to PostgreSQL. Stages 4–6 use NiFi for database writes and cannot use this sender-specific fault. |
| Missing PostgreSQL INSERT permission | [Stage 3](stages/Stage3.md#missing-postgresql-insert-permission) | 3, 4, 5, 6 | Database writer uses a dedicated role whose effective table insertion permission can be revoked and restored. Target the sender's role in Stage 3 and NiFi's configured database role in Stages 4–6. |
| Restrictive Kafka consumer throughput quota | [Stage 4](stages/Stage4.md#restrictive-kafka-consumer-throughput-quota) | 4, 5, 6 | Kafka sender has a distinct quota identity and a controlled input rate. |
| Oversized Kafka message | [Stage 4](stages/Stage4.md#oversized-message-blocks-consumption) | 4, 5, 6 | Provider can publish a targeted oversized message; sender blocks at a known offset; precise skip and verification are supported. |
| Sender deployment at zero replicas | [Stage 4](stages/Stage4.md#zero-consumers-because-the-sender-has-zero-pods) | 2, 3, 4, 5, 6 | Sender runs in a scalable OpenShift deployment. Stages 2–3 check resumed NFS processing; Stages 4–6 also check consumer membership and Kafka lag. |
| NiFi PostgreSQL writer stopped | [Stage 4](stages/Stage4.md#nifi-postgresql-writer-stopped) | 4, 5, 6 | Student has a NiFi process group with a mapped PostgreSQL-writing processor. |
| Simulated Elasticsearch storage full | [Stage 5](stages/Stage5.md#simulated-elasticsearch-storage-full) | 5, 6 | Student has an active log index and Logstash; monitor can create an old index, block writes, detect deletion, and restore writes. |
| Wrong Elasticsearch details in Logstash | [Stage 5](stages/Stage5.md#wrong-elasticsearch-details-in-logstashs-configmap) | 5, 6 | Student's Logstash loads its Elasticsearch endpoint from a ConfigMap. |
| Sender S3 timeout too short | [Stage 5](stages/Stage5.md#sender-s3-timeout-too-short) | 5, 6 | Sender has a configurable S3 timeout, repeatable workload, and explicit timeout hint delivered to Elasticsearch through Logstash. An earlier-stage variant without Elasticsearch is not defined. |
| NiFi success logged as ERROR | [Stage 5](stages/Stage5.md#successful-nifi-operation-logged-as-error) | 5, 6 | Mapped success-path `LogMessage` processor and working collector-to-Logstash-to-Elasticsearch routing. |
| API GET route changed | [Stage 6](stages/Stage6.md#api-get-route-changed) | 6 | UI calls a configurable API route whose intended contract is defined. |
| Metadata exists but S3 image is missing | [Stage 6](stages/Stage6.md#metadata-exists-but-the-s3-image-is-missing) | 6 | API/UI expose the inconsistency; targeted sender replay restores the image while preserving existing metadata. |
| Provider delivery paused for one student | [Stage 6](stages/Stage6.md#provider-delivery-paused-for-one-student) | 1, 2, 3, 4, 5, 6 | Provider supports a host-controlled per-student pause and resume. Stage-specific delivery and pipeline evidence are required, as described below. |

## Adapting Reusable Incidents

For the missing `INSERT` permission incident, the database permission fault and recovery remain the same in all supported stages. Stage 3 checks the sender's application role and direct write. Stages 4–6 check the role configured for NiFi's database writer and a committed write through that processor. No application may switch to an administrator account to pass the check.

For zero sender replicas, restore the expected deployment replica count and verify ready pods in every supported stage. In Stages 2–3, verify fresh NFS metadata is processed; Kafka consumer-group checks do not apply. In Stages 4–6, additionally verify active consumers, partition assignments, and backlog recovery. The dashboard label must describe the current-stage symptom rather than showing Kafka terminology in an NFS stage.

For paused provider delivery, pause only the selected student's destination: the NFS folder in Stages 1–3 or Kafka topic in Stages 4–6. Existing backlog may continue processing. Students diagnose missing new input and report it to the host; they do not gain provider controls. After accepting the diagnosis, the host resumes only that student's delivery. Verify a fresh provider delivery and the current stage's pipeline, without requiring Kafka in NFS stages, PostgreSQL before Stage 3, Elasticsearch before Stage 5, or API/UI before Stage 6. Host acceptance remains part of the incident fix check in every supported stage.

## Solution Checks and Reset

For every reused incident, preserve the incident-specific fix criteria and run the complete pipeline check for the current stage, not the stage where the incident was first documented. The current stage's architecture and pipeline-check section determine the required destinations and observability. Use fresh, correlated processing evidence rather than treating old images, records, or logs as proof of recovery. Both checks run when the host clicks **Check solution** and must pass before another incident can be triggered.

All injections and checks use internal services and target only the selected student. Provider-delivered data faults are applied by `provider_service` under monitor control. Source metadata and images in the provider's S3 remain unchanged. **Redeploy stage** restores the current stage according to its cleanup rules and must clear the selected incident's configuration or simulation state. Unresolved reset details, such as recovering an oversized-message blockage without clearing topic data, remain implementation prerequisites. There is no undo incident action.
