# Mitgalgel technical development plan

Build the simulated host workflow first, then prove the real pipeline with two students on Stage 1. Add later stages in order using the same sender and the same host workflow. The [project overview](../overview.md), stage documents, and [incident catalog](../incidents.md) define the requirements.

## First three development tickets

| Ticket | Build | Done when |
| --- | --- | --- |
| 1. Simulate the host workflow | Deploy one `monitor_service` on OpenShift with an English React dashboard and a Python API. Cover stage selection, student count, provider controls, incident selection, solution checks, and individual and bulk redeployment. Show per-student status, operation progress, and a visible **Simulation mode** banner. | One authenticated host can run the full workflow against two simulated students. A failed check leaves the incident active. A restart preserves the selected stage, student count, and active incidents. Simulation makes zero calls to training infrastructure. |
| 2. Run two healthy Stage 1 flows | Map two students to VMs, NFS folders, and destination S3 buckets. Deploy `provider_service` separately. It delivers the same metadata to both folders. Each VM runs the same sender code and copies the corresponding source image to its own bucket. Start with one known metadata and image fixture. | Each student has evidence of a new, correct destination write tied to the test delivery. The provider buckets are unchanged. |
| 3. Prove incident recovery and reset | Start with the malformed JSON incident. Have the provider deliver the faulty file to one student. Exercise the student's repair, **Check solution**, and **Redeploy stage**. | Both checks pass after the affected file is repaired and processed. Deleting the faulty file alone fails. The second student continues processing, and redeployment clears only the first student's NFS folder. |

Keep the simulator small. Use one API process and one persistent store for current state. SQLite on a dedicated monitor PVC is a starting option for a single replica. Use deterministic simulated outcomes for success, failure, and interruption. Keep simulation state separate from live state. The latest check is a dashboard result. The first release keeps no incident, check, or reset history.

Validate host access, roster membership, incident prerequisites, and the one-active-incident rule in the API. Show missing prerequisites in the dashboard. Confirm actions that reset environments. Once live, guard against duplicate submissions and overlapping mutations, record enough progress to recover an interrupted deployment safely, and show individual failures during a class redeployment. [Host dashboard requirements](../overview.md#host-dashboard)

## Build and verify each live stage

| Stage | What changes | Fresh evidence for the stage check | Data cleared per student on deploy or redeploy |
| --- | --- | --- | --- |
| [1](../stages/Stage1.md) | VM sender reads NFS and copies the source image to the student's S3 bucket. | A processed NFS file and the matching new S3 write. | NFS folder only. |
| [2](../stages/Stage2.md) | Move the same sender to the student's OpenShift namespace. Keep NFS. | Stage 1 evidence from the OpenShift sender. | NFS folder and destination S3. |
| [3](../stages/Stage3.md) | Add per-student PostgreSQL. The sender writes metadata directly with its application role. | Stage 2 evidence plus a correlated PostgreSQL commit by the sender. | NFS folder and destination S3. Start PostgreSQL on a fresh 1 GiB PVC. |
| [4](../stages/Stage4.md) | Replace NFS with Kafka. Send metadata through a student process group in shared NiFi 1.28.1, which writes to that student's PostgreSQL. | Fresh consumption from the student's topic, the corresponding S3 write, and a PostgreSQL commit through NiFi. | Destination S3 and a fresh 1 GiB PostgreSQL PVC. Preserve Kafka topics and records. |
| [5](../stages/Stage5.md) | Add one Logstash per student and route sender and NiFi logs through it to the student's existing Elasticsearch index. | Stage 4 evidence plus fresh searchable sender and NiFi logs in the correct index. | Stage 4 cleanup plus clear documents from the student index and clean up any temporary incident index and write block. |
| [6](../stages/Stage6.md) | Add the student API and UI in one pod. Query metadata from PostgreSQL and retrieve images from the student's S3 bucket. Reuse the student's Logstash. | Stage 5 evidence plus the correct result through the UI/API and fresh API and applicable UI logs. | Stage 5 cleanup. Restore the normal API route and provider delivery state. |

Use a stable image identity for deduplication and a fresh processing reference for each test delivery or replay. Carry the reference through the active pipeline and use it to match the new image write, database commit, and logs that the stage requires. For malformed NFS metadata, record the expected identity and reference separately so verification can follow the repaired file. Make retries safe after a partial write.

When the host clicks **Check solution**, show **Incident fix** and **Stage pipeline** separately. Both must pass before the host can trigger another incident for that student. The fix check uses the chosen incident's criteria. The pipeline check uses the student's current stage, with measured time limits for processing, lag recovery, and log indexing. Keep the incident active after a failed check or an uncertain injection. A successful redeployment clears it. [Solution check rules](../incidents.md#solution-checks-and-reset)

## Deployment and reset

Use the existing student namespaces, buckets, folders, topics, indices, and shared NiFi installation. `monitor_service` deploys the stage workloads and controls provider delivery through a host-only interface. `provider_service` keeps its own deployment lifecycle.

- For **Stage 1**, use the chosen VM management tool to install, start, and check the sender on each mapped VM. Confirm the platform and access before the live pilot.
- For **Stages 2–6**, use Helm as the proposed OpenShift deployment method. Start with one release per student in their existing namespace and enable only the components for that stage. From Stage 4, manage the student process group separately through the NiFi API. The monitor coordinates data cleanup and fresh PVC provisioning explicitly.
- On **deploy or redeploy**, validate the student-to-resource mappings and reject missing or overlapping targets. Pause the selected student's delivery and stop the workloads or flows that could write during cleanup. Apply the rules in the table, recreate missing workloads, and verify readiness. Record completed cleanup and storage replacement before restoring delivery so a retry cannot clear recovered data. Apply the same operation per student for a bulk deploy or reset. Preserve provider source data and other students' resources.

Agree on how to deactivate obsolete workloads and flows before enabling live stage switches or roster reduction. A successful Helm rollout proves workload readiness. The stage check still needs fresh data through the pipeline. [Deployment and redeployment rules](../overview.md#stage-deployment-and-redeployment)

## Incident implementation priorities

Use the [shared catalog](../incidents.md#supported-stages) for all 19 incidents and their supported stages. Add real incidents to a stage only after demonstrating the fault, the student repair, both solution checks, and redeployment from the active fault. Reuse an incident across stages when the catalog supports it and verify the actual writer, transport, or consumer for that stage. Have the provider inject delivery faults at the selected student's folder or topic. Only the host can accept a provider-pause diagnosis and resume that student's delivery.

Resolve these specifics when their stage needs them:

- For **Stages 1–3**, agree on metadata keys, an internal fixture, and student resource names. Publish complete NFS files atomically and retain enough evidence for repair and retry. From Stage 2, measure the workload and memory limits before enabling the OOM incident, and require a real sender endpoint before enabling the Service port mismatch. Use a dedicated, non-owner database writer role from Stage 3.
- For **Stage 4**, test the Kafka listener with `SASL_PLAINTEXT` and `SCRAM-SHA-256`. Use distinct per-student consumer groups and quota identities. Define durable NiFi handoff before choosing when to commit the Kafka offset. Before enabling the oversized-message incident, prove the student can skip exactly the bad offset and that reset can recover a blocked student while preserving topics and records. Use the NiFi API to read processor state and queue progress.
- For **Stage 5**, validate the collector against NiFi 1.28.1, including rotation, multiline logs, and collection on every node. Route by processor ownership, including nested groups. Keep unattributed events in host logs. Emit a success `LogMessage` after the database commit and verify that it reaches only the correct student index. Measure a repeatable S3 timeout workload before enabling that incident. [NiFi log collection](../stages/Stage5.md#nifi-log-collection-and-student-routing)
- For **Stage 6**, define the configurable GET route and test it through the UI's path. Report missing objects separately from missing metadata, permission errors, and connection failures. Authorize targeted replay for the owning student. Verify the original row is preserved, the restored object matches the expected bytes, and the UI opens it.

## Release checks

- In **simulation**, test ineligible incidents, restart recovery, and individual results in a bulk reset. Verify the host can distinguish the two check outcomes.
- For **live stages**, start healthy, inject a fault for one student, and keep the second student processing. Prove an incomplete repair fails and the actual repair passes. Test individual and bulk redeployment, including a duplicate request and an interrupted reset, against the exact stage cleanup rules. Repeat for every enabled incident and compatible stage. Before the class rollout, measure resource use and check timeouts at the expected class size.
- For **air-gapped operation**, pin and publish images, packages, charts, and NiFi templates to approved internal sources. Bundle UI assets locally. Run deployment and smoke tests with external egress disabled. [Air-gapped operation](../overview.md#air-gapped-operation)
