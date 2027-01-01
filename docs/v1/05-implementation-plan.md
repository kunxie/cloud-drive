# Cloud Drive V1 — Implementation Plan

| Field | Value |
| --- | --- |
| Status | Draft |
| Last updated | 2026-12-31 |

## Delivery stages

Build V1 in three stages. Each stage ends with a deployed, usable drive.
V1 is released only when all stages are complete and verified under the
[release rule](../README.md#requirement-status).

Each requirement is listed in the stage that completes it. Parts of it may
arrive earlier. At the end of each stage, run every acceptance criterion
whose covered requirements are all complete, and rerun earlier ones.

### Before stage 1: prototypes

Run the [design prototypes](02-system-design.md#5-risks-and-prototypes) on real devices.
The large download result can change the file size limit for all files.

### Stage 1: standard files on AWS

**Outcome:** the owner can upload, resume, organize, preview, and download
standard files from any authorized device.

| Area | Requirements |
| --- | --- |
| Upload | FR-4.1.1 through FR-4.1.3, FR-4.3.1, FR-4.4.1, FR-4.4.2, FR-4.5.1 through FR-4.5.3, FC-4.3.1, FC-4.3.2, NFR-4.1.1 |
| Download and preview | FR-5.1.1, FR-5.1.2, FR-6.1.1, FR-6.2.1, FR-6.2.2, FC-5.2.1, FC-6.1.1, NFR-6.1.1, NFR-6.1.2 |
| Folders and naming | FR-2.1.1, FR-2.2.1, FR-2.2.2, FR-2.3.1, FR-2.3.3, FC-2.1.1, FC-2.1.2, FC-3.1.1 through FC-3.1.10, FC-3.2.1, FC-3.2.2, FC-3.3.1 |
| Access, safety, and layout | FR-1.1.1, FR-8.1.1, FR-8.2.1, NFR-8.4.1, NFR-8.5.1, NFR-9.1.1, NFR-9.1.2, NFR-9.2.1, NFR-9.3.1, NFR-9.4.1 |
| Performance | NFR-12.1.1 |

1. Create the Python project with uv and the [dependency checks](02-system-design.md#47-dependencies).
   Serve a FastAPI health endpoint with Uvicorn. Run Ruff, strict type
   checks, and pytest in GitHub Actions. Test Alembic migrations and
   SQLAlchemy transactions against PostgreSQL with Testcontainers.
   Verify upgrades from an empty database and a populated previous release.
   Check data preservation, repeat upgrades, model drift and compatibility
   with both the candidate and rollback application versions.
2. Create the AWS environment with Terraform, including the network, ECS,
   storage, and private access. Verify that both single-part and multipart
   uploads use the selected [S3 encryption key](02-system-design.md#42-network-and-access).
   Check that both paths use S3 Bucket Keys.
   Deploy the [main frontend and API](02-system-design.md#43-deployment)
   separately through GitHub Actions. Check both services over Tailscale.
   Run the [release and rollback drills](#release-and-rollback-drills).
3. Define the [API](03-api-design.md) and [data model](04-data-model.md) for
   standard files. Leave room for protected items.
4. Build folders and enforce path locks for standard files before enabling
   transfers and deletion. Complete support for conversion locks in stage 3.
   Test resumable uploads, downloads, and previews.
5. Set up [OpenTelemetry](02-system-design.md#44-monitoring) for metrics,
   logs and traces. Verify Python logging and exporter compatibility on
   ARM64 before pinning the Collector image. Check retention and sampling.
   - Coordinate the scrape job and dashboard in `ai-homelab`. Confirm the
     Mac mini can scrape every 15 seconds and other devices cannot. Check
     that neither the OTLP receiver nor metrics are exposed on port 443.
   - Trace a synthetic storage failure through FastAPI to S3. Find the
     matching CloudWatch log by trace ID. Verify that unsampled failures
     are logged once and no signal contains test filenames or secrets.
   - Run a maximum-size transfer and measure memory, throughput and API
     latency. Repeat with the Mac mini unreachable, the Collector stopped
     and AWS telemetry exports blocked in separate trials. Confirm transfers
     continue, queues stay bounded and AWS alerts work without the Mac mini.
6. Configure health and cost alerts and
   [database backups](02-system-design.md#45-backup-and-recovery). Test a restore.

### Stage 2: protected files

**Outcome:** the owner can create protected folders, upload protected files,
and unlock them from any authorized device.

| Area | Requirements |
| --- | --- |
| Transfers and deletion | FR-2.3.2, FR-4.6.1 through FR-4.6.3, FR-6.3.1 |
| Protection and sessions | FR-7.1.3, FR-7.2.1 through FR-7.2.3, FR-7.2.5 through FR-7.2.7, FC-7.2.1 |
| Password and recovery | FR-7.3.1, FR-7.3.2, FR-7.3.5, FR-7.3.6, FR-7.4.1 through FR-7.4.4, FR-7.4.6, FC-7.3.1 through FC-7.3.5 |
| Performance | NFR-12.1.2, NFR-12.2.1, NFR-12.2.2 |
| Privacy | NFR-7.1.1, NFR-7.1.2, NFR-7.1.4, NFR-7.3.1 |

1. Finalize the [encryption design](02-system-design.md#33-encryption) from the
   prototype results.
2. Isolate [Secure Vault](02-system-design.md#34-secure-vault) from the
   main interface. Deploy the third container on the same EC2 instance.
   Test all three [private hostnames](02-system-design.md#42-network-and-access)
   over HTTPS from authorized and unauthorized devices. Verify that the
   Vault serves only its own build and that main and API deployment roles
   cannot replace it. Test API calls and live updates from each frontend.
   Check that neither frontend nor the Collector has drive data access.
   Repeat the load test with all four containers running.
   Build [master password setup](#master-password-setup-and-verification),
   recovery, and session locking.
   Test [Vault authorization](02-system-design.md#vault-authorization)
   in Safari and Chrome. Verify that the main origin cannot use a valid
   Vault cookie for protected reads or changes. Reject forged state changes,
   invalid origins and expired or revoked sessions. Confirm that a backend
   restart locks the Vault and that locked uploads still follow FR-4.6.1.
   Test [server-assisted restoration](02-system-design.md#334-unlocked-sessions)
   after refresh, opening another tab and returning from the main interface.
   Verify the original deadline survives. Try a missing cookie, expired
   session, missing or corrupt ciphertext, and a lock during restoration.
   Each must leave the Vault locked without discarding the public key pin.
3. Deliver credential changes through the [notification workers](02-system-design.md#323-live-updates).
   Verify that tabs on both origins share one inactivity timer while other
   profiles remain independent. Test closing the last tab, suspension and
   reopening before and after the grace deadline on each supported platform.
   Verify one connection per open interface per profile, cross-device locking,
   recovery key replacement and reconnection before enabling protected files
   on multiple devices.
4. Implement [drive public key verification](02-system-design.md#drive-public-key-verification)
   before protected uploads. Test new and cleared profiles, a substituted
   public key with a matching service fingerprint, and mismatched key pairs.
   Verify that both recovery and password changes preserve the pin.
5. Add protected uploads, folders, previews, and downloads. Implement the
   [navigation prompt](02-system-design.md#34-secure-vault) in both
   directions. Test both choices and blocked tabs on supported browsers.
   Run AC-7.3.10 and AC-7.3.11 here and AC-7.3.12 during stage 3.

### Stage 3: concurrent use and conversion

**Outcome:** every open page stays current, conflicting changes are blocked,
and existing items can gain or lose protection.

| Area | Requirements |
| --- | --- |
| Locks and conflicts | FR-2.4.1 through FR-2.4.5, FR-6.2.3, FC-2.4.1 |
| Live updates | FR-5.5.1, FR-5.5.2, FR-8.3.1, FR-8.3.2 |
| Performance | NFR-12.1.3 |
| Direct links | FR-1.2.1 through FR-1.2.3, NFR-1.2.1 |
| Protection changes | FR-7.1.1, FR-7.1.2, FR-7.1.4 through FR-7.1.6, FR-7.2.4, FR-7.2.8, FR-7.5.1 through FR-7.5.7, NFR-7.1.3 |

1. Extend the locking rules to conversions and verify stale edit rejection.
2. Extend live updates to folder listings and previews.
3. Add direct links.
4. Add protection conversion and removal, which depend on the locks.
   Extend the navigation prompt to active and resumable conversions.
   Run AC-7.2.22 through AC-7.2.24, including mobile tab suspension tests.

## Release and rollback drills

Exercise the [deployment workflow](02-system-design.md#43-deployment)
in a temporary environment with synthetic data. Repeat as services arrive.

1. Confirm the migration task fits on the host, runs once with the release
   digest and completes before the new API starts. Test concurrent releases,
   an already-current schema and a migration failure. Verify failed or
   uncertain migrations block deployment and trigger an alert.
2. Force startup and post-deployment smoke test failures separately.
   Verify automatic recovery to the recorded safe image, unchanged data
   and a compatible schema. Confirm unsafe rollback targets are rejected.
3. Check readiness, file round trips, access denial and live updates.
   From stage 2, include encrypted files and key packages from the previous
   release. Use only test credentials and verify locked access stays denied.
4. Simulate a destructive change and verify the approval gate. Rehearse
   recovery with cleanup disabled and check that stale credentials and
   deletion jobs cannot take effect after restoration.

## Performance verification

Use the [reference workload and API budgets](02-system-design.md#48-performance-budgets)
and [acceptance scenarios](01-requirements.md#712-performance). Review misses
after each stage before proposing any numeric release threshold.

1. **Stage 1.** Establish the AWS baseline with standard files. Drive API
   requests with k6 and collect server timings from unsampled latency
   histograms. Record browser timings separately using the Performance API.
   Compare idle and transfer CPU and memory in Grafana. Test increasing
   file sizes through 10 GiB and repeat folder navigation under load.
2. **Stage 2.** Repeat transfers with protected files. Test unlock,
   restoration, lock, first progress and interrupted upload recovery on
   each supported browser and device. Verify download integrity.
3. **Stage 3.** Measure cross-device refresh from the successful change
   to the updated view. Repeat earlier benchmarks on the release build.

Record the build, device, browser, network measurements, sample counts,
error counts and results by operation. Keep failures visible alongside
latencies. Investigate misses and rerun after changes.

## Master password setup and verification

Follow the [validation design](02-system-design.md#335-master-password-validation)
and use the [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
as the supplementary review guide. Track results against the
[PRD acceptance criteria](01-requirements.md#7-success-metrics-and-acceptance-criteria).

1. Build the shared validator and package the local blocklist. Test
   AC-7.3.5 through AC-7.3.7 with synthetic credentials. Include composed and decomposed
   accents, multi-code-point emoji, and passwords at both length boundaries.
2. Integrate setup, change, reset, and unlock. Run AC-7.3.1
   through AC-7.3.4 and AC-7.4.1 through AC-7.4.4. Confirm rejected
   changes leave the old password and recovery key
   usable. Retest unlock after a simulated blocklist update and run AC-7.3.8.
3. Test the [recovery key dialog](01-requirements.md#recovery-key-dialog)
   with synthetic keys. Run AC-7.4.5 through AC-7.4.7 and verify that the
   session locks in AC-7.2.6 preserve the one-time display in AC-7.4.1.
4. Run AC-7.3.9 with network and logging inspection. Verify the validator
   works with outbound requests disabled. Inspect client code for password
   logging, telemetry, and remote screening calls.
5. Repeat the applicable checks on each NFR-8.5.1 combination. Record browser,
   platform, blocklist version, and pass or fail results without secrets.
