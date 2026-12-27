# Cloud Drive V1 — System Design

## Architectural principles

### Storage provider independence

Keep provider-specific storage operations separate from file and folder
management. This allows a future migration to preserve original files,
metadata, and folder hierarchy without changing how the owner organizes
the library.

V1 can use a single storage provider while meeting the
[portability requirement (NFR-202)](01-requirements.md).

### Owner access and future accounts

V1 delegates [owner access (FR-501)](01-requirements.md#direct-link-behavior)
to the private network. Tailscale is the planned provider. Configure
[Tailscale grants](https://tailscale.com/docs/features/access-control/grants)
so only the owner’s authorized devices can reach Cloud Drive. Check for
broader rules and block direct public access to the app, API, and storage.

Map authorized requests to the single owner’s library. This trusts whoever
is using an authorized device. Network access never unlocks protected items
or replaces the master password (FR-605).

Keep library ownership explicit so a future sign-in flow can associate the
existing library with the owner's account. A public URL must still require
authorization for every library operation. If registration is added, each
new account should start with its own private library.

### Live updates and stale changes

Use Server-Sent Events (SSE) for [FR-906 and FR-907](01-requirements.md#file-folder-and-access-requirements).
Each open page subscribes to an owner-scoped stream through the same
private access checks as the API. Continue to submit changes through the API.

- Record a change notification in the same transaction as each shared
  state change. After commit, deliver it to every connected page, including
  the initiating page. Include a sequence number, change type, and opaque
  identifiers for affected resources, including both parents of a move.
  Omit names, paths, file contents, and secrets.
- Treat notifications as prompts to fetch current state. Refresh affected
  views in place using the receiving session’s permissions. Keep ordinary
  lock and unlock actions local to the browser session. Apply a password
  change or reset across sessions under FR-614 before rendering protected data.
- Associate each recovery key dialog with a nonsecret key version. Include
  that version in replacement events and session refreshes. Apply
  [FR-622](01-requirements.md#recovery-key-replacement-notification) only
  to older dialogs. Check the version before redisplaying a suspended dialog.
  Keep the key itself out of events. Distinguish regeneration from password
  changes and resets so only the latter trigger FR-614.
- Track the open preview by stable file ID and watch its ancestor IDs.
  Apply [FR-305 and FR-306](01-requirements.md#file-folder-and-access-requirements)
  on notification and reconnection. On deletion or loss of access, stop
  playback and detach the viewer before refreshing the folder. Discard late
  preview responses so they cannot reopen the viewer. For accessible moves
  and renames, refresh the path and current link without reloading the viewer.
- If SSE disconnects, reconnect and check reachability through an uncached
  Cloud Drive API request. An SSE interruption alone does not trigger
  [FR-621](01-requirements.md#connectivity-loss-and-recovery). On confirmed
  loss of connectivity, lock the session locally across tabs without waiting
  for the server. On reconnect, refresh password status and session state
  before accepting an unlock attempt.
- On stream connection, reconnection, a sequence gap, or page resumption,
  refresh session state and visible resources. Buffer incoming notifications
  during the refresh and process changes newer than the snapshot. Ignore
  duplicates and discard stale responses.

For [FR-411](01-requirements.md#file-folder-and-access-requirements), use
optimistic concurrency control alongside modification locks. Capture the
item ID and revision when editing starts. A live refresh must not replace
the revision attached to a pending edit. Atomically check that revision
when acquiring the modification lock, before opening a deletion dialog or
applying another change. Reject stale requests even if the previous lock
has already been released. Changes to unrelated items do not invalidate the edit.

### Transfer path locks

For [FR-410](01-requirements.md#file-folder-and-access-requirements), track
each transfer by its upload reservation or source file ID and the IDs of
every folder on its path. Keep protected names confidential under NFR-601.
Check for conflicting modifications and register the path in one atomic
operation. Transfers can share ancestors. When a transfer ends, remove
only its own restrictions so other transfers retain their locks.

### Direct link validity

Keep internal item IDs stable. Use opaque links that identify the item
and the version of its path without exposing protected names. A successful
rename or move changes the path version for the item and its descendants.
After network authorization, return HTTP 404 with the standard error page
for a missing item or stale path version under
[FR-503](01-requirements.md#direct-link-behavior). Reusing a path must
never reactivate an old link.

### Abandoned upload cleanup

[S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html)
measures multipart upload age from initiation. Its `DaysAfterInitiation`
rule cannot check whether an upload is active or resumable. A one-day
abort rule alone cannot guarantee [FC-101 and FC-102](01-requirements.md#file-constraints).

Proposed V1 design

- Enforce [FR-109, FR-111, and FR-112](01-requirements.md#file-folder-and-access-requirements)
  together. Check availability, reserve the destination name, and register
  the upload atomically. Apply the same name comparison to reservations
  and existing items (FC-707), preserving protected name confidentiality
  under NFR-601. On success, transfer the reservation to the completed file
  in the same operation that makes it visible. Release abandoned reservations
  independently of storage cleanup.
- Track each upload’s start time, state, and resume deadline. A successful
  resume returns the upload to active status and clears the old deadline.
- Run a scheduled check for uploads past the cleanup age. Skip active
  uploads and any interruption whose resume deadline is still in the future.
  Canceled and permanently failed uploads have no resume window.
- In one conditional update, recheck eligibility and mark the upload
  for cleanup. A successful resume prevents that update. Once marked,
  reject retries and call [AbortMultipartUpload](https://docs.aws.amazon.com/AmazonS3/latest/API/API_AbortMultipartUpload.html).
  Exclude these uploads from age-only abort rules.

The implementation must account for browsers that disconnect without
reporting an interruption. A stale active record could otherwise block
cleanup, keep the destination folder restricted under FR-109, and prevent
the owner from starting another upload under FR-111.

### Active downloads

Track each download separately under the source file’s stable ID. Register
the transfer before sending bytes. Coordinate registration with modification
checks on the file and its ancestors so a conflicting change and a download
cannot both start. Allow simultaneous readers under
[FR-203 and FR-204](01-requirements.md#file-folder-and-access-requirements).

Remove only the affected transfer record on completion, failure, or
cancellation. Make repeated notifications safe. If a browser disappears
without reporting an outcome, reconcile the record with the component
serving the transfer. Release abandoned records automatically once the
transfer has ended. A session lock, a closed tab, or expiration of the
FC-401 modification lock alone does not establish that a download ended.

### Master password validation

Use the [PRD policy](01-requirements.md#master-password-policy) as the
source of release rules. The [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html#implement-proper-password-strength-controls)
provides supplementary implementation guidance. Network authorization
(FR-501) remains separate from unlocking encrypted data.

- Use one browser-side validator for all new passwords. Normalize both
  entries to Unicode NFC before counting code points, comparing entries,
  checking the blocklist, or deriving keys. Apply the same normalization
  when unlocking or verifying an existing password. Preserve spaces and case.
- Bundle a versioned blocklist with the client. Review it for updates at
  release time. A local list covers known entries only. Avoid external
  password checks, including requests containing hash prefixes (NFR-604).
- Apply new-password screening only when setting a password. A blocklist
  update must leave existing passwords usable for unlock and recovery
  key regeneration. Validate before replacing credentials or rotating keys.
- Support password managers and paste. Give actionable feedback such as
  “This password is too common. Choose a longer, unique passphrase.”
  Exclude password values from diagnostics and telemetry.
