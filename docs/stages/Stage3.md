# Stage 3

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
    sender_1 -->|Writes metadata| postgresql_1[(postgresql-1)]
    sender_n -->|Writes metadata| postgresql_n[(postgresql-N)]
```

## Change from Stage 2

Stage 3 adds N PostgreSQL instances, one per student. Each sender deployment also writes image metadata to the PostgreSQL instance matching its student number.

PostgreSQL names follow a consistent numbering pattern, illustrated as `postgresql-{number}`. Exact prefixes are pending definition. The diagram shows students 1 and N, with the same layout repeated for every student between them.

## Data Flow

One shared `provider_service` reads image metadata from the metadata bucket in the shared `s3_provider` and copies the same metadata to all N student folders on the NFS share.

Each `sender_service_deployment` runs in OpenShift and reads metadata from the NFS folder matching its student number. It uses the metadata key to retrieve the corresponding image from the images bucket in `s3_provider`, writes the image to its matching bucket in the shared `s3_data`, and writes the metadata to its matching PostgreSQL instance.

## Incidents and Solution Checks

The incidents below are introduced in this stage. The [shared incident compatibility catalog](../incidents.md) lists all incidents available here, including reusable incidents from other stage documents. Reused incidents retain their fix criteria and use this stage's complete pipeline check.

Stage 3 introduces two incidents: incorrect PostgreSQL connection details and missing PostgreSQL `INSERT` permission. Each affects only the selected student's environment, with one active incident per student. The following checks are proposed requirements for the future sender and `monitor_service` implementations.

### Incorrect PostgreSQL Connection Details

To trigger the incident, `monitor_service` changes the database host in the sender's ConfigMap to an incorrect internal hostname and restarts the sender so it loads the faulty configuration. Change only this field, leaving credentials and other connection settings intact. The injected hostname must not resolve to another student's database or an external destination.

The sender cannot connect to its intended PostgreSQL instance, logs a hostname resolution or connection error, and fails to store new metadata. An incorrect hostname does not reliably produce a timeout; this incident tests connection configuration rather than a database write timeout.

The student corrects the database host in the ConfigMap and reloads or restarts the sender. The incident fix check verifies that the running sender has loaded the correct configuration and can connect to the intended student's database using its configured application credentials. Editing the ConfigMap alone does not pass if the sender still uses the faulty value. Exact ConfigMap names, keys, and the configuration-loading mechanism remain to be defined.

### Missing PostgreSQL INSERT Permission

To trigger the incident, `monitor_service` removes `INSERT` permission on the student's metadata table from the sender's database role. The sender continues to connect successfully, but metadata writes fail with a permission-denied error for the table.

The sender must use a dedicated application role without superuser access or table ownership. The deployment must ensure that inherited roles, public grants, or column-level grants do not preserve effective insert access after the permission is revoked. Injection must confirm that an insert using the sender's actual role is denied. Existing connection, schema, and sequence permissions remain unchanged so the incident isolates table insertion permission.

The student restores `INSERT` permission on the metadata table to the sender role. For illustration only, with exact names pending definition:

```sql
-- Trigger the incident.
REVOKE INSERT ON TABLE public.image_metadata FROM sender_user;

-- Resolve it.
GRANT INSERT ON TABLE public.image_metadata TO sender_user;
```

The incident fix check verifies that the intended sender role has the required permission and that the sender can insert and commit fresh metadata using its own credentials. A successful connection, an administrator's successful insert, or switching the sender to a superuser account does not pass. Table and sequence privileges are separate; sequence permissions must remain at their healthy baseline.

### Pipeline Check and Pass Criteria

When the host clicks **Check solution**, `monitor_service` runs the specific incident fix check and the complete Stage 3 pipeline check for the selected student. Both checks must pass before the student is ready for another incident.

The pipeline check must establish a fresh processing attempt: the sender reads metadata from the student's NFS folder, retrieves the matching image from `s3_provider`, writes the expected image to the student's destination bucket in `s3_data`, and commits the corresponding metadata record to the student's PostgreSQL instance. Correlate the image write and database record with the same processed metadata. An existing image or database row alone is insufficient proof of recovery. Processing evidence, retry behavior, and check timeouts remain to be defined during implementation.

All checks use internal services only. Incident injection and checks leave other students' resources and the provider's S3 buckets unchanged. Resetting an incident is done through **Redeploy stage**; there is no undo incident action.
