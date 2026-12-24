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

## Nitur Service

`nitur_service` is the planned host control panel for managing the exercise, with an English React UI and a Python API. It is deployed on OpenShift, uses one host account, and operates entirely within the air-gapped network.

The host enters the number of students, N, and the service identifies them as `student-1` through `student-N`. All students run the same stage together, with an individual pipeline flow for each student. Selecting a stage provisions and configures the complete flow for every student using existing infrastructure and service-managed components. Stage changes can reuse components; configuration-reset and data-clearing rules remain undecided.

The host can trigger incidents independently for each student, so students can experience different faults while running the same stage. Each student can have only one active incident at a time. Incidents are deliberately injected faults in pipeline components, connections, or configuration. The incident scenarios will be defined later.

The host clicks **Check solution** for an individual student to verify both the incident's specific fix and the overall pipeline for the current stage. Checks run only when requested by the host. A student is ready for the next incident when both checks pass; the host then manually triggers the next incident.

Each student has two reset actions available to the host:

| Action | Behavior |
| --- | --- |
| Restore stage | Returns the student's environment to the stage's clean starting state, including recreating deleted services and restoring changed configuration. |
| Undo selected incident | Reverses and clears the student's selected active incident. The host can then manually trigger the same incident again or choose a different one. |

The host also has bulk actions to restore all students or undo all students' active incidents. Whether restoring a stage deletes stored images, database records, and logs remains undecided.

The selected stage, student count, and active incidents persist across service restarts. Incident, check-result, and reset history per student will not be stored in the initial version.

The initial UI and API will simulate progress and results for stage deployment, incident injection, both reset actions, and solution checks. These actions will be clearly labeled as simulations until real infrastructure automation and checks are connected. The infrastructure automation mechanism and actual incident scenarios will be implemented later.

### Deployment Responsibilities

Each student has an existing namespace in the same OpenShift cluster. Namespace names and external resource names are mapped by student number through configurable naming patterns, such as `studentN_namespace` and `student1_bucket`. Exact naming patterns will be decided later.

| Component | Deployment responsibility |
| --- | --- |
| Student namespaces | Already exist; `nitur_service` uses them. |
| S3, NFS, Kafka, and Elasticsearch | Already available, including student buckets, NFS folders, Kafka topics, and Elasticsearch indices. `nitur_service` uses these resources without creating them. |
| NiFi cluster | Already available, running NiFi 1.28.1. `nitur_service` creates each student's process group and the flow inside it from Stage 4 onward. |
| `provider_service` | Deployed and configured by `nitur_service` to distribute metadata through NFS in stages 1–3 and Kafka in stages 4–6. |
| Student senders | Managed by `nitur_service` for the selected stage. Stage 1 VM provisioning and the VM platform remain undecided; stages 2–6 use OpenShift deployments in student namespaces. |
| PostgreSQL | Deployed by `nitur_service` on OpenShift, with one instance per student from Stage 3 onward. |
| Logstash | One instance per student, deployed and configured by `nitur_service` in that student's OpenShift namespace from Stage 5 onward. It collects sender and NiFi process-group logs in Stage 5, then also API and UI logs in Stage 6, writing all logs to that student's Elasticsearch index. |
| Student API and UI | Deployed by `nitur_service` together in one pod per student in Stage 6. |

Shared infrastructure remains in place when stages change. Components needed by the next stage can be reused, including existing NiFi process groups when the next stage also uses NiFi. How reused components are reset, whether their data is cleared, and how obsolete student components are removed remain undecided.

Container images, deployment manifests, and NiFi flow templates will be built later and made available locally or through internal repositories. NiFi flow templates and API integration must be compatible with NiFi 1.28.1.

### Host Dashboard

The UI uses a single dashboard so the host can monitor the whole class and control individual students without switching pages.

The top controls show the current stage, a stage selector with a **Deploy stage** button, the student count, and the bulk **Restore all students** and **Undo all incidents** actions. A visible **Simulation mode** banner identifies the initial placeholder implementation. Summary counters show students who are ready, working on an incident, or running an action.

The main student table contains these columns:

| Column | Content |
| --- | --- |
| Student | Numbered identity, such as `student-1`. |
| Status | A text label such as Ready, Working, or Needs attention. |
| Active incident | The current incident, or an indication that none is active. |
| Last check | The latest check result, or Not checked. This is current dashboard state, not a historical log. |
| Actions | Trigger incident, Check solution, and Undo selected incident, as applicable. Restore stage is available in a row menu to reduce accidental clicks. |

**Trigger incident** opens a side panel listing incidents available for the current stage. Triggering another incident is disabled while the student has an active incident, until it is solved or undone.

**Check solution** expands two results beneath the student's row: **Incident fix** and **Stage pipeline**, each marked Passed or Failed. Failed checks include a concrete explanation, such as "Sender cannot connect to Kafka." Both checks must pass before the student is shown as ready for the next incident. These results describe only the latest check; the initial version does not provide check history.

The dashboard uses a compact layout with a light background, clear text, and restrained status colors: green for ready, amber for an active incident, and red for failed checks. Every status includes a text label. Actions show progress directly in the affected student's row; stage deployment also shows progress beside the stage controls.

Stage changes and full stage restores require confirmation because they reset environments. Solution checks run immediately when requested.

## Air-Gapped Operation

Deployment and operation must work entirely within an air-gapped network using internal routes and services. Dependencies, container images, and assets must be available locally or through internal repositories. External routes, internet API calls, CDN assets, telemetry, and runtime downloads are prohibited.
