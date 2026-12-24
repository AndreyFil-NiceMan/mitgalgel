# Stage 2

## Architecture

```mermaid
flowchart LR
    subgraph s3_provider["s3_provider"]
        metadata_bucket[(Image metadata bucket)]
        images_bucket[(Images bucket)]
    end

    subgraph openshift["OpenShift — N sender deployments"]
        sender_1["sender_service_deployment-1"]
        sender_n["sender_service_deployment-N"]
    end

    subgraph nfs_share["NFS share — N student folders"]
        folder_1["student-1"]
        folder_n["student-N"]
    end

    subgraph s3_data["s3_data — shared, N student buckets"]
        bucket_1[(student-1)]
        bucket_n[(student-N)]
    end

    metadata_bucket -->|Reads metadata| provider_service[provider_service]
    provider_service -->|Copies same metadata| folder_1
    provider_service -->|Copies same metadata| folder_n
    folder_1 -->|Reads metadata| sender_1
    folder_n -->|Reads metadata| sender_n
    images_bucket -->|Retrieves image using metadata key| sender_1
    images_bucket -->|Retrieves image using metadata key| sender_n
    sender_1 -->|Writes image| bucket_1
    sender_n -->|Writes image| bucket_n
```

## Change from Stage 1

For N students, the senders move from N VMs to N `sender_service_deployment` instances in OpenShift, one per student. Each deployment uses the same code as `sender_service` in Stage 1.

Deployment names follow a consistent pattern with the student number, illustrated here as `sender_service_deployment-{number}`. Exact prefixes are pending definition. The diagram shows students 1 and N, with the same layout repeated for every student between them.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and copies the same metadata to all N student folders on the NFS share.

Each sender deployment reads metadata from the NFS folder matching its student number, uses its key to retrieve the corresponding image from the images bucket in `s3_provider`, and writes the image to its matching student bucket in the shared `s3_data`.

`s3_provider`, its two buckets, `provider_service`, the NFS share, and `s3_data` carry over from Stage 1.

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Each incident affects only the selected student's resources. A student can have one active incident at a time. These are proposed requirements for the future sender and `monitor_service` implementations.

### Invalid ConfigMap Value

The sender's ConfigMap contains an input-format setting whose supported value is `JSON`. To trigger the incident, `monitor_service` changes that value to `JASON` and ensures the sender loads the faulty configuration, restarting the deployment if necessary. The sender must validate this setting at startup, log the unsupported value, and exit. Repeated container failures cause the pods to enter `CrashLoopBackOff`.

The incident fix check verifies that the setting is restored to `JSON`, the running pods have loaded the corrected configuration, and the sender remains ready without further restarts during the pipeline check. Editing the ConfigMap alone does not pass if the pods are still using the faulty value. The exact ConfigMap name, key, and configuration-loading mechanism remain to be defined.

### Out of Memory

To trigger the incident, `monitor_service` lowers the sender container's memory limit in the student's deployment below the amount required for a controlled processing workload. Processing that workload must exceed the container limit and cause an `OOMKilled` termination. The workload uses existing provider data delivered through `provider_service`; the provider's source S3 buckets remain unchanged.

Before implementing the incident, measure memory usage with the fixed workload and establish a healthy memory limit and a lower fault limit that reliably reproduces the OOM. Ensure the memory request is compatible with the fault limit so the deployment is accepted and the pod can be scheduled. Exact limits and workload size remain to be measured. Confirm an actual `OOMKilled` termination rather than treating an unscheduled pod, node eviction, or unrelated crash as successful injection.

The intended fix is to restore the appropriate memory limit. The incident fix check verifies the deployment and running container use the intended healthy limit and that the sender processes the same workload without another OOM termination or restart. Historical OOM records do not fail the check after recovery; evaluate the new processing attempt. Raising the memory request alone does not fix a container limit that is too low.

### Service Port Mismatch

To trigger the incident, `monitor_service` changes the student's Kubernetes Service `targetPort` so it no longer points to the port on which the sender application listens. A Service's exposed `port` and `targetPort` can legitimately differ; that difference alone is not a fault. Changing only the pod's declared `containerPort` does not change the application's listening port.

The incident fix check verifies that the Service targets the actual application port and that a request through the internal Service address succeeds against the selected student's sender. A successful direct request to a pod alone does not pass this check.

The sender endpoint and its role remain to be defined before implementing this incident. A sender that only reads NFS and writes to S3 may continue processing despite an inbound Service port mismatch. The incident must therefore identify the affected endpoint and expected symptoms explicitly; pipeline failure must not be assumed from a port mismatch alone.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` runs the specific incident fix check and the complete Stage 2 pipeline check for the selected student. Both must pass before the student is ready for another incident.

The pipeline check must establish a new successful processing attempt: the sender reads metadata from the student's NFS folder, retrieves the matching image from `s3_provider`, and writes the expected image to the student's destination bucket in `s3_data`. An image already present in the destination bucket is insufficient proof. For the OOM incident, use the same controlled workload that triggered the failure. Check correlation, observation periods, and timeouts remain to be defined during implementation.

All checks use internal services only. Incident injection and checks leave other students' resources and the provider's S3 buckets unchanged. Resetting an incident is done through **Redeploy stage**; there is no undo incident action.
