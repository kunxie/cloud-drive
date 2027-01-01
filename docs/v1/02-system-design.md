# Cloud Drive V1 — System Design

| Field | Value |
| --- | --- |
| Status | Draft |
| Revision | 0.28 |
| Owner | Kun Xie |
| Last updated | 2026-12-31 |

This document explains how Cloud Drive meets the
[V1 requirements](01-requirements.md). Endpoint details belong in the
[API design](03-api-design.md) and table details in the
[data model](04-data-model.md). Terms follow the
[PRD terminology](01-requirements.md#appendix-a-terminology).

Each decision and topic has one status: **Proposed** (awaiting review),
**Decided** (agreed), or **Verified** (proven by a test or prototype).

## 1. Overview

Cloud Drive is a private web app for storing, previewing, and selectively
encrypting personal files. Its one owner reaches it from a Mac, iPhone, or
iPad through a private network. Two frontend origins present one Cloud Drive
experience. They use one API on AWS, with metadata in PostgreSQL and files in S3.

### 1.1 Design drivers

| Driver | Effect on the design | Source |
| --- | --- | --- |
| Only the private network can reach the drive | All traffic, including file contents, goes through the application. | FR-1.1.1 |
| Operating budget of $20–30 per month | One small instance and one small database, with no standby. | [Operating constraints](01-requirements.md#operating-constraints) |
| Files up to 10 GiB, with resumable uploads | Files move in parts and are never held whole in server memory. | FC-3.2.2, FR-4.3.1 |
| The service never sees protected contents or names | Encryption, decryption, and password checks run in the browser. | NFR-7.1.1, NFR-7.1.2, NFR-7.3.1 |
| Folder-wide changes apply completely or not at all | Metadata lives in a relational database with large transactions. | FR-2.3.3, FR-7.1.6 |
| Changes appear on every open device | The service pushes change notifications to each page. | FR-8.3.1, FR-8.3.2 |

### 1.2 Architecture

```mermaid
flowchart TD
    main["Main interface"] -->|HTTPS over Tailscale| serve
    vault["Secure Vault"] -->|HTTPS over Tailscale| serve
    subgraph ec2["EC2 instance"]
        serve["Tailscale Serve on host"] -->|Main assets| web["Main frontend container"]
        serve -->|Vault assets| secure["Secure Vault frontend container"]
        serve -->|API and SSE| app["FastAPI container"]
        app -->|OTLP| collector["OpenTelemetry Collector Contrib"]
        serve -->|Metrics only| collector
    end
    subgraph mini["Mac mini - ai-homelab"]
        grafana["Grafana"] -->|Query| prom["Prometheus"]
    end
    prom -->|HTTPS scrape over Tailscale| serve
    collector -->|Logs| logs["CloudWatch Logs"]
    collector -->|Traces| traces["AWS X-Ray"]
    app -->|Private network| db[("RDS for PostgreSQL")]
    app -->|S3 gateway endpoint| files[("S3 file bucket")]
    files -->|SSE-KMS| kms["AWS KMS"]
```

| Component | Technology | Responsibility |
| --- | --- | --- |
| Web interfaces | React and TypeScript, built with Vite | Main interface for standard use and [Secure Vault](#34-secure-vault) for protected operations |
| Private access | Tailscale, with Tailscale Serve on the host | Keep the app off the public internet and provide HTTPS |
| Application | Python and FastAPI served by Uvicorn in one container | API, live updates, and scheduled cleanup |
| Observability | [OpenTelemetry](#44-monitoring) | Route metrics to the Mac mini and logs and traces to AWS |
| Compute | Amazon ECS on one EC2 instance | Run three application containers and one telemetry container |
| Metadata | Amazon RDS for PostgreSQL | Folder structure, locks, transfers, and wrapped keys |
| File bucket | Amazon S3 | Standard and encrypted file contents |
| Infrastructure | Terraform | Repeatable, reviewable AWS setup |
| Delivery | GitHub Actions and Amazon ECR | Tested images deployed from the main branch |

## 2. Key Decisions

| Decision | Reason | Alternatives rejected | Status |
| --- | --- | --- | --- |
| [ECS on one EC2 instance](#43-deployment) | Keep V1 compute on one host while deploying the main frontend, Secure Vault, and API independently. | A shared host exposes all three to a host compromise. Revisit [Fargate](#future-option--ecs-on-fargate) for stronger isolation. | Decided |
| Amazon RDS for PostgreSQL | Large atomic transactions for folder-wide changes, with managed backups | **Postgres in a container:** saves about $14 per month but leaves backups, upgrades, and recovery to the owner. Losing the database would make protected files permanently unreadable. **DynamoDB:** limits a [transaction](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html) to 100 items. | Decided |
| RDS automated backups, kept for 30 days | Restore to a point in time with no export job to maintain | **Daily exports to an S3 backup bucket:** more to build and monitor. They would add a copy that can be restored outside AWS, which can be exported by hand if needed. | Decided |
| Amazon S3 with [SSE-KMS](#42-network-and-access) for all files | Multipart uploads and control over which roles may use the storage key | S3-managed keys lack customer-managed key policies. | Decided |
| Tailscale for V1 private access | Restricts access to authorized devices and verifies the owner under FR-1.1.1 | **AWS Client VPN:** its [hourly endpoint charge](https://aws.amazon.com/vpn/pricing/) exceeds the budget by itself. | Decided |
| [Server-side Vault session](#vault-authorization) with an opaque HttpOnly cookie | Revoke Vault access independently of owner authentication. | A self-contained JWT would still need server-side checks for immediate revocation. | Decided |
| One modular Python application using FastAPI | The API spends much of its time waiting on storage and database operations. One application can stream transfers and deliver events without a separate service for each. | **Java and Spring Boot:** also suitable, but Python shares tooling with potential future machine learning workloads. Maintaining two backend stacks adds work for a single owner. | Decided |
| [OpenTelemetry for metrics, logs and traces](#44-monitoring) | Reuse the Mac mini’s Prometheus and Grafana. Keep AWS exporters in the Collector so the application stays portable. | Running Prometheus on EC2 would avoid gaps during home outages but consume memory and disk on the application host. | Decided |
| React, TypeScript, and Vite | The browser renders both interfaces from separate static builds. | **Next.js:** its main benefit is rendering pages on a server, which a private app for one owner does not need. It would normally add a second server to the instance. | Decided |
| [Separate origins for the main interface and Secure Vault](#34-secure-vault) | Limit what compromised code in the main interface can read while the Vault is unlocked. | Two routes on one origin would share browser storage and allow scripts on either route to connect to the same shared workers. | Decided |
| React Router for pages and links, and TanStack Query for server data | Every item needs its own link (FR-1.2.3), and a live update can mark a folder’s data as outdated so that it reloads | **A separate state library, such as Redux:** little state remains beyond server data. | Decided |
| Testcontainers with PostgreSQL and S3Mock for tests and local development | Tests run against real PostgreSQL, with one setup for laptops and GitHub Actions | **H2 in-memory database:** could hide PostgreSQL-specific bugs in locks and transactions. **MinIO** and **LocalStack:** see [4.7](#47-dependencies). | Decided |
| Use established, actively maintained libraries, checked under the [dependency policy](#47-dependencies) | They solve common problems more reliably than custom code | **Custom code:** only when no suitable library exists. | Decided |
| Serve scripts only from each interface’s own origin | The Vault handles the master password and keys, so any included code could read them | **Loading scripts from other sites:** a compromised site could steal keys. | Decided |
| [Native previews with sandboxed PDFs](#317-preview-isolation) | Keeps rendering in the browser without a separate preview service | Consider a separate preview origin if browser tests reveal isolation gaps. | Decided |
| Terraform and GitHub Actions | Repeatable infrastructure and tested deployments | – | Decided |
| Send all file traffic through the application | Keeps file access inside the private network (FR-1.1.1), and lets the application see when each transfer starts and ends | **Presigned S3 URLs:** they work for anyone who has the link, and S3 would have to accept requests from the public internet. Reconsider them if the drive becomes public. | Decided |
| One [Server-Sent Events connection](#323-live-updates) per open interface per browser profile | Tabs on the same origin share a notification worker. Each interface keeps its own access rules. | **Polling:** updates arrive late, and most requests are wasted. **WebSockets:** two-way messages are not needed. | Decided |
| Heartbeats to detect interrupted uploads and conversions | A browser that crashes or loses power cannot report it. Without detection, its upload would block new ones. | **Relying on a message when the page closes:** it is never sent after a crash, power loss, or lost connection. | Decided |
| Client-side encryption for protected items | A copy of the stored data reveals no protected contents or names (NFR-7.1.1) | **Server-side encryption only:** simpler, and allows thumbnails and search, but the service would handle readable files and keys. | Decided |
| One drive key pair | A locked session can protect items without being able to read them | – | Proposed |

## 3. Detailed Design

Keep HTTP handlers, drive operations, and storage adapters in separate
modules of the same application. Use Pydantic for request validation,
SQLAlchemy for PostgreSQL access, and Alembic for schema migrations.
Use [separate HTTPS origins](#42-network-and-access) for each frontend and the API.

Use bounded buffers for transfers. Keep blocking storage calls off the
event loop and release database connections before waiting on file data
or SSE clients. Run cleanup from durable jobs with atomic claims so a
restart or overlapping deployment cannot lose work.

### 3.1 Files and transfers

#### 3.1.1 File storage

**Status:** Proposed<br>
**Covers:** FR-2.3.1, FR-7.5.5, NFR-6.1.1, NFR-6.1.2, NFR-7.1.1

PostgreSQL holds names and folder structure. S3 holds only file contents.

**How it works**

- Store objects under random identifiers. Never put names or paths in S3 keys.
- Keep versioning off for the file bucket so that deletion is permanent and
  readable copies do not outlive a protection conversion.
- Keep provider-specific storage operations separate from file and folder
  management. A future migration can then preserve original files, metadata,
  and folder structure. V1 uses one storage provider.

#### 3.1.2 Upload

**Status:** Proposed<br>
**Covers:** FR-4.1.1 through FR-4.1.3, FR-4.3.1, FR-4.4.1, FR-4.4.2, FR-4.5.1 through FR-4.5.3, FC-4.3.1, NFR-4.1.1

The browser sends a file in 16 MiB parts, and the application passes each
one to an S3 multipart upload.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Application
    participant D as PostgreSQL
    participant S as S3
    B->>A: Start upload
    A->>D: Check, reserve name, and register upload
    A->>S: Create multipart upload
    A-->>B: Ready
    loop Each 16 MiB part
        B->>A: Send part
        A->>S: Store part
        A->>D: Record completed part
        A-->>B: Part saved
    end
    B->>A: Finish upload
    A->>S: Complete multipart upload
    A->>D: Turn reservation into a visible file
    A-->>B: Upload complete
```

**How it works**

1. In one atomic operation, check availability, reserve the destination
   name, place the shared lock, and register the upload. Apply the same name
   comparison to reservations and existing items (FC-3.1.4), keeping
   protected names confidential under [3.3.6](#336-protected-name-conflicts).
2. Stream each part to S3 without holding the whole file in server memory.
   Record each completed part. The largest default file (FC-3.2.2) needs
   about 640 parts, within the
   [10,000-part limit](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html).
3. On success, transfer the reservation to the completed file in the same
   operation that makes it visible.
4. Track each upload’s start time, state, and resume deadline. A successful
   resume returns the upload to active status and clears the old deadline.
5. While an upload is active, the page sends a heartbeat every 15 seconds.
   The service records when it last received a heartbeat or file data. After
   60 seconds without either, treat the upload as interrupted and count the
   resume window from that last contact. Both intervals are configurable.
6. Check the last contact time whenever the upload’s state matters, such as
   when another upload starts, instead of waiting for a scheduled job.

**When things fail**

| Failure | What the system does |
| --- | --- |
| The connection drops or the application restarts | Keep the reservation and shared lock. Resume from the last completed part before the deadline. |
| The page is reloaded or closed | The page sends a closing message, and the upload ends immediately. If the message is lost, the upload ends by the resume deadline. |
| The browser crashes, the device loses power, or iPhone or iPad suspends the page | Heartbeats stop, so the upload becomes interrupted after 60 seconds. It resumes if the same page returns in time. The owner can also cancel it from another device (FR-4.4.1) to start a new upload sooner. |
| A slow connection delays heartbeats | The upload may be marked interrupted too early. The next heartbeat or data before the deadline makes it active again, and no data is lost. |
| The upload is canceled or fails permanently | Release the name and shared lock without waiting for cleanup. No resume window applies. |

**Trade-offs**

- All file traffic uses the instance’s network and processor. In return, no
  file link works outside the private network.
- The `t4g.small` [baseline network speed](https://docs.aws.amazon.com/ec2/latest/instancetypes/gp.html)
  is 0.128 Gbps, with bursts up to 5 Gbps. At the baseline, a 10 GiB file
  takes at least 11 minutes. Measure transfer speed in stage 1.

#### 3.1.3 Abandoned upload cleanup

**Status:** Proposed<br>
**Covers:** FC-4.3.1, FC-4.3.2

A scheduled job removes partial data that can no longer be used.

**How it works**

1. Find uploads past the cleanup age. Skip active uploads and any
   interruption whose resume deadline is still in the future.
2. In one conditional update, recheck eligibility and mark the upload for
   cleanup. A successful resume prevents that update.
3. Once marked, reject retries and call
   [AbortMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_AbortMultipartUpload.html).
4. Delete completed objects left by an unsuccessful protection conversion
   explicitly. Aborting multipart uploads does not remove them.

**Trade-offs**

- [S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
  could abort old uploads without custom code, but its `DaysAfterInitiation`
  rule measures age only and cannot tell whether an upload is active or
  resumable. Exclude these uploads from age-only abort rules.

#### 3.1.4 Download

**Status:** Proposed<br>
**Covers:** FR-6.1.1, FR-6.2.1 through FR-6.2.3, FR-6.3.1, FC-6.1.1

The application streams each file from S3 and tracks the download so that
the file cannot change underneath it.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Application
    participant D as PostgreSQL
    participant S as S3
    B->>A: Request download
    A->>D: Check exclusive locks and register download
    alt File is being changed
        A-->>B: Explain which operation is in progress
    else File is available
        A->>S: Read file
        S-->>A: Stream contents
        A-->>B: Stream contents
        A->>D: Remove download record
    end
```

**How it works**

1. Track each download separately under the source file’s stable ID, and
   register it before sending any bytes.
2. Check for exclusive locks on the file and its ancestors in the same
   atomic operation, so a conflicting change and a download cannot both start.
3. Allow simultaneous readers. On completion, failure, or cancellation,
   remove only the affected record. Make repeated notifications safe.

Protected files are decrypted in the browser. Saving a large one on iPhone
and iPad is a [prototype](#5-risks-and-prototypes).

**When things fail**

| Failure | What the system does |
| --- | --- |
| The browser disappears without reporting an outcome | Reconcile the record with the component serving the transfer, and release it automatically once the transfer has ended. |
| The session locks or the tab closes | Do not treat this alone as the end of the download. |

#### 3.1.5 Direct links

**Status:** Proposed<br>
**Covers:** FR-1.2.1 through FR-1.2.3, NFR-1.2.1

Links are opaque. Each identifies an item and the version of its path
without exposing names or paths.

**How it works**

- Keep internal item IDs stable. A successful rename or move changes the
  path version for the item and its descendants.
- After network authorization, return HTTP 404 with the standard error page
  for a missing item or an old path version.
- Reusing a path never reactivates an old link.

#### 3.1.6 Permanent deletion

**Status:** Decided<br>
**Covers:** [FR-2.3.3](01-requirements.md#523-deletion)

Deletion takes effect when the entire selection leaves the drive. Storage
cleanup runs asynchronously.

**Proposed implementation**

1. After confirmation, verify the deletion lock. In one PostgreSQL
   transaction, record durable cleanup tasks for the original S3 object
   IDs, remove the selected metadata and descendants, and record the
   change notification. Roll back all three on failure.
2. Report success after commit. All drive reads, including direct links,
   now treat the items as missing. Release the lock and names immediately.
3. A background worker deletes objects by their original IDs, never by
   path. Mark each task complete only after confirming the object is gone.
   Treat an already absent object as success so retries are safe.

**When things fail**

Resume unfinished tasks after a restart. Retry failed deletions with
backoff and alert on persistent failures. Never undo a committed deletion
because cleanup failed.

#### 3.1.7 Preview isolation

**Status:** Decided<br>
**Covers:** FR-5.1.1, FR-5.1.2, FC-5.2.1, NFR-9.1.1 through NFR-9.4.1

1. Check access and the [format and size limits](01-requirements.md#supported-formats).
   Validate the actual content before rendering. For protected files, decrypt
   and validate in the browser. Keep keys and credentials in the application
   and pass only the selected file’s content to the viewer.
2. Use native `<img>`, `<audio>`, and `<video>` elements for media. Set plain
   text with `textContent`. Open PDFs in the native viewer inside an iframe
   with `sandbox=""` and no permission exceptions.
3. Set an explicit content type and `X-Content-Type-Options: nosniff` on
   file responses. Restrict resource sources with Content Security Policy.
   Check API authorization on every request and reject changes from unapproved origins,
   including requests from a sandbox with an opaque origin.
4. If validation or isolation fails, or the viewer permits embedded active
   content, use the [download fallback](01-requirements.md#preview-fallback-messages).
   Serve the original as an attachment. Keep sandbox restrictions in place.
5. Keep decrypted preview data out of persistent caches. On close or loss
   of access, cancel pending preview reads, stop playback, detach the viewer,
   and revoke temporary object URLs. Locking closes protected previews.

### 3.2 Locks and live updates

#### 3.2.1 Exclusive and shared locks

**Status:** Proposed<br>
**Covers:** FR-2.4.1 through FR-2.4.4, FR-4.5.1, FR-6.2.1 through FR-6.2.3, FR-7.5.6, FC-2.4.1

Locks are recorded in PostgreSQL, so they apply across tabs and devices.

| Lock | Placed by | Covers | Ends |
| --- | --- | --- | --- |
| **Exclusive, with a lease** | Rename, move, deletion, or an immediate protection change | The item and everything inside it | When the operation ends or its lease expires |
| **Exclusive, without a lease** | Protection conversion | The affected items and everything inside them | When the conversion ends |
| **Shared** | Upload, download, move, or conversion | The filename for a transfer, and the folders on the path in use | When that operation ends |

**How it works**

1. Check for conflicts and record the lock in one atomic operation.
   Reject conflicting requests instead of queuing them.
2. Track each transfer by its upload reservation or source file ID and the
   IDs of every folder on its path. Keep protected names confidential.
3. Let several operations hold shared locks on the same folder. When one
   ends, remove only its own locks.

**When things fail**

| Failure | What the system does |
| --- | --- |
| A device disappears while holding a leased lock | The lease expires, and the operation can no longer make changes. |
| A download outlasts the lease duration | Nothing changes. The lease does not apply to shared locks. |

#### 3.2.2 Stale changes

**Status:** Proposed<br>
**Covers:** FR-2.4.5

Locks stop changes that overlap. Optimistic concurrency control stops a
change based on an outdated view, even after the other lock is released.

**How it works**

1. Capture the item ID and revision when editing starts. A live refresh must
   not replace the revision attached to a pending edit.
2. Atomically check that revision when placing the exclusive lock, before
   opening a deletion dialog or applying another change.
3. Reject stale requests. Changes to unrelated items do not invalidate the edit.

#### 3.2.3 Live updates

**Status:** Decided<br>
**Covers:** FR-5.5.1, FR-5.5.2, FR-7.2.3, FR-7.2.6, FR-7.4.6, FR-8.3.1, FR-8.3.2

Each open interface shares one Server-Sent Events (SSE) connection across
its tabs in a browser profile. A [SharedWorker](https://developer.mozilla.org/en-US/docs/Web/API/SharedWorker)
can serve only tabs on the same origin, so opening both interfaces uses
two connections. Each browser profile on each device has its own connections.

```mermaid
flowchart LR
    app["FastAPI"] -->|SSE| main["Main notification worker"]
    app -->|SSE| vault["Vault notification worker"]
    main --> m1["Main tab 1"]
    main --> m2["Main tab 2"]
    vault --> v1["Vault tab 1"]
    vault --> v2["Vault tab 2"]
```

**How it works**

1. Apply the API access checks to each stream independently. Each worker
   passes notifications only to tabs on its origin. Neither worker handles
   encryption keys or receives decrypted protected data.
2. Record a notification in the same transaction as each shared state
   change. After commit, deliver it to every connected session, including
   the one that made the change.
3. Include a sequence number, change type, and opaque identifiers for the
   affected resources, including both parents of a move. Omit names, paths,
   file contents, and secrets.
4. Refresh affected views in place using the receiving session’s
   permissions. Keep ordinary session lock and unlock actions local to the
   browser session.
5. Apply a password change or reset across sessions under FR-7.2.3 before
   rendering protected data.

**Open previews**

- Track the preview by stable file ID and watch its ancestor IDs. Apply
  FR-5.5.1 and FR-5.5.2 on notification and reconnection.
- On deletion or loss of access, [close the preview](#317-preview-isolation) before
  refreshing the folder. Discard late preview responses so they cannot
  reopen the viewer.
- For accessible moves and renames, refresh the path and current link
  without reloading the viewer.

**Recovery key dialogs**

- Associate each dialog with a nonsecret key version, and include that
  version in replacement events and session refreshes. Keep the key itself
  out of events.
- Apply [FR-7.4.6](01-requirements.md#recovery-key-replacement-notification)
  only to older dialogs. Check the version before redisplaying a suspended one.
- Distinguish key regeneration from password changes and resets, so that
  only the latter trigger FR-7.2.3.

**When things fail**

| Failure | What the system does |
| --- | --- |
| Only the event stream disconnects | Reconnect, and check reachability with an uncached API request. This alone does not trigger [FR-7.2.6](01-requirements.md#connectivity-loss-and-recovery), and does not mean that every tab has closed (FC-7.2.1). |
| Loss of connectivity is confirmed | Lock the session locally across tabs without waiting for the server. On reconnect, refresh password status and session state before accepting an unlock attempt. |
| The page connects, reconnects, resumes, or finds a sequence gap | Refresh session state and visible resources. Buffer notifications during the refresh, then process those newer than the snapshot. |
| Notifications repeat or responses arrive late | Ignore duplicates and discard stale responses. |

### 3.3 Encryption

Confirm this section with the [prototypes](#5-risks-and-prototypes) before
finalizing the file format.

**Limits of this design**

- Copies of stored data alone cannot unlock protected files. Malicious
  code running in the Vault or on the device could capture passwords or
  decrypted data. See [Secure Vault](#34-secure-vault).
- The service can see the approximate size, number, and folder placement of
  protected items. Locked sessions must not receive these sizes (FR-7.2.1).
- Old database backups contain older wrapped keys. Someone with such a
  backup and the matching old password or recovery key could still open the
  drive. Expire backups on a schedule and never restore old credentials.

#### 3.3.1 Keys

**Status:** Proposed<br>
**Covers:** FR-4.6.1, FR-7.1.1, FR-7.3.1, FR-7.3.5, FR-7.3.6, FR-7.4.1, NFR-7.1.1

Each protected item has its own key. A drive key pair wraps those keys, so
a locked session can protect an item but cannot read one.

| Key | Purpose | Where it is kept |
| --- | --- | --- |
| Drive public key | Lets a verified profile protect items while locked | Vault IndexedDB, with a public copy on the service |
| Drive private key | Opens every item key | Service, wrapped twice, once by the master password and once by the recovery key |
| Item key | Encrypts one item’s name, metadata, and contents | Service, wrapped by the drive public key |

**How it works**

- Create the drive key pair in the browser during setup.
- Generate a random key for each item. Derive separate keys from it for
  contents and metadata.
- Derive the password wrapping key with Argon2id and a random salt, using
  at least the [OWASP minimum](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html).
  Browsers have no built-in Argon2id, so bundle a reviewed library. Store
  the settings with the wrapped key so they can be strengthened later.
- Generate the recovery key randomly with 120 bits, which fits the
  24-character format in the [recovery key dialog](01-requirements.md#recovery-key-dialog).
- Use AES-256-GCM for contents, metadata, and wrapped keys, and P-256 key
  agreement for the drive key pair. Both are built into browsers.

##### Drive public key verification

**Status:** Decided (FR-7.3.5, FR-7.3.6)

Pin the drive public key in the Vault so a compromised API cannot silently
redirect new protected uploads to a key it controls.

1. During setup, authenticate the public key together with the private key
   in both the password and recovery packages. After setup succeeds, store
   the locally generated public key and its SHA-256 fingerprint in Vault
   IndexedDB, scoped to this drive and browser profile.
2. On a new profile or missing local record, require the master password.
   Authenticate and open the password package locally, verify that the keys
   form a pair and compare the public key with the service copy before
   pinning. A normal unlock can complete this step. Never trust a fingerprint
   supplied by FastAPI as proof. Discard temporary secrets after verification
   if the session stays locked.
3. Before starting protection, compare the service key with the pin. Use
   only the verified local key to wrap item keys. Keep the pin across locks,
   refreshes, password changes, resets and recovery key regeneration.
4. On mismatch, block new protected operations, preserve the pin and warn
   the owner. Never retry with a replacement key or fall back to standard
   storage. Recovery must preserve the same key pair.

This assumes trusted Vault code and local storage. Pinning alone cannot
detect rollback to a previously valid package. Review the package format,
key-pair checks and canonical public key encoding before implementation.

**Future unlock methods — Deferred (FR-7.3.7)**

Evaluate passkeys with WebAuthn PRF support or device-protected keys
authorized by Face ID or Touch ID. Each method would protect another copy
of the same drive private key. Retain recovery access. Email, SMS and
authenticator codes can verify identity but need a separate mechanism
to recover the decryption key.

#### 3.3.2 Key operations

**Status:** Proposed<br>
**Covers:** FR-7.2.1, FR-7.3.2, FR-7.4.1, FR-7.4.2

No operation re-encrypts files.

| Operation | Effect |
| --- | --- |
| Unlock | Unwrap the private key in the browser with the master password. |
| Change or reset password | Unwrap with the recovery key, then replace both wrapped copies. |
| Regenerate recovery key | Unwrap with the master password, then replace only the recovery copy. |

**How it works**

1. Before replacing a wrapped copy, the service checks a proof derived from
   the required password or recovery key.
2. Replace the copies and advance the key version in one transaction.
3. Reject requests based on an older version.

#### 3.3.3 File format

**Status:** Proposed<br>
**Covers:** FR-4.3.1, NFR-6.1.1, NFR-7.1.1, NFR-7.1.2

Contents are encrypted in fixed-size chunks so that files can be streamed,
previewed, and resumed without loading them whole.

**How it works**

- Bind each chunk to its item, position, and whether it is the last, so
  that reordered, swapped, or missing chunks fail validation.
- Never encrypt different data with the same key and chunk position.

**When things fail**

| Failure | What the system does |
| --- | --- |
| A part must be sent again | Resend the same encrypted bytes. |
| The source file changed since the upload began | Stop and require a new upload. |

#### 3.3.4 Unlocked sessions

**Status:** Decided<br>
**Covers:** FR-7.2.1 through FR-7.2.7, FC-7.2.1

Use server-assisted restoration after a refresh, a new Vault tab or a
return from the main interface. A worker alone can disappear when the
last Vault page unloads. Restoration preserves the existing deadline.

The **session ID** identifies the browser session. The **session wrapping
key** encrypts a temporary copy of the drive private key so a refresh or
another tab can restore access during the same unlocked session.

```mermaid
sequenceDiagram
    participant B as Vault tabs
    participant D as Vault IndexedDB
    participant S as FastAPI memory

    Note over B,S: Unlock with the master password
    B->>S: Request unlock material
    S-->>B: Password-wrapped drive private key, salt and settings
    B->>B: Unwrap locally with the master password
    B->>B: Generate a fresh session wrapping key
    B->>D: Save the session-wrapped private key and IV
    B->>S: Send unlock proof and session wrapping key over HTTPS
    S->>S: Verify proof and bind key and deadlines to a fresh session ID
    S-->>B: Set session ID cookie and return deadline
    B->>B: Release wrapping key and notify other tabs

    Note over B,S: Refresh or open another tab
    B->>D: Read the wrapped private key and IV
    B->>S: Request restoration with session ID cookie
    alt Verified owner, Vault origin and active session
        S-->>B: Session wrapping key and existing deadline
        B->>B: Unwrap locally and release wrapping key
    else Expired, revoked or unknown session
        S-->>B: Locked
        B->>D: Delete stale copy
        B->>B: Require master password to unlock
    end

    Note over B,S: End an unlocked session
    alt Owner selects Lock
        B->>B: Lock all tabs immediately
        B->>S: Revoke session using session ID cookie
        S->>S: Delete wrapping key and invalidate session ID
    else Inactivity or last-tab grace period expires
        S->>S: Expire session and delete wrapping key
    else Backend restarts or deploys
        S->>S: Discard all in-memory sessions
    end
    Note over B,D: Each tab cleans up on lock or when it detects revocation
    B->>B: Hide protected data and release session keys
    B->>D: Delete the temporary copy for this session
```

**Storage and access**

- A dedicated Vault cryptographic worker generates a fresh 256-bit
  wrapping key per unlock. Use Web Crypto AES-256-GCM with a fresh IV.
  Store only the temporary ciphertext and IV for restoration in Vault
  IndexedDB via `idb`. Keep the plaintext drive private key in worker memory.
- FastAPI checks the verified owner, exact Vault origin, [HttpOnly session
  cookie](#vault-authorization), revocation and deadlines before releasing
  the wrapping key. The worker unwraps locally and releases the wrapping
  key. Never send the temporary ciphertext to FastAPI.
- On missing or invalid material, including failed authentication of the
  ciphertext, stay locked and require a fresh unlock. Remove stale session
  data without deleting the [verified public key](#drive-public-key-verification).
- Keep wrapping keys in one active Uvicorn worker. Exclude keys and cookies
  from logs and traces. Send key responses with `Cache-Control: no-store`.
  A restart or deployment locks every session. Reject stale responses and
  require a fresh unlock if either stored piece is missing or invalid.

**Locking across tabs**

- FastAPI owns lock state and deadlines. Use BroadcastChannel within each
  origin and the existing SSE streams across origins. Scope session events
  to the same browser profile. Send only lock status and deadlines. Neither
  the main interface nor a notification worker receives restoration secrets.
- Coalesce activity reports over at most five seconds. Use the time of the
  last explicit interaction when calculating the deadline.
- Track tab presence separately from explicit activity. Heartbeats and
  reconnects never extend the inactivity deadline. Apply the last-tab
  grace period across both origins. Test presence detection during mobile
  suspension before relying on it.
- Each tab enforces the [session deadlines](01-requirements.md#browser-session-behavior) locally.
  Lock immediately on manual lock or confirmed connectivity loss, even if
  the service cannot be reached. Invalidate any pending session on reconnect
  before allowing restoration. A live update disconnect alone follows FR-7.2.6.
- On a password change or reset, revoke all sessions and notify every device
  through [live updates](#323-live-updates). Recheck session validity before
  showing protected data after suspension or a service interruption.
- On lock, [close protected previews](#317-preview-isolation). Retain only
  the keys needed by operations already authorized under FR-7.2.4 until
  those operations finish.

#### 3.3.5 Master password validation

**Status:** Proposed<br>
**Covers:** FR-7.3.2, FC-7.3.1 through FC-7.3.4, NFR-7.3.1

One validator in the browser checks every new password against the
[PRD policy](01-requirements.md#master-password-policy), which is the source
of the rules. The [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls)
provides supplementary guidance.

**How it works**

- Normalize both entries to Unicode NFC before counting code points,
  comparing entries, checking the blocklist, or deriving keys. Do the same
  when unlocking or verifying an existing password. Preserve spaces and case.
- Bundle a versioned blocklist with the client and review it at release
  time. Avoid external password checks, including requests containing hash
  prefixes.
- Screen only new passwords. A blocklist update must leave existing
  passwords usable for unlock and recovery key regeneration.
- Validate before replacing credentials or rotating keys.
- Support password managers and paste. Give actionable feedback such as
  “This password is too common. Choose a longer, unique passphrase.”
  Exclude password values from diagnostics and telemetry.

**Trade-offs**

- A local blocklist covers known entries only. In return, nothing about the
  password leaves the device.

#### 3.3.6 Protected name conflicts

**Status:** Proposed<br>
**Covers:** FC-3.1.4, FR-4.5.3, NFR-7.1.4

The service compares fingerprints of names, so it can detect a conflict
without reading a protected name.

**How it works**

1. Normalize each name for comparison under FC-3.1.4. For protected items,
   the browser sends a hash of the normalized name instead of the name itself.
2. The service combines the hash with the parent folder ID and a secret key
   to produce a fingerprint. Store only the fingerprint, and enforce its
   uniqueness within the folder.
3. Use the same method for standard items and upload reservations so that
   all conflicts are detected together.
4. Keep the secret key separate from the database, file storage, and their
   backups. Exclude name hashes and fingerprints from logs.

**Trade-offs**

- Someone who controls the running service or obtains the secret key could
  test guessed names. A copy of the stored data alone is not enough.

#### 3.3.7 Protection conversion

**Status:** Proposed<br>
**Covers:** FR-7.5.1 through FR-7.5.7

A conversion prepares hidden copies of the files, then switches everything
at once.

**How it works**

1. Track each conversion with the same active, resumable, and ended states
   as an upload, including its [heartbeats](#312-upload). In one atomic
   operation, claim the single upload slot (FR-4.5.2), place its
   [locks](#321-exclusive-and-shared-locks), and reserve any destination
   name. Hold them through the resume window.
2. Encrypt files on the owner’s device and store the results as staged
   copies that never appear in the drive. Record each completed file so
   that a resumed conversion can skip it.
3. When every staged copy is complete, recheck that the conversion is still
   active, then switch all affected items and any move in one transaction.
4. After the switch, delete the previous readable objects and retry until
   deletion succeeds.

To remove protection from a file (FR-7.5.7), decrypt it on the owner’s
device and stage a readable copy, then switch in the same way.

**When things fail**

| Failure | What the system does |
| --- | --- |
| Cancellation or expiry competes with completion | Both use the same conditional state change, so only one outcome can succeed. |
| Adding protection does not succeed | Delete the staged copies through [abandoned upload cleanup](#313-abandoned-upload-cleanup). |
| Removing protection does not succeed | Start deleting the staged readable copy immediately. |

### 3.4 Secure Vault

**Status:** Decided<br>
**Covers:** FR-7.2.7, FR-7.2.8, FR-4.6.1, NFR-1.2.1, NFR-7.1.1, NFR-7.1.2

Secure Vault is the internal name for the origin that handles protected
operations. Both frontends use Cloud Drive branding, controls, item IDs,
folder paths and navigation. The owner never has to choose an application
or move files into a separate library.

**Navigation (FR-7.2.7, FR-7.2.8)**

Keep transfers and protection changes alive across client-side route
changes. Before either interface replaces the document, check whether
this page owns active or resumable work that requires it to stay open.
If so, show the FR-7.2.8 prompt. Open a new tab only on explicit selection.
If the browser blocks it, keep the original page and offer a retry.
Never pass transfer credentials or keys to the destination.

The prompt covers application navigation. Browser suspension, reload
and tab closure remain subject to the existing interruption rules.

1. Open protected items on the Vault origin in the selected tab.
   Pass only the opaque [item link](#315-direct-links).
2. Recheck access and lock state in the Vault. After any required unlock,
   continue directly to the requested folder or preview.
3. On Back or preview close, restore the appropriate folder under FR-5.1.1.
   The Vault can render a mixed folder, including its standard items, so
   returning to a parent need not unload the Vault or expose protected names
   to the main origin. An origin change alone never resets the inactivity
   timer or counts as closing the last Cloud Drive tab.

**Why two interfaces**

| Benefit | What changes |
| --- | --- |
| Limit exposure if the main interface is compromised | The browser’s [same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy) prevents a script in the main interface from directly reading the Vault page or its IndexedDB. For example, a compromised photo gallery cannot read a document open in a Vault tab. |
| Limit disclosure across tabs | Pages on the main origin receive only generic labels for protected items. Only the Vault can render unlocked names and previews. |
| Reduce the code trusted with secrets | The Vault can load only the code needed for protected operations. A dependency used only by the main interface never runs on the page that accepts the master password. |

**How isolation works**

- Select sensitive files inside the Vault before upload. Encrypt locally,
  including locked uploads after [browser verification](#drive-public-key-verification).
- Keep credentials, key operations and protected previews inside the Vault.
  Never send plaintext or keys back to the main interface. Check protected
  requests at the API because a page on another origin can still initiate
  requests. A link alone cannot authorize a download or change.
- Isolate Vault code delivery and deployment permissions from the main
  application. A separate hostname alone cannot prevent a compromised
  application from replacing scripts if it also publishes the Vault.

**Trade-offs and limits**

We maintain two builds and [two notification connections](#323-live-updates) when both
interfaces are open in one profile. This separation cannot protect against
malicious code in the Vault itself, a compromised browser or device, or a
fake password prompt on the main site.

## 4. Infrastructure and Operations

### 4.1 Environments

**Status:** Decided

| Environment | Where it runs | Data |
| --- | --- | --- |
| Local development | Containers on the developer’s computer, with PostgreSQL and S3Mock | Test files only |
| Automated tests | Temporary containers in GitHub Actions | Generated test data |
| Production | AWS `us-east-1` | The owner’s files |

- Production is the only permanent AWS environment. For risky changes, such
  as a major database upgrade, create a temporary copy of the infrastructure
  with Terraform, use test data, and delete it afterward.
- Use [Testcontainers](https://testcontainers.com/) to start PostgreSQL and
  S3Mock for automated tests and local development. Run the same Alembic
  migrations as production, and use the same PostgreSQL major version as RDS.
- Test features that belong to AWS, such as RDS backups and restores, on AWS.
- Start with a `t4g.small` instance (2 GB of memory) for the application and
  a `db.t4g.micro` database without a standby. Measure memory use in stage 1
  and resize if needed. A database failure interrupts service until AWS
  recovers it.

### 4.2 Network and access

**Status:** Proposed<br>
**Covers:** FR-1.1.1

**Private hostnames — Decided**

Use separate hostnames on HTTPS port 443. Replace `example` with the
tailnet’s DNS name prefix.

| Origin | Routes |
| --- | --- |
| `https://drive.example.ts.net` | Main frontend static build only |
| `https://vault.example.ts.net` | Secure Vault static build only |
| `https://api.example.ts.net` | FastAPI and live updates |

Both frontends make cross-origin requests to the API. Allow only the two
frontend origins in the API’s CORS policy. Enforce authorization separately
for each request and event stream under [Vault authorization](#vault-authorization).

**Private routing — Proposed**

- Define three [Tailscale Services](https://tailscale.com/docs/features/tailscale-services),
  `svc:drive`, `svc:vault` and `svc:api`, each on TCP 443. Enable MagicDNS and HTTPS
  certificates. Advertise all three services from the same tagged EC2 host and
  approve the host for each service.
- Route each hostname on port 443 to its application container. Reserve a
  separate port on the API hostname for [monitoring](#44-monitoring).
- Use [Tailscale Serve](https://tailscale.com/kb/1312/serve) for HTTPS,
  which browser encryption requires. Have the application listen only on
  localhost. Allow no inbound traffic from the public internet and leave
  Tailscale Funnel off.
- Configure [Tailscale grants](https://tailscale.com/docs/features/access-control/grants)
  so only the owner’s authorized devices can reach Cloud Drive. Check for
  broader rules.
- This trusts whoever is using an authorized device. Network access never
  unlocks protected items or replaces the master password (FR-7.2.1).

**AWS resources**

- Give the database no public address. Accept connections only from the
  application instance, and require TLS and storage encryption.
- Block public access to the file bucket. Reach S3 through a
  [gateway endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html)
  and restrict file reads and writes to that endpoint and the API task role.
- Keep secrets in AWS Systems Manager Parameter Store, outside the
  repository and container images.

**S3 encryption**

- Require [SSE-KMS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingKMSEncryption.html)
  for every object. Configure a customer-managed symmetric key as the bucket
  default and deny uploads that override the encryption mode or key.
- Enable [S3 Bucket Keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/bucket-key.html)
  to reduce KMS requests. Use the bucket ARN for encryption context checks.
- Limit the application role to the required data key and decrypt operations
  through S3 for this bucket. Keep key administration separate.
- S3 removes its storage layer on authorized reads. Protected objects still
  contain Vault ciphertext. KMS cannot recover the drive private key.

**Transition to public access**

- Keep both frontends and the API behind Tailscale throughout V1 and
  subsequent releases until the [public access prerequisites](01-requirements.md#access-roadmap)
  are met. Account management and a security review with passing tests
  are required before the transition.
- In V1, isolate Tailscale-based owner verification at the API boundary.
  Pass the verified owner to drive operations so they can enforce ownership
  independently of the network.
- For public access, use a centralized identity provider for OpenID
  Connect sign-in. Send its JWT access token in the Authorization bearer
  header. FastAPI [validates the access token](https://www.rfc-editor.org/rfc/rfc9068.html#section-4)
  including signature, issuer, audience and expiry. Check permissions on
  every request, including transfers, direct links and live updates.
- For operations requiring unlock, also require a Vault session bound to
  the same account. Reject mismatches and revoke the associated Vault
  session on sign-out. Test that signed-out clients cannot access data.
- Keep the database and S3 bucket private. Signing in grants no automatic
  Vault unlock. Account recovery and decryption key recovery stay separate.

#### Vault authorization

**Status:** Decided

V1 verifies the owner through Tailscale. FastAPI checks ownership and
the requested operation on every request. V1 requires no JWT.

| Request | Required access |
| --- | --- |
| Standard operations and filtered live updates | Verified owner on either frontend. Never grant unlocked access to the main frontend, even if the browser sends the cookie. |
| Protect a standard item or upload a protected file into a standard folder | Verified owner using the Vault. Allow while locked after FR-7.3.5 verification. |
| Browse protected folders or start protected downloads | Verified owner, exact Vault origin and active Vault session for that owner. |
| Remove protection | Also require fresh master password verification and confirmation under FR-7.1.4. |
| Continue an authorized operation after lock | Limit authorization to that operation under FR-7.2.4. |

After verifying unlock proof, FastAPI issues a fresh, opaque random ID
in a [host-only session cookie](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
named `__Host-vault-session` on the API host. Set `Secure`, `HttpOnly`,
`SameSite=Strict` and `Path=/`, with no Domain attribute. The Vault sends
credentialed requests. The cookie contains no keys or account token.

Keep sessions in one Uvicorn worker for V1. Enforce the shared inactivity
deadline and [lock rules](01-requirements.md#browser-session-behavior)
on the server. Revoke on lock, invalidate all sessions on password change
or reset, and require a fresh unlock after a backend restart. Stream
traffic and background requests never extend the deadline.

Check the exact browser Origin on Vault requests and state changes.
Reject missing, opaque or unapproved origins for those requests.
Require [CSRF protection](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
on state changes. Restrict credentialed CORS to the Vault origin.
[Notification streams](#323-live-updates) require owner access only.
Recheck permissions when clients refresh data.

### 4.3 Deployment

**V1 topology — Decided**

Run three application containers and one OpenTelemetry Collector Contrib
container on one EC2 instance using ECS.
Each frontend serves its own static build. FastAPI serves neither build.
Tailscale Serve runs on the host and routes private HTTPS traffic as
shown in [the architecture diagram](#12-architecture).

All four containers share the host kernel and trust the host configuration.
[EC2 task roles cannot guarantee isolation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html).
An attacker who controls the host could replace Vault code and capture
the next master password.

**Automated CI/CD — Decided**

- Use one ECS service per container. Build and test application images in GitHub
  Actions, publish it to ECR and update only the corresponding service.
  Use short-lived AWS credentials and protect the Vault release workflow
  separately. Main and API deployments must have no permission to publish
  Vault images, update its service or change host routing.
- Give only the API task access to drive data. Serve frontend assets
  read-only and keep the Vault build outside shared writable storage.
- Keep schema changes in reviewed Alembic revisions alongside the code.
  Correct released migrations with new revisions. On pull requests, test
  upgrades from empty and previous schemas and run [Alembic checks](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)
  for detectable model drift. Review changes that autogeneration can miss.
- After required checks pass and changes merge into `main`, automatically
  deploy affected services. Serialize production releases. Tag images by
  commit and deploy by immutable digest. Record digests, task definitions
  and schema revision. Retain at least five previous successful releases.

**Database migration and rollout**

1. Before replacing FastAPI, run `alembic upgrade head` in one temporary
   [ECS task](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/standalone-tasks.html)
   using the exact backend image digest being released. Allow only one
   migration at a time. Give schema privileges only to the migration task.
   Keep migrations out of API startup. An up-to-date database needs no changes.
2. Wait for a successful task exit and verify the expected revision before
   deploying the new API. On failure or uncertain completion, stop the rollout,
   alert the owner and inspect the database before retrying. Transactional
   failures roll back. Nontransactional changes may require manual repair.
3. Roll out affected services and verify health and private smoke tests.
   Allow brief downtime on the single host. Interrupted uploads follow FR-4.3.1.

**Rollback and recovery**

- Use expand and contract migrations. Add compatible structures first,
  backfill and transition readers and writers, then remove obsolete
  structures in a later release after retiring dependent versions.
  Require explicit approval and a recovery plan before destructive changes.
- Verify the rollback target supports the resulting schema, stored file
  formats and key packages. Deploy readers before enabling new writers.
  Block automatic rollback to incompatible or known-insecure versions.
- When the last completed deployment is safe, enable automatic rollback
  through the [ECS deployment circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html).
  If smoke tests fail after rollout, GitHub Actions restores the recorded
  compatible task definition. Verify recovery and alert the owner. If no
  safe target exists, halt for manual recovery.
- Keep compatible schema upgrades after application rollback. Never run
  automatic production downgrades. Prefer a corrective migration. For
  corruption, pause writes and cleanup, restore [RDS](#45-backup-and-recovery)
  separately and reconcile S3 references, pending deletions and key versions
  before cutover. Prevent obsolete credentials from becoming valid again.
  Revoke sessions. Recover infrastructure through a reviewed Terraform plan.

#### Future option — ECS on Fargate

Consider Fargate in V2 or V3 if stronger isolation or reduced host
maintenance justifies the cost. Neither release commits to a migration.

1. Move the Vault frontend to its own Fargate task with a Tailscale
   sidecar, keeping the main frontend and API on EC2.
2. Alternatively, retire the EC2 host and run a second Fargate task for
   the main frontend, API and their own Tailscale sidecar.

[Fargate isolates tasks](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
and AWS maintains the hosts. Keep the Vault release permissions separate.
Before choosing either layout, test private HTTPS routing, Tailscale identity
after task replacement, live updates and transfer recovery. Compare
[continuous CPU and memory charges](https://aws.amazon.com/fargate/pricing/)
plus networking and logging against the [V1 budget](#46-cost).

### 4.4 Monitoring

**Status:** Decided

Instrument FastAPI with the OpenTelemetry Python SDK. Bridge Python
logging into the same pipeline. Send all three signals over OTLP to the
local Collector. Keep its receiver private to the application network.

| Signal | Destination | Collection and retention |
| --- | --- | --- |
| Metrics | Mac mini Prometheus and Grafana | Scrape every 15 seconds. The shared store keeps up to three years or 50 GB, whichever limit comes first. |
| Application logs | CloudWatch Logs | Export structured events and log failures independently of trace sampling. Retain for 14 days. |
| Traces | [AWS X-Ray](https://docs.aws.amazon.com/xray/latest/devguide/xray-concepts.html) | Start with configurable 10% sampling of API requests. Standard trace retention is 30 days. |

**Metrics and access**

- Cloud Drive exposes the Collector’s [Prometheus exporter](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/exporter/prometheusexporter)
  through Tailscale Serve. Use `https://api.example.ts.net:9443/metrics`
  as the proposed scrape target. Limit TCP 9443 to the Mac mini. Keep
  metrics off the application port and OTLP off the tailnet.
- The `ai-homelab` Ansible monitoring role owns the scrape job and Grafana
  dashboard. Scraping grants no drive access and needs no AWS credentials.
- Track request latency and errors by route template, active transfers,
  bytes transferred, resume outcomes and age of the oldest cleanup task.

**Privacy and availability**

- Trace sampled API calls through PostgreSQL and S3. Correlate logs by
  trace ID. Exclude health checks and SSE heartbeats from sampling.
- Allowlist fields in both the application and Collector. Exclude names,
  paths, raw URLs, request bodies, SQL parameters, cookies, authorization
  headers, credentials and keys. Never use item, request or trace IDs as metric labels.
- Give the Collector only the permissions needed to export telemetry.
  Limit memory, queues, retries and export timeouts. Drop telemetry under
  pressure before it can block file operations.
- A Mac mini outage leaves gaps in metrics. Cloud Drive, AWS log and trace
  export, CloudWatch health alerts and monthly AWS Budgets alerts remain independent
  of the Mac mini.

### 4.5 Backup and recovery

**Status:** Decided

Losing the database would lose folder structure and the wrapped keys that
open protected files.

- Turn on RDS automated backups, which support
  [restoring to a point in time](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html),
  and deletion protection. Keep backups for 30 days.
- If the RDS instance is ever deleted, [retain its automated backups](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.Retaining.html)
  and take a final snapshot, which does not expire.
- Test a restore before storing irreplaceable files.

These backups cover the database only. S3 protects file contents against
hardware failure, but not against deletion. Full drive backup and restore
remains deferred (FR-11.1.1).

### 4.6 Cost

**Status:** Decided

Base estimate from 2026-12-28 for `us-east-1` with 200 GB of files. Confirm prices
in the AWS Pricing Calculator before creating resources.

| Item | During the trial | After the trial |
| --- | ---: | ---: |
| EC2 `t4g.small` | $0 | $12 |
| Instance disk and public IP address | $6 | $6 |
| RDS `db.t4g.micro` with 20 GB | $14 | $14 |
| S3 storage | $5 | $5 |
| [One KMS key](https://aws.amazon.com/kms/pricing/) before rotation | $1 | $1 |
| **Total** | **$26** | **$38** |

- The [EC2 free trial](https://aws.amazon.com/ec2/faqs/) covers 750
  `t4g.small` hours per month through December 31, 2027. It keeps the total
  within the [operating budget](01-requirements.md#operating-constraints) before extras.
- Each additional 100 GB of files costs about $2.30 per month.
- Allow separately for KMS requests, key rotations and any additional
  Vault hosting costs.
- The estimate excludes telemetry storage and export. Measure those costs
  and the memory used by monitoring before finalizing the instance size.
- Review the budget and hosting choices before the trial ends.

### 4.7 Dependencies

**Status:** Decided

Before adding a dependency, check that it:

- is not archived and has had a release in the past year
- has a license that allows this use
- is supported for at least another year, if it publishes support dates
- can be replaced without redesigning the system

Repeat the check at the start of each delivery stage and before release.
Use Dependabot to propose updates and report known vulnerabilities. It does
not reliably show that a project has been abandoned.

The existing infrastructure and frontend review dates from 2026-12-29
([support dates](https://endoflife.date/)). Check the new Python and
observability dependencies against this policy before pinning versions.

| Dependency | Version | Supported until |
| --- | --- | --- |
| Python | Select a supported stable release in stage 1 | Verify before pinning |
| FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic | Pin compatible versions together | Verify before pinning |
| OpenTelemetry Python SDK, logging bridge and Collector Contrib exporters | Select in stage 1 | Verify before pinning |
| PostgreSQL on RDS | 18 | February 2031 |
| React, Vite, React Router, TanStack Query | Latest stable | No fixed date |
| Terraform, Tailscale | Latest stable | No fixed date |
| pytest and Testcontainers for Python | Select in stage 1 | Verify before pinning |
| [S3Mock](https://github.com/adobe/S3Mock), for local development and tests | Latest stable | No fixed date |

- Use uv to lock Python dependencies. Run Ruff, strict type checks, and
  pytest with the same lockfile locally and in GitHub Actions.
- S3Mock imitates S3 and may behave differently, so also run a small set of
  tests against Amazon S3 before each release.
- **MinIO** and **LocalStack** were rejected for local S3 because their open
  source repositories are archived.

### 4.8 Performance budgets

**Status:** Proposed

Benchmark one owner on up to three connected devices with one upload at
a time. Use 10,000 synthetic files and folders containing up to 1,000
items each. Test every browser and platform in NFR-8.5.1 over a direct
Tailscale connection with at least 100 Mbps available in each direction
and round-trip latency at most 50 ms. These conditions define a repeatable
test workload. They impose no library or device limits on the owner.

**API latency**

Measure at least 100 requests per operation. Time FastAPI processing from
request receipt to response readiness, including database and storage
calls. Exclude client network time and file payload streaming. Measure
deletion through the commit that removes the item from view. Background
storage cleanup is tracked separately.

| Operation | P95 budget |
| --- | ---: |
| Read file metadata | 200 ms |
| Create a folder or rename a file or folder | 300 ms |
| List a folder, move one file or delete one file | 500 ms |
| Initialize an upload or download | 500 ms |

Measure [user-visible budgets](01-requirements.md#612-performance) end to
end, including network, rendering and client-side encryption where applicable.
Count original file bytes over elapsed transfer time, excluding setup and
deliberate outages. Measure resume delay separately until data starts moving.

**EC2 resource guardrails**

- Target average host CPU utilization at or below 10% while idle and 80%
  during sustained transfers. Keep normal host memory use at or below 80%.
- Stream files through bounded buffers. Compare peak memory across file
  sizes at fixed concurrency. Memory must not grow in proportion to file size.
- Require zero out-of-memory events and zero application crashes during
  maximum-size transfers (FC-3.2.2). Preserve security and integrity checks
  regardless of timing results.

## 5. Risks and Prototypes

Complete the prototypes on the supported browsers (NFR-8.5.1) before
finalizing the design.

| Risk | How to test it | If it fails | Status |
| --- | --- | --- | --- |
| Native viewers may fail under isolation or allow active content. | **[Preview isolation](#317-preview-isolation):** test standard and protected formats on each supported browser and device, especially PDFs. Verify that embedded content cannot run, contact external sites, access the session, read other files, or change the drive. Check that locking closes protected previews. | Offer download only for the affected format and browser. | Not started |
| iPhone and iPad may run out of memory or stop early when saving a large protected file (FC-6.1.1). | **Large protected download:** save a protected 10 GiB file on each device. | Lower the file size limit (FC-3.2.2) for all files. | Not started |
| The browser’s own player may not play or seek a protected video (FC-5.2.1). | **Protected video preview:** play and seek a protected 500 MiB video on every device. | Lower the video preview limit for all files. | Not started |
| A shared worker may stop or miss notifications when iPhone or iPad suspends the browser (FR-8.3.2). | **Shared event stream:** count one stream for several main tabs, then two after opening several Vault tabs in the same profile. Suspend and resume. Check for duplicate streams, missed updates and protected data in main tabs. | Elect one tab per origin to share notifications with its peers. | Not started |
| A session may not survive a refresh, or may not lock on time after closing, crashing, or suspension (FC-7.2.1). | **Session refresh:** test [restoration](#334-unlocked-sessions) across origins, worker loss and both sides of the grace deadline. Verify that activity and lock notifications stay within one profile. | Revisit the grace period with the owner. | Not started |

## 6. Open Questions

None.
