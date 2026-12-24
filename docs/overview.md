# Project Overview

Mitgalgel is a six-stage data pipeline exercise. A host triggers incidents in pipeline components, and students investigate symptoms, identify causes, and resolve problems. The architecture evolves at each stage.

## Shared Infrastructure and Student Flows

For N students, each stage provides N student flows supported by shared infrastructure.

| Shared component | Purpose |
| --- | --- |
| `s3_provider` | Stores source data in two buckets, one for image metadata and one for images. |
| `provider_service` | Reads metadata and distributes the same data to every student's NFS folder or Kafka topic, depending on the stage. |
| `s3_data` | Stores destination images in N buckets, one per student. |
| NiFi 1.28.1, from Stage 4 | Runs one instance containing N process groups with the same flow, each writing to its student's PostgreSQL instance. |
| Elasticsearch, from Stage 5 | Stores logs in N indices, one per student flow. |

Each sender reads its student's metadata, retrieves the corresponding image from `s3_provider` using the metadata key, and writes it to that student's bucket in `s3_data`.

## Stage Progression

Each stage builds on the previous stage. Follow the stage links for complete architecture diagrams and data flows.

| Stage | Architecture change |
| --- | --- |
| [Stage 1](stages/Stage1.md) | N VMs each run a `sender_service`, reading metadata from their matching folder on the shared NFS share. |
| [Stage 2](stages/Stage2.md) | The senders move to N `sender_service_deployment` instances in OpenShift, using the same code. |
| [Stage 3](stages/Stage3.md) | Adds N PostgreSQL instances. Each sender also writes metadata to its student's instance. |
| [Stage 4](stages/Stage4.md) | N Kafka topics replace the NFS folders. Each sender consumes its matching topic and sends metadata through its process group in the shared NiFi instance to its PostgreSQL instance. |
| [Stage 5](stages/Stage5.md) | Adds one Logstash instance per student in their OpenShift namespace. It collects sender and NiFi process-group logs and writes them to that student's Elasticsearch index. |
| [Stage 6](stages/Stage6.md) | Adds one pod per student containing an API and UI. The API queries its student's PostgreSQL instance and retrieves images from the matching `s3_data` bucket using the returned key. API and UI logs pass through the student's existing Logstash instance to their existing index; no additional Logstash is added. |

## Student Numbering and Component Identity

Resource names follow consistent patterns in which only the student number changes. The number connects each student's folder or topic, VM or sender deployment, destination bucket, PostgreSQL instance, NiFi process group, Elasticsearch index, and API/UI pod. Naming examples in the stage files are illustrative, with exact prefixes pending definition.

A service or database with the same name across stages refers to the same component as the architecture evolves. This applies to shared components and to components within each student's flow.

## Monitor Service

`monitor_service` is the planned host control panel for managing the exercise, with an English React UI and a Python API. It is deployed on OpenShift, uses one host account, and operates entirely within the air-gapped network.

The host enters the number of students, N, and the service identifies them as `student-1` through `student-N`. All students run the same stage together, with an individual pipeline flow for each student. Selecting a stage provisions and configures the complete flow for every student using existing infrastructure and service-managed components. Deployment and redeployment follow the stage-specific service and data-cleanup rules below.

The host can trigger incidents independently for each student, so students can experience different faults while running the same stage. Each student can have only one active incident at a time. Incidents are deliberately injected faults in pipeline components, connections, configuration, or delivered data. Stage documents describe the incidents where they are introduced; the shared [incident compatibility catalog](incidents.md) defines every supported stage and its prerequisites. An incident can be used in any compatible stage, regardless of where it was introduced. Compatibility depends on the actual components, behavior, trigger, recovery, and verification, rather than automatic inheritance from an earlier stage.

For every incident that changes data delivered by `provider_service`, `monitor_service` directs `provider_service` to apply the fault during delivery to the selected student. This includes malformed metadata and incorrect filenames on NFS, and applies to data delivered through Kafka in stages that use it. `provider_service` performs the faulty delivery; `monitor_service` does not directly rewrite the delivered files or messages. Other students continue to receive valid data, and the source metadata and images in `s3_provider` remain unchanged.

The host clicks **Check solution** for an individual student to verify both the incident's specific fix and the overall pipeline for the current stage. Checks run only when requested by the host. A student is ready for the next incident when both checks pass; the host then manually triggers the next incident.

The host can **Redeploy stage** for an individual student or **Redeploy all students**. Redeployment restores the selected stage's services and configuration, recreates deleted services, clears the student's active incident, and performs the stage-specific data cleanup below. There is no separate undo incident action.

The selected stage, student count, and active incidents persist across service restarts. Incident, check-result, and reset history per student will not be stored in the initial version.

The initial UI and API will simulate progress and results for stage deployment, incident injection, stage redeployment, and solution checks. These actions will be clearly labeled as simulations until real infrastructure automation and checks are connected. The infrastructure automation mechanism and actual incident scenarios will be implemented later.

### Deployment Responsibilities

Each student has an existing namespace in the same OpenShift cluster. Namespace names and external resource names are mapped by student number through configurable naming patterns, such as `studentN_namespace` and `student1_bucket`. Exact naming patterns will be decided later.

| Component | Deployment responsibility |
| --- | --- |
| Student namespaces | Already exist; `monitor_service` uses them. |
| S3, NFS, Kafka, and Elasticsearch | Already available, including student buckets, NFS folders, Kafka topics, and Elasticsearch indices. `monitor_service` uses these resources without creating them. |
| NiFi cluster | Already available, running NiFi 1.28.1. `monitor_service` creates each student's process group and the flow inside it from Stage 4 onward. |
| `provider_service` | Deployed separately from `monitor_service`. The host controls its data flow through the monitor dashboard; stage deployment does not deploy it. |
| Student senders | Managed by `monitor_service` for the selected stage. In Stage 1, it deploys the sender service on each student's VM; VM provisioning and the VM platform remain undecided; stages 2–6 use OpenShift deployments in student namespaces. |
| PostgreSQL | Deployed by `monitor_service` on OpenShift, with one instance per student and a fresh, empty 1 GiB PVC on every deployment or redeployment from Stage 3 onward. |
| Logstash | One instance per student, deployed and configured by `monitor_service` in that student's OpenShift namespace from Stage 5 onward. It collects sender and NiFi process-group logs in Stage 5, then also API and UI logs in Stage 6, writing all logs to that student's Elasticsearch index. |
| Student API and UI | Deployed by `monitor_service` together in one pod per student in Stage 6. |

### Stage Deployment and Redeployment

The following actions apply to each student on both initial deployment and redeployment. An individual redeployment affects only the selected student's services and data; a bulk deployment applies the same rules to every student.

| Stage | Services deployed by `monitor_service` | Student data cleanup |
| --- | --- | --- |
| Stage 1 | Sender service on the student's VM. | Clear the student's NFS folder if it contains data. |
| Stage 2 | Sender service on OpenShift. | Clear the student's NFS folder and destination S3 bucket if they contain data. |
| Stage 3 | Sender service on OpenShift and PostgreSQL with a fresh, empty 1 GiB PVC. | Clear the student's NFS folder and destination S3 bucket if they contain data. PostgreSQL starts empty. |
| Stage 4 | Sender service on OpenShift, PostgreSQL with a fresh, empty 1 GiB PVC, and the student's NiFi process group with its flow. | Clear the student's destination S3 bucket if it contains data. PostgreSQL starts empty. Leave Kafka topics and data untouched. |
| Stage 5 | Sender service on OpenShift, PostgreSQL with a fresh, empty 1 GiB PVC, the student's NiFi process group with its flow, and one Logstash instance in the student's namespace. | Clear the student's destination S3 bucket and Elasticsearch index if they contain data. PostgreSQL starts empty. Leave Kafka topics and data untouched. |
| Stage 6 | Sender service on OpenShift, PostgreSQL with a fresh, empty 1 GiB PVC, the student's NiFi process group with its flow, one Logstash instance in the student's namespace, and the student's API and UI together in one pod. | Clear the student's destination S3 bucket and Elasticsearch index if they contain data. PostgreSQL starts empty. Leave Kafka topics and data untouched. |

NFS is used only in Stages 1–3. Stages 4–6 use Kafka and have no NFS component. Deployment and redeployment never modify or clear the provider's S3 buckets in `s3_provider`. Shared infrastructure remains in place. Removal of obsolete student components when changing stages remains undecided.

Kafka uses `SASL_PLAINTEXT` transport with `SCRAM-SHA-256` authentication. Connections use SASL authentication without TLS. Configure the provider producer and sender consumers with these settings and internal bootstrap addresses:

```properties
security.protocol=SASL_PLAINTEXT
sasl.mechanism=SCRAM-SHA-256
```

The broker listener must support the same protocol and mechanism. Credentials and internal bootstrap addresses are deployment-specific; student quota identities must remain distinct as required by the Kafka throughput incident.

Container images, deployment manifests, and NiFi flow templates will be built later and made available locally or through internal repositories. NiFi flow templates and API integration must be compatible with NiFi 1.28.1.

### NiFi Logging

In Stages 5 and 6, a collector outside the student process groups reads NiFi's shared application logs and routes processor events through each student's Logstash to their Elasticsearch index. `monitor_service` maintains the processor-ID-to-student mapping when flows are deployed or changed, including nested groups. Unattributed infrastructure messages remain in host logs. `LogMessage` processors supplement native processor logs with explicit student-specific progress messages; processor state and queue metrics are read through the NiFi API. See [Stage 5 log collection](stages/Stage5.md#nifi-log-collection-and-student-routing) for routing requirements and implementation details still to be validated against NiFi 1.28.1.

### Host Dashboard

The UI uses a single dashboard so the host can monitor the whole class and control individual students without switching pages.

The top controls show the current stage, a stage selector with a **Deploy stage** button, the student count, and the bulk **Redeploy all students** action. Provider data-flow controls are also available on the dashboard. A visible **Simulation mode** banner identifies the initial placeholder implementation. Summary counters show students who are ready, working on an incident, or running an action.

The main student table contains these columns:

| Column | Content |
| --- | --- |
| Student | Numbered identity, such as `student-1`. |
| Status | A text label such as Ready, Working, or Needs attention. |
| Active incident | The current incident, or an indication that none is active. |
| Last check | The latest check result, or Not checked. This is current dashboard state, not a historical log. |
| Actions | Trigger incident and Check solution, as applicable. Redeploy stage is available in a row menu to reduce accidental clicks. |

**Trigger incident** opens a side panel listing all incidents supported by the current stage from the shared catalog, including reusable incidents introduced in other stages. The monitor validates the selected student's deployment prerequisites before enabling injection, and explains any unmet requirement. The API enforces the same compatibility rules. Triggering another incident is disabled while the student has an active incident, until it is solved or the student's stage is redeployed.

**Check solution** expands two results beneath the student's row: **Incident fix** and **Stage pipeline**, each marked Passed or Failed. Failed checks include a concrete explanation, such as "Sender cannot connect to Kafka." Both checks must pass before the student is shown as ready for the next incident. These results describe only the latest check; the initial version does not provide check history.

The dashboard uses a compact layout with a light background, clear text, and restrained status colors: green for ready, amber for an active incident, and red for failed checks. Every status includes a text label. Actions show progress directly in the affected student's row; stage deployment also shows progress beside the stage controls.

Stage changes and stage redeployments require confirmation because they reset environments and perform the documented data cleanup. Solution checks run immediately when requested.

## Air-Gapped Operation

Deployment and operation must work entirely within an air-gapped network using internal routes and services. Dependencies, container images, and assets must be available locally or through internal repositories. External routes, internet API calls, CDN assets, telemetry, and runtime downloads are prohibited.
