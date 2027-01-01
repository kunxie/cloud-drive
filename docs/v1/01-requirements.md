# Cloud Drive V1 — Product Requirements Document

| Field | Value |
| --- | --- |
| Status | In Progress |
| Revision | 0.107 |
| Owner | Kun Xie |
| Last updated | 2026-12-31 |

## 1. Overview

Cloud Drive is a private, cross-platform cloud storage service for storing,
organizing, previewing, retrieving, and selectively encrypting personal files.

V1 provides one responsive web application. Standard and protected items
share the same folder hierarchy, visual design, and navigation.
Future versions may add native apps for iOS, macOS, and other platforms.

## 2. Problem Statement

I want one private place to organize my documents, photos, and videos so
I can find them from my phone or laptop. When filenames look alike, I want
to preview a file before downloading it. Even if my browser cannot display
the file, I still need to download the original.

I want to choose which files and folders need extra protection so that my
sensitive files stay private even if someone obtains a copy of my cloud
storage. I want to browse my other files without entering an extra password.

## 3. Goals and Non-Goals

**V1 goals**

- Upload files to a chosen folder and see whether the transfer succeeded.
- Organize files in nested folders and browse them from another device.
- Preview supported files in the browser.
- Download unchanged originals, including files without preview support.
- Choose extra encryption for individual files or entire folders.

**Out of scope for V1**

- Public internet access and in-app sign-in
- User registration, account management, and permission administration
- Native mobile and desktop apps
- Background device synchronization and automatic photo and video backups
- Public sharing, collaboration, and in-app provider switching
- Media transcoding, document conversion, and custom media players
- In-place editing or replacement of uploaded file contents
- Editing system metadata or adding descriptions, tags, or favorites
- Archive extraction, antivirus scanning, and malware quarantine

Before opening registration, revisit scanning, quarantine, per-user storage
quotas, and abuse prevention. Downloaded files may contain malware.

Search, a photo timeline, and bulk export with folder paths are candidates
for later versions. Decisions about maximum transfer duration and stall
timeouts for uploads and downloads are also deferred.

## 4. Target Users and Use Cases

The owner is the only user in V1 and reaches the drive only through a
**private network** (FR-1.1.1). They switch between their own Mac, iPhone, and
iPad (NFR-8.5.1), and are responsible for keeping the master password and
recovery key safe.

- **Organize a trip.** Create a folder under Photos and upload a few
  favorite pictures and videos from a phone, one at a time. Later, preview
  a clip on a laptop to decide which original to download.
- **Resume an interrupted upload.** Lose the connection while uploading a
  large video from a phone. When it returns, continue in the same open page
  without starting over.
- **Retrieve a document.** Open the drive on another device, browse to the
  document’s folder, and download the original. After editing it locally,
  upload the revision as a new file with a distinct name in that folder.
- **Protect sensitive records.** Protect a folder before uploading a medical
  record, then unlock it on another device to preview the record.
- **Protect an existing file.** Realize that a tax document already in the
  drive is sensitive, and protect it in place.
- **Step away from an unlocked device.** Leave a protected file open on a
  laptop. The session locks itself after a period of inactivity and hides
  the file.
- **Recover from a forgotten password.** Use the saved recovery key to set
  a new master password and regain access to protected files.

### Access roadmap

V1 requires private network access. Future versions will stay private
until account management is in place and the security controls for
public access have been reviewed and tested. The owner can then sign in
over the public internet. Files stay private, and protected items still
require a separate unlock. No release is scheduled for this transition.

Registration for other users and public file sharing remain separate
possibilities outside V1.

For V2, consider passkeys, authenticator app codes, and email codes for
owner verification or account recovery. Regaining account access alone
must never reveal encrypted files. Any additional way to unlock protected
items needs its own key recovery design. These options are outside V1.

## 5. Functional Requirements

**Proposed** entries are planned for V1. **Deferred** entries are outside
V1. See the [status definitions and release rule](../README.md#requirement-status).

Each subsection lists its requirements, then any constraints. Apply the
file constraints in 5.2 through 5.6 to the original file before encryption.
Limits are inclusive. Lowering a limit preserves existing items and their
accessibility. If an operation violates a constraint, explain the violation
and leave the affected files and folders unchanged.

Used alone, “lock”, “locked”, and “unlocked” always describe the browser
session. Locks on files and folders are always called **exclusive locks** or
**shared locks**. See [Appendix A](#appendix-a-terminology) for these and
other terms.

### 5.1 Access control

#### 5.1.1 Owner verification

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-1.1.1 | Owner verification | V1 treats anyone granted access to Cloud Drive by the private network as the owner. No separate app sign-in is required. | ![Proposed][proposed] |

#### 5.1.2 Direct links

<table>
<thead>
<tr><th>ID</th><th>Feature</th><th>Requirement</th><th>&numsp;&numsp;Status&numsp;&numsp;</th></tr>
</thead>
<tbody>
<tr>
<td>FR-1.2.1</td>
<td>Direct file links</td>
<td>After <a href="#direct-link-behavior">access checks</a>, open the file preview under FR-5.1.1 or offer the original download under FR-5.1.2. Start a download only when the owner explicitly selects it.
<details>
<summary><strong>FR-1.2.1 flowchart:</strong> what happens when the owner opens a file link</summary>

```mermaid
flowchart TD
    open([Owner opens a file link]) --> network{{Network access authorized?}}
    network -- No --> deny[Deny access]
    network -- Yes --> valid{{Link still valid?}}
    valid -- No --> missing[Show 404 Not Found]
    valid -- Yes --> locked{{Protected file in a locked session?}}
    locked -- Yes --> prompt[Show Locked File and ask for the master password]
    prompt -- Wrong password --> prompt
    prompt -- Correct password --> preview{{Preview available?}}
    locked -- No --> preview
    preview -- Yes --> show([Open the preview])
    preview -- No --> download([Offer the original download])
```

This is a summary. See [file links](#file-links) for the full rules.

</details>
</td>
<td><img src="../assets/status/proposed.svg" alt="Proposed"></td>
</tr>
<tr>
<td>FR-1.2.2</td>
<td>Invalid direct links</td>
<td>A successful rename or move invalidates previous links to the file or folder and, for a folder, all its descendants. Opening an invalid link shows the standard “404 Not Found” page without redirecting, prompting for a password, or revealing item details.</td>
<td><img src="../assets/status/proposed.svg" alt="Proposed"></td>
</tr>
<tr>
<td>FR-1.2.3</td>
<td>Getting a link</td>
<td>Every file and folder has its own link. Opening an item shows its link in the browser’s address bar, and the item’s menu offers a copy option. For protected items, offer the copy option only while unlocked. Links never include file names, folder names, or paths, for standard or protected items.</td>
<td><img src="../assets/status/proposed.svg" alt="Proposed"></td>
</tr>
</tbody>
</table>

##### Direct link behavior

Check network access first (FR-1.1.1). For authorized requests, handle
invalid links under FR-1.2.2 before applying the tables below. The browser
session determines whether protected items are unlocked (FR-7.2.1).

<details>
<summary><strong>Direct link flowchart:</strong> what happens when the owner opens a file or folder link</summary>

```mermaid
flowchart TD
    open([Owner opens a direct link]) --> network{{Network access authorized?}}
    network -- No --> deny[Deny access]
    network -- Yes --> valid{{Link still valid?}}
    valid -- No --> missing[Show 404 Not Found]
    valid -- Yes --> locked{{Protected item in a locked session?}}
    locked -- Yes --> prompt[Show Locked File or Locked Folder and ask for the master password]
    prompt -- Wrong password --> prompt
    prompt -- Cancel on a folder link --> root[Return to the drive root, still locked]
    prompt -- Correct password --> type{{File or folder?}}
    locked -- No --> type
    type -- Folder --> folder([Open the folder])
    type -- File --> preview{{Preview available?}}
    preview -- Yes --> show([Open the preview])
    preview -- No --> download([Offer the original download])
```

This is a summary. The tables below have the full rules.

</details>

###### File links

| Network access to Cloud Drive | Browser session | Target file | Result |
| --- | --- | --- | --- |
| Denied or unavailable | Any | Any | Deny access. |
| Authorized | Any | Standard, preview supported | Open the preview. |
| Authorized | Any | Standard, preview unavailable | Offer the original download. |
| Authorized | Locked | Protected | Show “Locked File” and prompt for the master password. |
| Authorized | Unlocked | Protected, preview supported | Open the preview. |
| Authorized | Unlocked | Protected, preview unavailable | Offer the original download. |

Until the owner unlocks, hide the protected file’s name, path, contents,
and other metadata. After a successful unlock, apply the matching unlocked
row above.

###### Folder links

| Network access to Cloud Drive | Browser session | Target folder | Result |
| --- | --- | --- | --- |
| Denied or unavailable | Any | Standard or protected | Deny access. |
| Authorized | Any | Standard | Open the folder directly. |
| Authorized | Locked | Protected | Show “Locked Folder” and prompt for the master password. |
| Authorized | Unlocked | Protected | Open the folder directly. |

Keep the protected folder’s name, path, and contents hidden until unlock.
A correct password unlocks all protected items in this browser session and
opens the requested folder. An incorrect password leaves the prompt open.
Cancel returns the owner to the drive root without unlocking.

### 5.2 File and folder management

#### 5.2.1 Folders and navigation

The folder view shows the current path. The owner can navigate back
to any parent folder, including the root. Empty folders
offer upload and folder creation. Failed operations show what happened and
what the owner can do next.

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-2.1.1 | Folder navigation | Create and browse folders at the root and inside other folders. | ![Proposed][proposed] |

**Constraints**

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-2.1.1 | Maximum folder depth | The configurable maximum defaults to 5 levels. The root is level 0. Each nested folder adds one level. Files do not add a level. | ![Proposed][proposed] |
| FC-2.1.2 | Maximum relative path length | The configurable maximum defaults to 1,024 UTF-8 bytes. Count the original names from the root through the target file or folder, including one `/` between names and no leading or trailing separator. | ![Proposed][proposed] |

Check FC-2.1.1 and FC-2.1.2 on creation, upload, rename, and move. Include
all affected descendants.

#### 5.2.2 Rename and move

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-2.2.1 | Rename and move | Rename files and folders and move them between folders without changing file contents. | ![Proposed][proposed] |
| FR-2.2.2 | Move validation | Prevent moving a folder into itself or a descendant. | ![Proposed][proposed] |

#### 5.2.3 Deletion

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-2.3.1 | Permanent deletion | Selecting Delete opens a confirmation dialog warning that deletion cannot be undone. For a folder, the warning covers all files and subfolders at every level. Canceling or dismissing the dialog leaves everything unchanged. | ![Proposed][proposed] |
| FR-2.3.2 | Protected deletion | If the selection or any descendant is protected, the current browser session must be unlocked at confirmation. If locked, prompt for the master password before showing the confirmation dialog. A failed or canceled unlock leaves the entire selection unchanged. | ![Proposed][proposed] |
| FR-2.3.3 | All-or-nothing deletion | After confirmation, remove the entire selection from the drive in one step. Report success as soon as all items and descendants are inaccessible and their storage cleanup is scheduled. If either step fails, report failure and leave everything intact. Permanently remove stored contents in the background, retrying after failures or restarts until cleanup succeeds. Cleanup delays never restore access or prevent name reuse. | ![Proposed][proposed] |

#### 5.2.4 Locks and concurrency

This table summarizes what the owner can do with an item, from any tab or
device, while another operation holds a [lock](#a3-locks-and-concurrency) on it.

| New action | Shared lock held by an upload, a download, or a move into the folder | Exclusive lock held by a rename, move, deletion, or protection change |
| --- | --- | --- |
| Browse or preview | Allowed | Allowed |
| Start a download | Allowed | **Blocked** (FR-6.2.3) |
| Start an upload into the folder | Allowed, but only one upload can run at a time (FR-4.5.2) | **Blocked** (FR-2.4.1, FR-2.4.3) |
| Rename, move, delete, or change protection | **Blocked** (FR-2.4.1, FR-2.4.4) | **Blocked** (FR-2.4.1, FR-2.4.3) |

Blocked actions are never queued. The owner tries again after the lock ends.

<details>
<summary><strong>Exclusive lock diagram:</strong> how an exclusive lock starts and ends</summary>

```mermaid
stateDiagram-v2
    [*] --> Held: Change submitted or delete dialog opens
    Held --> Held: Lease renewed while the operation is active
    Held --> Released: Operation succeeds, fails, or is canceled
    Held --> Expired: Lease not renewed in time
    Released --> [*]: Other operations can start
    Expired --> [*]: Other operations can start, and the old one is rejected
```

For example, a laptop crashes while moving a folder. Nothing renews the
lease, so the lock expires (FC-2.4.1) and a phone can change the folder. If the
laptop returns, its old move is rejected (FR-2.4.2). Protection conversions
have no lease and follow FR-7.5.6 instead.

</details>

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-2.4.1 | Exclusive lock | Place an [exclusive lock](#a3-locks-and-concurrency) on an item across tabs, browsers, and devices when its rename, move, or protection change is submitted. For a folder, include everything inside it. For a move, also place a shared lock on the destination folder and every folder above it until the move ends. Reject conflicting changes and new uploads immediately without queuing them. Explain which operation is in progress and ask the owner to try again later. For deletion, follow FR-2.4.3. For downloads, follow FR-6.2.3. | ![Proposed][proposed] |
| FR-2.4.2 | Exclusive lock lease | Each exclusive lock has a time-limited [lease](#a3-locks-and-concurrency) (FC-2.4.1). Automatically renew the lease while the operation is active. Release the lock immediately on completion, failure, or cancellation. Once its lease expires, an exclusive lock cannot authorize further changes. Session locks and the shared locks in FR-2.4.4 do not affect the lease. Browsing, previewing, and downloading do not place an exclusive lock. Protection conversions follow FR-7.5.6 instead. | ![Proposed][proposed] |
| FR-2.4.3 | Exclusive lock for deletion | After any required session unlock, place an exclusive lock on the selection and all descendants before opening the deletion dialog. Renew its lease while the dialog is open and through deletion. Block changes to the selection, including changes through an ancestor, uploads, folder creation, and moves into, out of, or within the folder tree. Canceling or dismissing the dialog releases the exclusive lock immediately. If the lease expires, discard the pending confirmation and require a new deletion request. | ![Proposed][proposed] |
| FR-2.4.4 | Shared lock for transfers | Each upload or download places a [shared lock](#a3-locks-and-concurrency) on the filename and every folder on its path across all tabs and devices. Reject attempts to rename, move, delete, or change protection on the file or any of those folders without interrupting the transfer. Unrelated items remain editable. Several transfers can hold shared locks on the same folder. The folder can change only after the last of them releases its shared lock under FR-4.5.1 or FR-6.2.2. | ![Proposed][proposed] |
| FR-2.4.5 | [Optimistic concurrency control](#a3-locks-and-concurrency) | Reject a rename, move, deletion, or protection change if the target was renamed, moved, or changed protection since the owner began the action. Ask the owner to refresh and retry. If the target was deleted, report that it no longer exists. Never apply the action to a replacement item. | ![Proposed][proposed] |

**Constraints**

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-2.4.1 | Exclusive lock lease duration | The lease on an exclusive lock expires after a configurable interval since the lock was placed or the lease was last renewed, whichever is later. V1 defaults to 60 seconds. This limit does not apply to protection conversions (FR-7.5.6). | ![Proposed][proposed] |

### 5.3 File properties and naming

#### 5.3.1 Names

Measure each individual name including any extension and excluding the
parent path.

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-3.1.1 | Minimum filename length | 1 character | ![Proposed][proposed] |
| FC-3.1.2 | Maximum filename length | 255 bytes when encoded in UTF-8 | ![Proposed][proposed] |
| FC-3.1.3 | Prohibited filenames | Reject filenames that violate the [cross-platform naming rules](#cross-platform-naming-rules). | ![Proposed][proposed] |
| FC-3.1.4 | Duplicate filenames | Reject duplicate names among files and folders in the same parent folder. Use Unicode canonical normalization and ignore case only when comparing names. Preserve the exact name supplied at creation, upload, or the latest rename for storage, display, and download. Allow the same name in different folders. | ![Proposed][proposed] |
| FC-3.1.5 | Hidden files | Accept hidden files, including dotfiles such as `.env`. | ![Proposed][proposed] |
| FC-3.1.6 | Extensions | Accept files without extensions, such as `README`. | ![Proposed][proposed] |
| FC-3.1.7 | Unicode support | Support international characters, including Chinese characters and emoji. | ![Proposed][proposed] |
| FC-3.1.8 | Folder naming | Apply the same naming constraints to files and folders. | ![Proposed][proposed] |
| FC-3.1.9 | Naming consistency | Apply naming constraints during creation, upload, rename, and move operations. | ![Proposed][proposed] |
| FC-3.1.10 | Name conflict message | For uploads, folder creation, renames, and moves, use the same message for any existing or reserved name, whether standard or protected. Display **“This name is unavailable in the destination folder. Choose another name and try again.”** Reveal no details about the conflicting item or reservation. | ![Proposed][proposed] |

##### Cross-platform naming rules

Reject a file or folder name if it meets any of these conditions.

- It contains `<`, `>`, `:`, `"`, `/`, `\`, `|`, `?`, `*`, or a control character
  (U+0000–U+001F or U+007F–U+009F).
- It contains only whitespace or ends with a space or period. This includes
  `.` and `..`. A leading period is allowed, as in `.env`.
- The part before the first period, or the entire name if there is no period,
  matches a reserved device name regardless of case. Reserved names are
  `CON`, `PRN`, `AUX`, `NUL`, and `COM` or `LPT` followed by a single digit
  from `1` to `9` or by `¹`, `²`, or `³`. This also rules out `nul.txt`
  and `COM1.tar.gz`.

#### 5.3.2 Size

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-3.2.1 | Minimum file size | 0 bytes (empty files allowed) | ![Proposed][proposed] |
| FC-3.2.2 | Maximum file size | The per-file limit is configurable. V1 defaults to 10 GiB (10,737,418,240 bytes). | ![Proposed][proposed] |

#### 5.3.3 File types

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-3.3.1 | File types | Allow any file type for storage subject to the upload constraints and the [file safety requirements](#69-file-safety). Evaluate preview eligibility separately. | ![Proposed][proposed] |

### 5.4 Upload

<details>
<summary><strong>Upload diagram:</strong> how an upload starts, resumes, and ends</summary>

```mermaid
stateDiagram-v2
    [*] --> Checking: Owner selects a file
    Checking --> Rejected: A check fails
    Checking --> Active: All checks pass
    Active --> Interrupted: Connection drops
    Interrupted --> Active: Resumes before the deadline
    Active --> Completed: Last part arrives
    Active --> Ended: Canceled, page closed, or failed permanently
    Interrupted --> Ended: Canceled, page closed, or deadline passes
    Completed --> [*]: File appears in the folder
    Ended --> [*]: No file appears
    Rejected --> [*]: Nothing is uploaded
```

| Stage | What happens | Rules |
| --- | --- | --- |
| **Checking** | Check the name, size, and path, whether another upload is running, and whether the folder is being changed. An upload into a protected folder also needs an unlocked session. | FR-4.1.1, FR-4.1.3, FR-4.5.2, FR-4.6.1, FR-2.4.1, FR-2.4.3 |
| **Active** | Show progress. Reserve the filename and hold a shared lock on the destination. | FR-4.1.2, FR-4.5.1, FR-4.5.3 |
| **Interrupted** | Keep the reservation and shared lock while the upload can still resume. | FR-4.3.1, FC-4.3.1 |
| **Completed** | The file takes the reserved name, and the shared lock is released. | FR-4.5.3, NFR-4.1.1 |
| **Ended** | Release the name and shared lock. Remove partial data later. | FR-4.4.2, FR-4.5.3, FC-4.3.2 |

This is a summary. The requirements below have the full rules.

</details>

#### 5.4.1 Single upload

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.1.1 | Single file | Upload a single file into the current folder subject to the [file constraints](#53-file-properties-and-naming). | ![Proposed][proposed] |
| FR-4.1.2 | Progress | Show progress and a clear completion or failure message. | ![Proposed][proposed] |
| FR-4.1.3 | Name conflict | Reject uploads that conflict with an existing file or folder under FC-3.1.4. Show the message in FC-3.1.10. | ![Proposed][proposed] |

#### 5.4.2 Batch upload

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.2.1 | Batch upload | Select multiple files for upload and see each result separately. | ![Deferred][deferred] |

#### 5.4.3 Resume and cleanup

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.3.1 | Resume | When the connection returns before expiration, automatically resume from the last completed part in the same open page. Offer manual retry if automatic recovery fails. Reloading or closing the page requires a fresh upload. It ends the old upload immediately when Cloud Drive can detect it, and otherwise no later than the resume deadline (FC-4.3.1). | ![Proposed][proposed] |

**Constraints**

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-4.3.1 | Resume timeout | The configurable resume window defaults to 30 minutes from interruption. Failed retries do not extend it. Once the window expires, the owner must restart from the beginning. The same window applies to protection conversions (FR-7.5.4). | ![Proposed][proposed] |
| FC-4.3.2 | Cleanup policy | Automatically remove abandoned upload data after a configurable interval from upload initiation, defaulting to one day. Never clean up an active upload or one still eligible to resume under FC-4.3.1. If the interval has elapsed, wait until the upload is neither active nor resumable. Cleanup may occur asynchronously. Apply the same policy to partial encrypted copies from protection conversions, measured from the start of the conversion. | ![Proposed][proposed] |

#### 5.4.4 Cancel

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.4.1 | Cancel | Let the owner cancel an active or resumable upload from any authorized tab, browser, or device. When an upload blocks a new one under FR-4.5.2, offer cancellation and require confirmation. Apply FR-4.6.3 while locked. Notify the original tab of remote cancellation immediately if connected or when it reconnects. | ![Proposed][proposed] |
| FR-4.4.2 | Cancellation outcome | Cancellation and completion cannot both succeed. Once canceled, an upload cannot accept more data, resume, or complete. If completion wins, report that the upload already finished and leave the file intact. A cancellation request applies only to the upload shown for confirmation. | ![Proposed][proposed] |

#### 5.4.5 Concurrency

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.5.1 | Shared lock on destination | Keep the FR-2.4.4 shared lock on the destination path while an upload is active or resumable. For blocked folder changes, explain why the upload prevents the change and when to retry. Handle filename conflicts under FR-4.5.3. | ![Proposed][proposed] |
| FR-4.5.2 | One upload at a time | While an upload is [active or resumable](#a4-transfers), reject new uploads across all folders, tabs, browsers, and devices. Explain that the owner must finish or cancel the current upload. Do not queue new uploads. Allow the next upload as soon as the current one ends, without waiting for cleanup. A protection conversion (FR-7.5.1) counts as an upload under this rule, so neither can start while the other is active or resumable. | ![Proposed][proposed] |
| FR-4.5.3 | Filename reservation | [Reserve](#a3-locks-and-concurrency) the destination filename while the upload is active or resumable. Across all tabs and devices, reject any creation, rename, or move that would claim that name in the same folder under FC-3.1.4. Show the conflict message in FC-3.1.10. On success, the completed file takes the name. Otherwise, release the name as soon as the upload ends, without waiting for cleanup. | ![Proposed][proposed] |

#### 5.4.6 Uploads during session lock

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-4.6.1 | Starting while locked | While locked, allow standard uploads into a standard folder. Allow protected uploads there after browser verification (FR-7.3.5). To start an upload into a protected folder, unlock the session with the master password first. | ![Proposed][proposed] |
| FR-4.6.2 | Session lock during upload | A manual or automatic session lock leaves active uploads running while the page stays open. Previously authorized uploads can resume while locked under FR-4.3.1. A session lock never changes the FC-4.3.1 deadline. | ![Proposed][proposed] |
| FR-4.6.3 | Progress while locked | Keep progress visible. For protected uploads, show “Protected File” and the percentage. Hide filenames and destination paths, including in completion and error messages. Standard uploads keep their filenames. | ![Proposed][proposed] |

### 5.5 Preview

#### 5.5.1 Formats and fallback

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-5.1.1 | Supported formats | Preview [supported formats](#supported-formats) by opening the original file, within the limits in FC-5.2.1 and using only the browser’s built-in viewers and playback controls. When the preview closes, return to the file’s current parent folder or the nearest accessible ancestor, including the root. | ![Proposed][proposed] |
| FR-5.1.2 | Fallback | When a file cannot be previewed, show the matching [fallback message](#preview-fallback-messages) with a **Download** button for the original file. | ![Proposed][proposed] |

##### Supported formats

| Category | Supported formats | Default maximum preview size (FC-5.2.1) |
| --- | --- | ---: |
| Images | JPEG, PNG, WebP, GIF | 50 MiB |
| PDF | PDF | 50 MiB |
| Plain text | `.txt` | 5 MiB |
| Audio | MP3 | 100 MiB |
| Video | MP4 with H.264 video and AAC audio | 500 MiB |

All other formats are download-only, even if the browser can display them.
Examples include HEIC, MOV, HEVC video, Office documents, and archives.
Opening a protected preview or starting a protected download requires an unlocked session.
If a native preview fails or cannot be safely isolated, follow FR-5.1.2 and NFR-9.4.1.

##### Preview fallback messages

| Situation | Message |
| --- | --- |
| The file type is not in [Supported formats](#supported-formats), regardless of file size | **“Preview isn’t available for this file type. Download the file to open it.”** |
| The file exceeds its category’s preview limit (FC-5.2.1) | **“This file is too large to preview. Download the file to open it.”** |
| The file type is listed, but the preview fails, cannot be safely isolated, or the contents are unsupported or do not pass NFR-9.1.2, such as an MP4 with HEVC video | **“This file can’t be previewed. Download the file to open it.”** |

#### 5.5.2 Size limits

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-5.2.1 | Maximum preview size | Configure a separate limit for each [preview category](#supported-formats). For both standard and protected files, disable preview if the original size before encryption exceeds the category limit. Use the same limits on every supported device. Preview limits do not affect uploads (FC-3.2.2) or downloads. | ![Proposed][proposed] |
| FC-5.2.2 | Separate size limits | Allow preview and download size limits to differ between standard and protected files or by device. | ![Deferred][deferred] |

#### 5.5.3 Thumbnails

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-5.3.1 | Thumbnails | Show thumbnails for supported images and videos when browsing folders, subject to FR-7.2.1. Show a generic icon when a thumbnail is unavailable. Thumbnail generation failure must not prevent file upload. | ![Deferred][deferred] |

#### 5.5.4 Additional details

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-5.4.1 | Additional details | Show details such as user-defined tags and descriptions when browsing folders or previewing files, subject to FR-7.2.1. | ![Deferred][deferred] |

#### 5.5.5 Changes while open

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-5.5.1 | Loss of access | As soon as the page learns that the file was deleted or became protected while the session is locked, stop playback, clear the preview, and close it under FR-5.1.1. Include changes inherited from a parent folder. For deletion, show **“This file has been deleted and is no longer available.”** For protection, hide the name and path and show **“This file is now protected. Unlock to preview it again.”** Offer Unlock and Dismiss. | ![Proposed][proposed] |
| FR-5.5.2 | Continued access | Keep the preview open when protection is removed or added in an unlocked session. After a rename or move of the file or an ancestor, keep the preview open and update the name and path if the session still has access. Otherwise apply FR-5.5.1. | ![Proposed][proposed] |

#### 5.5.6 Optimized previews

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-5.6.1 | Smaller preview copies | Store a smaller copy of a file for preview so files above the FC-5.2.1 limits can be previewed. Downloads still provide the original file. | ![Deferred][deferred] |
| FR-5.6.2 | Video resolution options | Let the owner choose from several resolutions when playing a video. | ![Deferred][deferred] |

### 5.6 Download

#### 5.6.1 Original files

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-6.1.1 | Original file | Download the original file with its current name from the folder view. | ![Proposed][proposed] |

**Constraints**

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-6.1.1 | Download size | Apply no separate download size limit. Every stored file, standard or protected, can be downloaded on every supported device. | ![Proposed][proposed] |

#### 5.6.2 Concurrency

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-6.2.1 | Shared lock on source | Place the FR-2.4.4 shared lock on the source path. For blocked changes, show **“This file is currently being downloaded. Wait for the download to finish or cancel it before making changes.”** Allow authorized previews and additional downloads of the same file. | ![Proposed][proposed] |
| FR-6.2.2 | Shared lock duration | Place the FR-6.2.1 shared lock when the first download starts. Keep it through any session lock until the last active download of that file completes, fails, or is canceled. Release it immediately afterward. | ![Proposed][proposed] |
| FR-6.2.3 | Download during a change | Do not start a download while the file is under an exclusive lock (FR-2.4.1, FR-2.4.3, FR-7.5.6), including one placed through a parent folder. Show a prompt that names the operation, such as **“This file can’t be downloaded because it is being renamed. Try again later.”** Do not queue the download or start it automatically. Allow it as soon as the exclusive lock is released, whether the operation succeeded, failed, or was canceled, or when its lease expires. If the file was deleted, report that it no longer exists. | ![Proposed][proposed] |

#### 5.6.3 Downloads during session lock

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-6.3.1 | Session lock during download | A protected download started while unlocked continues through any session lock covered by FR-7.2.4. Cloud Drive hides protected details throughout the locked session under FR-7.2.1. | ![Proposed][proposed] |

### 5.7 Encryption

#### 5.7.1 Protecting items

All items are owner-only. See the [protection terms](#a2-protection).
**Standard** is the default outside protected
folders. **Protected** adds client-side encryption. Protection belongs to each file or
folder. Lock status belongs to the browser session.

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-7.1.1 | Selection | The owner can protect files before upload, folders at creation, and existing standard files or folders. After browser verification (FR-7.3.5), the owner can add protection to existing standard items while locked without entering the password. The session stays locked. Show which items are protected. | ![Proposed][proposed] |
| FR-7.1.2 | Inheritance | A protected folder automatically protects every file and subfolder inside it, at every level. This includes items added or moved in later. Moving in standard items follows FR-7.5.1. | ![Proposed][proposed] |
| FR-7.1.3 | Moves | Files and folders stay protected when moved out of a protected folder. Everything inside a moved folder stays protected too. | ![Proposed][proposed] |
| FR-7.1.4 | Removal | Removing protection makes only the selected file or folder standard. Existing contents stay protected. The owner must enter the master password and confirm, even when unlocked. Items inside a protected folder must stay protected. Removing protection from a file follows FR-7.5.7. | ![Proposed][proposed] |
| FR-7.1.5 | Changes during session lock | Block new changes to protected items while locked. Require an unlocked session to rename or move a protected item or any folder containing one, or to move any item into a protected folder. Protecting an existing standard item in place does not require unlocking (FR-7.1.1). If the session locks before the owner confirms one of these changes, require unlocking again. | ![Proposed][proposed] |
| FR-7.1.6 | Atomic folder protection | Apply all changes required by FR-7.1.2 or FR-7.1.4 together when adding or removing folder protection. No device may see a partially applied change. If the operation fails, the folder and every descendant retain their original protection settings. | ![Proposed][proposed] |

Protection applies from the time it succeeds. Warn before converting existing
items that earlier copies may remain readable in backups or version history.
For sensitive files, choose protection before the first upload.

#### 5.7.2 Session lock

Each [browser session](#a1-access-and-sessions) starts locked. All Cloud Drive tabs in the same browser
profile on one device share a session. Other profiles, browsers, and devices
have independent sessions except when the master password changes (FR-7.2.3).
Unlocking is separate from owner verification (FR-1.1.1) and leaves stored
copies encrypted.

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-7.2.1 | Session unlock and access | The owner uses one master password to unlock all protected items. Locking stops protected playback and closes protected previews. Standard previews stay open and standard playback continues. While locked, show only “Locked File” or “Locked Folder” for each protected item. Hide names, sizes, timestamps, thumbnails, and all other item metadata. Upload progress follows FR-4.6.3. Block browsing protected folders and starting new protected downloads. Standard items remain accessible. | ![Proposed][proposed] |
| FR-7.2.2 | Session lock | Unlocking or selecting Lock in one tab affects every tab in the session. One click locks all protected items. Only [explicit owner interactions](#inactivity-timer) in Cloud Drive reset the shared five-minute inactivity timer across tabs. Apply the [browser session rules](#browser-session-behavior) when tabs open, refresh, or close and when the timer expires. Background operations and automatic retries do not count as owner activity. | ![Proposed][proposed] |
| FR-7.2.3 | Lock all sessions | A successful master password change or reset automatically locks every browser session on every device, including the session that made the change. Each session must unlock separately with the new password. | ![Proposed][proposed] |
| FR-7.2.4 | Operations during session lock | A manual session lock or inactivity timeout never interrupts an authorized operation already underway. The same rule applies on every device when the master password changes or is reset. Uploads, downloads, and file or folder changes, including protection changes, continue without another password prompt. Authorization covers only the original operation. Keep protected details hidden under FR-7.2.1. Completion never unlocks the session. | ![Proposed][proposed] |
| FR-7.2.5 | Inactivity warning | Show a countdown in all tabs of the unlocked session before the inactivity timer expires. The warning interval is configurable and defaults to 20 seconds. “Stay Unlocked” resets the shared timer without a password. “Lock Now” locks the session immediately. The warning itself never extends the deadline. | ![Proposed][proposed] |
| FR-7.2.6 | Connectivity loss | Apply the [connectivity loss and recovery rules](#connectivity-loss-and-recovery) immediately on confirmed loss of access to Cloud Drive. If only live updates disconnect and the drive remains reachable, reconnect automatically without changing the session’s lock status or inactivity deadline. | ![Proposed][proposed] |
| FR-7.2.7 | Protected item navigation | Open protected items in the current tab by default, subject to FR-7.2.8. The owner may choose another tab. If locked, prompt for the master password and continue to the requested item after unlocking. Returning to standard files preserves the session’s lock status and existing inactivity deadline. | ![Proposed][proposed] |
| FR-7.2.8 | Navigation during an operation | If navigating within Cloud Drive would interrupt an active upload, download or protection change, or prevent an upload or protection change from resuming, offer “Open in new tab” and “Stay here.” Keep the original page open in either case. Otherwise, follow the usual navigation behavior without prompting. | ![Proposed][proposed] |

**Constraints**

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-7.2.1 | Last tab grace period | After the last Cloud Drive tab in a session closes, wait for a configurable interval before locking, defaulting to 10 seconds. If a Cloud Drive tab opens or finishes refreshing in the same browser profile before the interval ends, keep the session unlocked. The grace period never extends the inactivity deadline. Selecting Lock always locks immediately. | ![Proposed][proposed] |

##### Browser session behavior

These rules apply within one browser profile on one device (FR-7.2.2).
Unless otherwise stated, each example begins after the owner unlocks.
Only protected items require unlocking.

<details>
<summary><strong>Browser session diagram:</strong> how a session unlocks, stays unlocked, and locks</summary>

```mermaid
stateDiagram-v2
    state "Inactivity warning" as Warning
    state "Grace period" as Grace
    [*] --> Locked: Session starts
    Locked --> Unlocked: Correct master password
    Unlocked --> Warning: Timeout is near
    Warning --> Unlocked: Owner interacts
    Unlocked --> Grace: Last tab closes or refreshes
    Grace --> Unlocked: Tab returns in time
    Unlocked --> Locked: Immediate lock
    Warning --> Locked: Timeout or immediate lock
    Grace --> Locked: Grace period or timeout ends
```

| State | What happens | Rules |
| --- | --- | --- |
| **Locked** | Protected items stay hidden. Standard items remain accessible. | FR-7.2.1 |
| **Unlocked** | Protected items are accessible in every tab. Owner interactions reset the shared inactivity timer. | FR-7.2.1, FR-7.2.2 |
| **Inactivity warning** | The session is still unlocked, and every tab shows a countdown. Closing the last tab also starts the grace period. | FR-7.2.5, FC-7.2.1 |
| **Grace period** | No tab is open, but the session is still unlocked. The inactivity timer keeps running. | FC-7.2.1 |

An **immediate lock** happens when the owner selects Lock or “Lock Now”, the
master password is changed or reset, or the device loses its connection to
Cloud Drive (FR-7.2.2, FR-7.2.3, FR-7.2.5, FR-7.2.6). A password change or
reset also locks a session in its grace period.

This is a summary. The requirements above and the rules below have the full details.

</details>

| Action | Session status |
| --- | --- |
| Close one tab while other Cloud Drive tabs remain open | The remaining tabs stay unlocked. |
| Open another Cloud Drive tab in the same browser profile | The new tab inherits the current lock status and inactivity timer. |
| Refresh an existing Cloud Drive tab while others remain open | The session stays unlocked until the existing deadline. |
| Refresh the only Cloud Drive tab | The session stays unlocked until the existing deadline if the page returns within the grace period (FC-7.2.1). Otherwise it locks. |
| Switch to another browser tab | The session stays unlocked until the inactivity timeout. |
| Close the last Cloud Drive tab | The session locks when the grace period ends, even if the browser stays open. |
| Reopen Cloud Drive before the grace period ends | The session stays unlocked until the existing deadline. |
| Reopen Cloud Drive after the grace period ends | The new session requires the master password to unlock. |
| Close and reopen the browser | Apply the same grace period as closing the last tab. |
| Leave all Cloud Drive tabs idle for five minutes | All tabs lock automatically. |

##### Connectivity loss and recovery

| Scenario | Expected behavior |
| --- | --- |
| The device confirms loss of connectivity to Cloud Drive | Lock all tabs in the affected session immediately. |
| A protected preview is open | Close it immediately and hide protected details. |
| Protected media is playing | Stop playback immediately. |
| A standard preview is open | Keep it open if already loaded. |
| An active upload is interrupted | Follow FR-4.3.1 and FR-4.6.2. The resume window defaults to 30 minutes from interruption (FC-4.3.1). |
| An active protection conversion is interrupted | Follow FR-7.5.4 with the same resume window. |
| The device reconnects | Refresh automatically and remain locked. |
| The master password changed or was reset while offline | Require the new master password to unlock. |
| The master password stayed the same while offline | Still require the current master password to unlock. |

##### Inactivity timer

| Activity | Reset inactivity timer? |
| --- | --- |
| Watching a playing video | No |
| Listening to playing audio | No |
| Clicking Play or Pause | Yes |
| Seeking through a video | Yes |
| Manually adjusting playback volume | Yes |
| Reading a PDF without interaction | No |
| Scrolling through a PDF | Yes |
| Upload or download progress | No |
| Clicking Stay Unlocked | Yes |

#### 5.7.3 Master password

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-7.3.1 | First use | Show the drive’s master password status as “Set” or “Not set” independently of session lock status. Allow standard use without setup. If unset, prompt for setup before creating a protected folder, uploading a protected file, or protecting an existing item. Canceling leaves the item unchanged and starts no upload. | ![Proposed][proposed] |
| FR-7.3.2 | Master password | Use the same form for setup, changes, and resets. Require the current recovery key to change or reset the password, even when unlocked. Enter the new password twice. Apply the [master password policy](#master-password-policy). Preserve access to existing protected items. | ![Proposed][proposed] |
| FR-7.3.3 | Password assistance | Offer a strength meter and advanced password analysis. | ![Deferred][deferred] |
| FR-7.3.4 | Password history | Check new passwords against previously used passwords. | ![Deferred][deferred] |
| FR-7.3.5 | Browser verification | Setup verifies the current browser profile. On a new device, new profile, or after clearing site data, require the master password once before adding protection. A successful unlock also verifies the profile. Canceling or failing verification starts no protected operation. Standard use remains available. | ![Proposed][proposed] |
| FR-7.3.6 | Unexpected encryption key | If the drive’s encryption key differs from the verified key, warn the owner and block new protected operations. Never accept a replacement automatically. | ![Proposed][proposed] |
| FR-7.3.7 | Alternative unlock methods | Let the owner enroll another way to unlock protected items while retaining recovery access. | ![Deferred][deferred] |

##### Master password policy

The primary reference is [NIST SP 800-63B-4, section 3.1.1](https://pages.nist.gov/800-63-4/sp800-63b.html#passwords).
Its guidance addresses centrally verified passwords. Cloud Drive adapts
that guidance for local encryption without claiming NIST compliance.
The 128-character maximum is a V1 choice. Encourage a unique, long
passphrase or a password generated by a password manager.

| ID | Constraint | V1 rule | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FC-7.3.1 | Password length | Accept 15–128 Unicode code points inclusive after NFC normalization. Reject overlong entries without truncating them. | ![Proposed][proposed] |
| FC-7.3.2 | Password input | Allow printable Unicode characters and spaces. Preserve case and spaces. Require no mix of uppercase letters, lowercase letters, digits, or symbols. Allow paste and password managers. | ![Proposed][proposed] |
| FC-7.3.3 | Weak passwords | Reject whole-password matches on a local blocklist covering common and compromised passwords, predictable sequences, repeated characters, and Cloud Drive-specific guesses. A matching substring alone does not disqualify a passphrase. | ![Proposed][proposed] |
| FC-7.3.4 | Validation | Apply the same rules at setup, change, and reset. Require matching entries. Explain each rejection without displaying the password or changing the existing password or recovery key. | ![Proposed][proposed] |
| FC-7.3.5 | Expiration | Never require a password change solely because of its age. | ![Proposed][proposed] |

#### 5.7.4 Recovery key

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-7.4.1 | Recovery key | Issue a new recovery key on successful setup, password change, reset, or key regeneration. Each new key immediately replaces the previous key. Show it once with the warnings in the [recovery key dialog](#recovery-key-dialog), only in the tab that requested it. After a password change or reset, show the dialog after locking all sessions under FR-7.2.3. | ![Proposed][proposed] |
| FR-7.4.2 | Regenerate recovery key | Allow regeneration without a cooldown. Require the current master password each time, even when unlocked. No existing recovery key is needed. Keep the password, protected items, and each session’s lock status unchanged. | ![Proposed][proposed] |
| FR-7.4.3 | Save recovery key | Let the owner copy the key to the clipboard and close the dialog with ✕ or “I have saved my recovery key”. Neither copying nor acknowledgment is required. Once closed, the dialog cannot show that key again. The owner can generate a replacement under FR-7.4.2. | ![Proposed][proposed] |
| FR-7.4.4 | Recovery key display timeout | Count down from a configurable duration, defaulting to 120 seconds from display. Close the dialog when the countdown ends, the session locks, or the key is replaced under FR-7.4.6, whichever comes first. Closing the dialog never invalidates the key or reverses the completed operation. | ![Proposed][proposed] |
| FR-7.4.5 | Recovery key export | Offer download and print controls for the recovery key. | ![Deferred][deferred] |
| FR-7.4.6 | Replaced recovery key | As soon as a tab learns that its displayed recovery key was replaced, close the old dialog and show the [replacement notification](#recovery-key-replacement-notification) without either key. Leave the clipboard unchanged. Never restore an invalidated dialog on reconnect or resume. | ![Proposed][proposed] |

##### Recovery key dialog

The example uses a placeholder key and the default countdown.

> **🔑 Save your recovery key　　　　　　　　　✕**
>
> Store this recovery key somewhere safe, preferably in a password manager.
>
> **This recovery key will only be displayed once.**
>
> `XXXX-XXXX-XXXX-XXXX-XXXX-XXXX`
>
> [📋 Copy to clipboard]
>
> ⚠️ If you lose both your master password and recovery key, your encrypted files may become permanently inaccessible.
>
> This window will automatically close in **02:00**.
>
> [I have saved my recovery key]

##### Recovery key replacement notification

> **Recovery key replaced**
>
> Your recovery key has been replaced. The previous key is no longer valid. Make sure you save the latest recovery key.
>
> [Dismiss]

#### 5.7.5 Protection conversion

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-7.5.1 | Protection conversion | Adding protection to existing standard items, or moving them into a protected folder, starts a [protection conversion](#a2-protection) that encrypts them on the owner’s device. Before starting, show the number of files to convert and their total size, warn that the page must stay open, and ask for confirmation. Canceling leaves everything unchanged. | ![Proposed][proposed] |
| FR-7.5.2 | Conversion progress | Show the overall percentage by data size, the number of files completed out of the total, and a clear completion or failure message. While locked, keep progress visible but omit names and paths. Do not show the items as protected until the conversion succeeds. | ![Proposed][proposed] |
| FR-7.5.3 | Cancel conversion | Let the owner cancel an active or resumable conversion from any authorized tab, browser, or device after confirmation, including while locked. When a conversion blocks an upload or another conversion under FR-4.5.2, offer cancellation. Cancellation and completion cannot both succeed. If completion wins, report that the conversion already finished. A request applies only to the conversion shown for confirmation. | ![Proposed][proposed] |
| FR-7.5.4 | Interrupted conversion | When the connection returns within the FC-4.3.1 window, automatically resume in the same open page, even while locked, without repeating completed files. Offer manual retry if automatic recovery fails. Reloading or closing the page abandons the conversion, and the owner must start again. An abandoned conversion ends no later than the resume deadline. | ![Proposed][proposed] |
| FR-7.5.5 | Conversion outcome | Until the conversion succeeds, keep all items standard, readable, and in their original location. On success, apply protection and any move to everything at once and permanently remove the previous readable copies. If the conversion fails, is canceled, or is abandoned, leave all items unchanged. | ![Proposed][proposed] |
| FR-7.5.6 | Conversion locks | While a conversion is active or resumable, including while disconnected, keep an exclusive lock on the affected items and their descendants. It blocks other changes and new downloads. Also keep a shared lock on every folder in the source or destination path, which blocks renaming, moving, deleting, or changing protection on it. These locks have no lease. For a move, reserve the destination name under FR-4.5.3. Explain what is blocking the action. Allow browsing and previews. Release all of these locks as soon as the conversion ends, without waiting for cleanup. | ![Proposed][proposed] |
| FR-7.5.7 | Protection removal from a file | Treat removal as a protection conversion under FR-7.5.1 through FR-7.5.4 and FR-7.5.6, with one prompt combining the FR-7.1.4 and FR-7.5.1 confirmations. Keep the file protected until the conversion succeeds, then make it standard at once. If the conversion fails, is canceled, or is abandoned, the file stays protected and unchanged. Start removing partial readable copies as soon as the conversion ends, without waiting for the FC-4.3.2 interval. | ![Proposed][proposed] |

### 5.8 User experience

#### 5.8.1 Folder view

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-8.1.1 | Folder view | Show only the name for each folder and the name and size for each file. Apply the protection indicators in FR-7.1.1 and locked labels in FR-7.2.1. | ![Proposed][proposed] |
| FR-8.1.2 | Folder sizes | Calculate and display the total size of files in each folder and its subfolders. | ![Deferred][deferred] |

#### 5.8.2 Sorting and grouping

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-8.2.1 | Default item ordering | List visible folders, locked folders, visible files, then locked files. Sort each visible group alphabetically by name, ignoring case and comparing numbers naturally. Keep each locked group in a stable order independent of hidden names. | ![Proposed][proposed] |
| FR-8.2.2 | Customizable ordering | Let the owner choose the sort field and direction. | ![Deferred][deferred] |
| FR-8.2.3 | Customizable grouping | Let the owner group files by attributes such as file type or user-defined tags. | ![Deferred][deferred] |

#### 5.8.3 Live updates

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-8.3.1 | Automatic refresh | Every successful change to shared drive state triggers an automatic refresh of affected content in all connected Cloud Drive tabs, browsers, and devices. Apply each session’s access and lock rules. Update in place without interrupting ongoing transfers, losing scroll position or unrelated input, or resetting the inactivity timer. | ![Proposed][proposed] |
| FR-8.3.2 | Missed updates | When a page reconnects or resumes after suspension, automatically refresh it to reflect all changes made while it was away. | ![Proposed][proposed] |

Responsive layout (8.4) and browser support (8.5) have only non-functional
requirements. See [6.8](#68-user-experience).

### 5.9 File safety

File safety has only non-functional requirements. See [6.9](#69-file-safety).

### 5.10 Trash and recovery

#### 5.10.1 Trash bin

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-10.1.1 | Trash bin | A future version could replace permanent deletion in FR-2.3.1 and FR-2.3.3 with a trash bin. Allow restoration until automatic removal after a configurable retention period, defaulting to one month from deletion. | ![Deferred][deferred] |

### 5.11 Backup and disaster recovery

#### 5.11.1 Drive backup and restore

| ID | Feature | Requirement | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| FR-11.1.1 | Drive backup and restore | Automatically back up files and metadata so the owner can restore the drive after data loss or corruption, including folder structure and access to protected files. | ![Deferred][deferred] |

## 6. Non-Functional Requirements

Subsections use the shared [category numbers](../README.md#categories).

### 6.1 Access control

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-1.2.1 | Privacy | Opening a file or folder through a [direct link](#direct-link-behavior) must follow the same access and protection rules as browsing the drive. A link alone must never grant access or reveal protected information. | ![Proposed][proposed] |

### 6.4 Upload

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-4.1.1 | Reliability | Only completed uploads appear as files in the drive. Retrying cannot silently overwrite an existing file. Remove incomplete data according to FC-4.3.2. | ![Proposed][proposed] |

### 6.6 Download

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-6.1.1 | Data integrity | Downloaded file contents must be byte-for-byte identical to the uploaded original, regardless of renaming, moving, encryption, or decryption. | ![Proposed][proposed] |
| NFR-6.1.2 | Portability | Original files remain retrievable in their uploaded formats without conversion. | ![Proposed][proposed] |

### 6.7 Encryption

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-7.1.1 | Confidentiality | Encrypt protected file contents and file and folder names on the owner’s device before transmission. For existing standard items, apply this rule to the protected replacement. Send readable contents or names of a protected item only to complete a removal the owner confirmed under FR-7.1.4. Keep the master password, recovery key, and usable decryption keys off the service and storage provider. | ![Proposed][proposed] |
| NFR-7.1.2 | Local preview | Decrypt and validate protected previews on the owner’s device. Never persist readable protected previews or thumbnails in browser storage or send them to the service. | ![Proposed][proposed] |
| NFR-7.1.3 | Failure handling | If a protected upload or a change to protection fails, report the failure and preserve existing originals. Never fall back to a standard upload. | ![Proposed][proposed] |
| NFR-7.1.4 | Name conflict privacy | Detect name conflicts with protected items even while locked, without giving the service readable protected names. Someone with only a copy of the stored drive data must not be able to read a protected name or confirm a guess. | ![Proposed][proposed] |
| NFR-7.3.1 | Local password validation | Validate the master password entirely on the owner’s device. Never send the password or any part of a password-derived lookup value to a service for screening. Keep passwords out of logs and analytics. | ![Proposed][proposed] |

### 6.8 User experience

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-8.4.1 | Responsive layout | Upload, download, preview, folder, and protection controls fit the browser width on all supported platforms. On iPhone and iPad, all controls work by touch without horizontal page scrolling. | ![Proposed][proposed] |
| NFR-8.5.1 | Browser compatibility | Support only the latest stable release of Chrome and Safari available on each of macOS, iPhone, and iPad at V1 release time. Older and prerelease versions are outside V1 support. | ![Proposed][proposed] |
| NFR-8.5.2 | Additional browsers and platforms | Extend support to other browser and platform combinations. | ![Deferred][deferred] |

### 6.9 File safety

| ID | Quality | Release criteria | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-9.1.1 | Untrusted uploads | Treat every upload as untrusted, including owner uploads. Keep archives intact and never label files as malware-free based on upload or preview success. | ![Proposed][proposed] |
| NFR-9.1.2 | Content validation | Check file contents before preview. A filename extension and a client-supplied content type are insufficient. If the format is uncertain or inconsistent, disable preview. | ![Proposed][proposed] |
| NFR-9.2.1 | Execution prevention | Neither the service nor the browser interface may run uploaded programs, scripts, macros, or embedded active content. | ![Proposed][proposed] |
| NFR-9.3.1 | Preview isolation | Preview only validated formats on the [preview list](#supported-formats). Isolate previews so file content cannot read other files, access the owner’s session, or modify the drive. | ![Proposed][proposed] |
| NFR-9.4.1 | Download safety | If preview is unsupported, fails, or cannot be isolated, offer the original as a download attachment without displaying it inline. | ![Proposed][proposed] |

### 6.12 Performance

Measure each operation under the [reference conditions](02-system-design.md#48-performance-budgets).
For a P95 target, at least 95% of observations should meet the time shown.
V1 requires measurement and review of misses. The numbers remain provisional
until benchmark results support making them release criteria.

| ID | Quality | Initial budget | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- |
| NFR-12.1.1 | Browsing | P95 time to a usable first view ≤ 3 s, folder navigation ≤ 1 s and first visible preview of a supported image up to 2 MiB ≤ 2 s. | ![Proposed][proposed] |
| NFR-12.1.2 | Protected access | P95 time from password submission to unlock ≤ 3 s, session restoration ≤ 1 s and manual lock to hiding protected data in the current view ≤ 200 ms. | ![Proposed][proposed] |
| NFR-12.1.3 | Live updates | P95 time from a successful change to the updated view on another connected, active device ≤ 2 s. | ![Proposed][proposed] |
| NFR-12.2.1 | Transfer feedback | P95 time to first visible progress ≤ 1 s for uploads and downloads. Target automatic upload resumption within 5 s of connectivity returning during the resume window. | ![Proposed][proposed] |
| NFR-12.2.2 | Transfer speed | Target sustained upload and download rates of at least 5 MiB/s for standard files and 3 MiB/s for protected files, measured separately in each direction. | ![Proposed][proposed] |

### Operating constraints

- The first release is cloud-hosted and requires an internet connection.
- The initial operating budget is $20–30 per month. Actual storage volume
  and download traffic are unknown. Review measured usage before setting quotas.
- The owner must keep an independent copy of irreplaceable files until backup and restoration have been tested successfully.

## 7. Success Metrics and Acceptance Criteria

Before relying on V1 for personal files, run the acceptance scenarios with
a representative sample of documents, photos, videos, and archives. Target
all in-scope scenarios passing, zero mismatched downloads, and zero
unauthorized reads. Record sample sizes, platforms, browser versions, and results for each combination in NFR-8.5.1.

Subsections use the same category and group numbers as the requirements.

### 7.1 Access control

#### 7.1.1 Owner verification

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-1.1.1 | One device is outside the private network and another is connected but lacks permission for Cloud Drive | Each opens copied links to standard and protected files and folders, then attempts an upload, rename, or move | Access is denied, no private data is disclosed, and the drive stays unchanged. | FR-1.1.1, FR-1.2.1, NFR-1.2.1 | ![Proposed][proposed] |

#### 7.1.2 Direct links

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-1.2.1 | The owner copies a protected folder link from an unlocked laptop to a locked browser session on an authorized phone | On the phone, the owner tries an incorrect password, cancels, then reopens the link and enters the correct password | The first attempt reveals no protected details. Cancel returns to the root. The correct password opens the requested folder. The laptop session is unchanged. | FR-7.2.1, NFR-1.2.1 | ![Proposed][proposed] |
| AC-1.2.2 | The owner has direct links to standard and protected folders on an authorized device | The owner opens the standard link while locked and the protected link while unlocked | Each link opens the requested folder without another password prompt. | FR-1.1.1, FR-7.2.1, NFR-1.2.1 | ![Proposed][proposed] |
| AC-1.2.3 | An authorized device has links to a previewable JPEG, a ZIP archive, and a PDF above its preview limit | Open standard file links while locked and unlocked, then open protected copies while unlocked | The JPEG opens in preview. The ZIP shows the unsupported-format message and the PDF shows the too-large message from FR-5.1.2. Both offer the original downloads. No password prompt appears. Downloads start only when selected. | FR-1.2.1, FR-5.1.1, FR-5.1.2, FC-5.2.1, NFR-1.2.1 | ![Proposed][proposed] |
| AC-1.2.4 | An authorized device has a locked session | In separate trials, open a protected JPEG link and a protected ZIP link. Enter an incorrect password, then the correct one. | Until unlock, only “Locked File” and the password prompt appear. After unlock, the JPEG opens in preview and the ZIP offers a download. Neither link starts a download automatically. | FR-1.2.1, FR-7.2.1, NFR-1.2.1 | ![Proposed][proposed] |
| AC-1.2.5 | The owner has saved links to standard and protected files and folders | Rename or move each item, then open its old and current links in locked and unlocked sessions on an authorized device | Each old link shows “404 Not Found” without a redirect, password prompt, or item details. Current links follow the normal access and preview rules. | FR-2.2.1, FR-1.2.1, FR-1.2.2, FR-7.2.1, NFR-1.2.1 | ![Proposed][proposed] |
| AC-1.2.6 | The owner has saved links to a folder, a nested subfolder, and a file inside it | Rename or move the parent folder, then recreate the original path with new items and open the saved links | All three saved links still show “404 Not Found”. None opens a replacement item. | FR-2.2.1, FR-1.2.2 | ![Proposed][proposed] |
| AC-1.2.7 | An unlocked session shows a standard folder, a standard file inside it, a protected folder, and a protected file | Open each item and compare its address bar link with the copied link. Protect the standard file, then open the link saved before protection. Lock the session and check the menus of the protected items. | Both links open the same item. No link contains a file name, folder name, or path. The earlier link still opens the newly protected file while unlocked. While locked, protected items offer no copy option. | FR-1.2.3, NFR-1.2.1 | ![Proposed][proposed] |

### 7.2 File and folder management

#### 7.2.1 Folders and navigation

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-2.1.1 | Test the default depth and a custom depth with short names | The owner creates a folder at the limit, uploads a file there, then tries to create another subfolder | The folder and file are accepted. The additional subfolder is rejected with a depth error. | FC-2.1.1, FR-2.1.1, FR-4.1.1 | ![Proposed][proposed] |
| AC-2.1.2 | Test the default path limit and a custom limit with valid multibyte names within the depth limit | The owner creates folders and uploads files with relative paths exactly at the limit and one byte over it | Paths at the limit succeed. Longer paths fail with a path length error. | FC-2.1.2, FR-2.1.1, FR-4.1.1 | ![Proposed][proposed] |
| AC-2.1.3 | A folder contains nested files and folders | The owner tries a move that exceeds the depth limit for a descendant, then a rename and a move that exceed the path limit only for a descendant | Each operation fails with the relevant limit error. All names, locations, and contents remain unchanged. | FC-2.1.1, FC-2.1.2, FR-2.2.1 | ![Proposed][proposed] |
| AC-2.1.4 | An existing folder contains a file | In separate trials, lower the depth or path limit below the existing hierarchy, then browse to the file and download it | The hierarchy remains intact and the original file is accessible. | FC-2.1.1, FC-2.1.2 | ![Proposed][proposed] |

#### 7.2.2 Rename and move

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-2.2.1 | Trips contains May | The owner tries to move Trips into May | The app rejects the move and leaves both folders unchanged | FR-2.2.2 | ![Proposed][proposed] |

#### 7.2.3 Deletion

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-2.3.1 | A standard folder contains nested files and folders | The owner selects Delete and, in separate trials, cancels or dismisses the dialog | The dialog warns that deletion includes all contents and cannot be undone. The folder and all contents remain unchanged. | FR-2.3.1 | ![Proposed][proposed] |
| AC-2.3.2 | A standard file and a nested standard folder tree have no protected items | The owner confirms each deletion while a second device checks the folder, reloads, then creates a folder with the deleted folder’s name | The second device sees the folder intact until it disappears entirely. After reload, the deleted items are gone and unrelated items remain. The new folder is empty. The old links no longer work and no restore option is available. | FR-2.1.1, FR-2.3.1, FR-2.3.3 | ![Proposed][proposed] |
| AC-2.3.3 | The session is locked and the target is a protected file, a protected folder, or a standard folder with a protected descendant | For each target the owner selects Delete, tries a wrong password, then cancels the unlock prompt | No confirmation dialog opens. Nothing is deleted, including standard siblings inside the target. | FR-2.3.2, FR-7.2.1 | ![Proposed][proposed] |
| AC-2.3.4 | The session is locked and a standard folder contains both standard and protected files | The owner selects Delete for the folder, unlocks with the master password, cancels confirmation, then retries and confirms while unlocked | Cancel preserves every item. The retry requires only confirmation and deletes the folder and all its contents. | FR-2.3.1, FR-2.3.2, FR-2.3.3, FR-7.2.1 | ![Proposed][proposed] |
| AC-2.3.5 | A deletion confirmation includes a protected item | The session locks before the owner confirms | Nothing is deleted until the owner unlocks again and confirms. | FR-2.3.2, FR-7.2.2 | ![Proposed][proposed] |
| AC-2.3.6 | Two unlocked devices can browse a folder containing nested standard and protected items | Confirm deletion on one device and force a failure while scheduling cleanup, before deletion takes effect. Browse on the other device. Reload both devices and download every file. | The initiating device reports failure. Neither device ever shows a partial deletion. All names, paths, and protection settings remain unchanged, and each download matches the original bytes. | FR-2.3.2, FR-2.3.3, NFR-6.1.1 | ![Proposed][proposed] |
| AC-2.3.7 | A folder contains several files and background cleanup is paused | Delete the folder. Check the drive and old links from another device, then recreate the same paths with new files. Interrupt cleanup after one file, restart the service, and allow retries. | Deletion succeeds before cleanup starts. The entire folder disappears and old links stop working. All original stored contents are eventually removed. Replacement files remain accessible and unchanged. | FR-2.3.3, FR-2.1.1 | ![Proposed][proposed] |

#### 7.2.4 Locks and concurrency

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-2.4.1 | A file rename is in progress | The owner tries to move the same file from another tab, browser, or device | The move fails immediately with a conflict message and retry instructions. It never runs automatically. A valid retry succeeds after the rename finishes. | FR-2.4.1, FR-2.4.2 | ![Proposed][proposed] |
| AC-2.4.2 | A folder move runs longer than the configured lease duration | After the first interval, another device tries to rename a nested file and an unrelated file | Automatic lease renewal keeps the exclusive lock on the nested file. The unrelated rename succeeds. The nested file can be renamed as soon as the operation finishes, fails, or is canceled, subject to protection rules. | FR-2.4.1, FR-2.4.2, FC-2.4.1 | ![Proposed][proposed] |
| AC-2.4.3 | An operation stops renewing its exclusive lock lease under the default duration and, separately, a custom duration | Another device submits a conflicting change just before expiry and retries at expiry. The original operation then tries to finish. | The first attempt is blocked. The retry succeeds. The expired operation cannot overwrite the new change. | FR-2.4.2, FC-2.4.1 | ![Proposed][proposed] |
| AC-2.4.4 | A folder deletion dialog is open on one device | From another tab or device, try uploads, folder creation, moves into, out of, and within the tree, renames, protection changes, and deletions. Repeat during confirmed deletion. | Every conflicting action fails immediately with a deletion warning and retry guidance. Nothing is queued. Unrelated items remain editable. | FR-2.4.1, FR-2.4.3 | ![Proposed][proposed] |
| AC-2.4.5 | A deletion dialog stays open beyond one exclusive lock lease | Try to upload into a nested folder from another device, then cancel or dismiss the dialog and retry | The renewed lease keeps the exclusive lock, which blocks the first upload. Cancellation or dismissal preserves the tree and allows the retry immediately. | FR-2.3.1, FR-2.4.2, FR-2.4.3, FC-2.4.1 | ![Proposed][proposed] |
| AC-2.4.6 | The exclusive lock lease for a pending deletion expires after renewal stops | Add a file from another device, then try to confirm the original deletion | The addition succeeds. The stale confirmation cannot delete anything. The owner must request deletion again. | FR-2.4.2, FR-2.4.3, FC-2.4.1 | ![Proposed][proposed] |
| AC-2.4.7 | An upload to `Trips/May/photo.jpg` and a download of `Trips/June/video.mp4` overlap | From another device, try renaming `Trips`, `May`, and `June` during both transfers, after the upload completes, and after the download finishes | Initially all three renames are blocked. After the upload, only `May` can be renamed. Once the download ends, `Trips` and `June` can also be renamed. | FR-4.5.1, FR-6.2.1, FR-6.2.2, FR-2.4.4 | ![Proposed][proposed] |
| AC-2.4.8 | One device has started editing an item but has not submitted the change | Before the view refreshes, another device finishes a rename, move, or protection change. Submit the original action. Repeat after deletion and creation of a replacement at the old path. | The outdated action fails with refresh and retry guidance or a notice that the original item no longer exists. The newer state and any replacement remain unchanged. | FR-2.4.5 | ![Proposed][proposed] |
| AC-2.4.9 | A file is being moved into `Trips/May` | From another device, try to rename, move, delete, and change protection on `May` and `Trips`. Then rename an unrelated folder. Retry one change on `May` after the move ends. | Each change to `May` or `Trips` is rejected immediately and names the move in progress. The move is unaffected and the unrelated rename succeeds. The retry succeeds. | FR-2.4.1 | ![Proposed][proposed] |
| AC-2.4.10 | A folder with a nested subfolder is being renamed in one trial and moved in another | From another tab and another device, try to upload a file into the folder and into its subfolder. Retry after the operation ends. | Each first attempt shows a prompt that names the operation and advises trying again later. No upload starts, then or automatically afterward. Each retry uploads to the folder’s current location. | FR-2.4.1 | ![Proposed][proposed] |

### 7.3 File properties and naming

#### 7.3.1 Names

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-3.1.1 | Otherwise valid files have distinct names, including multibyte characters | The owner uploads files with empty, minimum-length, maximum-length, and one-byte-over-limit names | Only the minimum and maximum cases succeed. Rejections identify the length violation. | FR-4.1.1, FC-3.1.1, FC-3.1.2 | ![Proposed][proposed] |
| AC-3.1.2 | Test filenames cover each prohibited character, control characters, whitespace-only names, trailing spaces or periods, and reserved names with and without extensions | The owner attempts each upload, then uploads `.env` and `COM10.txt` to the empty folder | Each prohibited name triggers a filename error and leaves the folder unchanged. Both valid files upload successfully. | FR-4.1.1, FC-3.1.3, FC-3.1.5 | ![Proposed][proposed] |
| AC-3.1.3 | Folder A contains a file and folder B is empty | The owner uploads different content under the same name to A and then B | A reports a conflict and preserves the original. B accepts the upload. | FR-4.1.1, FC-3.1.4, NFR-4.1.1 | ![Proposed][proposed] |
| AC-3.1.4 | A folder contains `Café.pdf` with é encoded as U+00E9 | The owner separately tries to upload `CAFÉ.PDF` and a copy of `Café.pdf` with é encoded as U+0065 U+0301 | Both uploads report a conflict. The existing file and its name remain unchanged. | FC-3.1.4, NFR-4.1.1 | ![Proposed][proposed] |
| AC-3.1.5 | The owner creates a folder named `旅行🌏` | They upload `照片📷.jpg`, reload the folder, and download the file | Both names display unchanged and the download preserves the filename. | FC-3.1.7, FC-3.1.8, FC-3.1.9 | ![Proposed][proposed] |
| AC-3.1.6 | A folder contains a file named `Notes` and a subfolder named `Trips` | The owner tries to create a folder named `NUL`, rename the file to `bad?.txt`, rename the subfolder to `notes`, and move another folder named `TRIPS` into the same parent | Each operation reports a naming error. All items retain their original names and locations. | FC-3.1.3, FC-3.1.4, FC-3.1.8, FC-3.1.9 | ![Proposed][proposed] |
| AC-3.1.7 | A standard folder contains visible and protected files and folders | While locked, try to create a folder, rename an item, and move an item into the folder using names taken by visible and hidden items. Repeat after unlocking. | Every conflict shows only the FC-3.1.10 message. All names and locations remain unchanged. | FC-3.1.4, FC-3.1.8, FC-3.1.9, FC-3.1.10, FR-7.2.1 | ![Proposed][proposed] |

#### 7.3.2 Size

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-3.2.1 | The drive uses the V1 default in one trial and a different configured limit in another | In each trial, the owner uploads three distinctly named files, one empty, one at the active limit, and one byte over the limit | The first two download unchanged. The last is rejected with a size error. | FR-4.1.1, FC-3.2.1, FC-3.2.2, NFR-6.1.1 | ![Proposed][proposed] |

#### 7.3.3 File types

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-3.3.1 | A folder is empty | The owner uploads a ZIP archive, a dotfile, and an extensionless file | All three appear and can be downloaded unchanged. | FR-4.1.1, FC-3.3.1, FC-3.1.5, FC-3.1.6 | ![Proposed][proposed] |

### 7.4 Upload

#### 7.4.1 Single upload

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-4.1.1 | The owner is viewing the root folder | They create Trips, open it, create May, and upload a photo there | Progress ends in success and Trips / May still lists the photo after reload | FR-4.1.1, FR-4.1.2, FR-2.1.1 | ![Proposed][proposed] |
| AC-4.1.2 | The session is locked and a standard folder contains both standard and protected items | The owner attempts uploads with names that conflict with each type of item | Each upload fails visibly with the same message specified in FC-3.1.10. The error reveals no item details and the folder remains unchanged. | FR-4.6.1, FR-4.1.3, FC-3.1.4, FC-3.1.10 | ![Proposed][proposed] |

#### 7.4.3 Resume and cleanup

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-4.3.1 | An upload is in progress | The connection drops before completion | The app shows the interruption. The partial file cannot be browsed, previewed, or downloaded. | FR-4.1.2, NFR-4.1.1 | ![Proposed][proposed] |
| AC-4.3.2 | An upload has completed several parts when the connection drops | The connection returns before expiration with the page still open | The app resumes automatically without resending completed parts. The finished file downloads unchanged. | FR-4.3.1, FC-4.3.1, NFR-6.1.1 | ![Proposed][proposed] |
| AC-4.3.3 | Automatic recovery fails | The owner retries before expiration on the same page | The app resumes from the last completed part. A failed retry leaves the original deadline unchanged. | FR-4.3.1, FC-4.3.1 | ![Proposed][proposed] |
| AC-4.3.4 | An interrupted upload reaches the default or a custom resume timeout | The owner tries to resume at the deadline while incomplete data still exists | The app requires a fresh upload. The cleanup policy removes the abandoned parts even if the owner never reconnects. | FC-4.3.1, FC-4.3.2, NFR-4.1.1 | ![Proposed][proposed] |
| AC-4.3.5 | An upload is incomplete under the default or a custom cleanup policy | The owner reloads or closes the page and abandons the upload | A new page requires a fresh upload. Cleanup eligibility follows the configured interval from upload initiation. After cleanup, no abandoned parts remain. | FR-4.3.1, FC-4.3.2 | ![Proposed][proposed] |
| AC-4.3.6 | The cleanup interval elapses during a resume window | In separate trials, reconnect on the same page just before the resume deadline or leave the upload interrupted through the deadline | The first upload resumes with all completed parts intact and continues past the deadline. The second becomes eligible for cleanup at the deadline and its parts are eventually removed. | FR-4.3.1, FC-4.3.1, FC-4.3.2 | ![Proposed][proposed] |
| AC-4.3.7 | An upload is active | In separate trials, close the page or reload it while connected, or disconnect the device and then close the page. From another device, try a new upload with the same name in the same folder right away and again at the resume deadline. | When Cloud Drive detects that the page closed, the new upload can start immediately. Otherwise it is blocked no later than the resume deadline and then succeeds. The old upload never resumes and no partial file appears. | FR-4.3.1, FR-4.5.2, FR-4.5.3, FC-4.3.1, NFR-4.1.1 | ![Proposed][proposed] |

#### 7.4.4 Cancel

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-4.4.1 | In separate trials an upload is active or interrupted | The owner cancels and disconnects | The upload cannot resume or appear as a file. Any remaining parts are removed under FC-4.3.2. | FR-4.4.1, FC-4.3.2, NFR-4.1.1 | ![Proposed][proposed] |
| AC-4.4.2 | A protected upload is active or interrupted within its resume window | From another locked tab, browser, or authorized device, try a new upload. Dismiss cancellation, then retry and confirm. | The prompt shows “Protected File” and progress without a name or path. Dismissal preserves the upload. Confirmation releases its path and name immediately. A new upload can start manually before cleanup. The original tab reports cancellation immediately or on reconnect and cannot continue or resume. | FR-4.4.1, FR-4.6.3, FR-4.5.1, FR-4.5.2, FR-4.5.3, FR-4.4.2, FR-2.4.4, FC-4.3.2 | ![Proposed][proposed] |
| AC-4.4.3 | Another device shows a cancellation prompt | Confirm just before completion in one trial. In another, let the upload finish and start a new upload before confirming the old prompt. | If cancellation succeeds, completion fails and no file appears. If completion succeeds, the prompt reports that the upload finished. The completed file and the new upload remain unaffected. | FR-4.4.1, FR-4.4.2, NFR-4.1.1 | ![Proposed][proposed] |

#### 7.4.5 Concurrency

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-4.5.1 | A file is uploading to a folder | From the same device and another device, try to rename, move, delete, or change protection on the destination, directly or through a parent | Each affected operation fails without changing any items or interrupting the upload. A visible error explains that an upload is in progress and advises waiting or canceling it before retrying. | FR-4.5.1, FR-4.6.3, FR-2.4.4 | ![Proposed][proposed] |
| AC-4.5.2 | An upload is interrupted but still resumable | The owner tries to rename the destination, then retries after the last upload completes, is canceled, fails permanently, or reaches its resume deadline | The first attempt fails with a visible message explaining that the upload can still resume. The later rename succeeds without waiting for incomplete data cleanup. | FR-4.5.1, FR-4.4.1, FC-4.3.1, FC-4.3.2, FR-2.4.4 | ![Proposed][proposed] |
| AC-4.5.3 | A file is uploading | Try to upload another file to the same or a different folder from the current tab, another tab, another browser, and another device | Each attempt shows why it was blocked. The original upload continues. No rejected upload starts automatically when it finishes. | FR-4.5.2 | ![Proposed][proposed] |
| AC-4.5.4 | An interrupted upload can still resume | Try another upload, then retry after the original upload resumes and completes, is canceled, fails permanently, or reaches its resume deadline | The first attempt is blocked without affecting resume. Each retry after the original upload ends can start immediately, even if incomplete data remains. | FR-4.3.1, FR-4.4.1, FR-4.5.2, FC-4.3.1, FC-4.3.2 | ![Proposed][proposed] |
| AC-4.5.5 | A protected upload to a standard folder is active or resumable | From another locked device, try to claim the reserved name by creating a folder, renaming a file, or moving an item into the destination. Include case and Unicode variants. | Each conflict shows the FC-3.1.10 message without revealing protected details. The upload is unaffected. An unrelated rename in the same folder and creating the same name in another folder both succeed. | FR-4.6.3, FC-3.1.10, FR-4.5.3, FC-3.1.4, FR-2.4.4 | ![Proposed][proposed] |
| AC-4.5.6 | An upload has reserved a filename | Try to create a folder with that name immediately after the upload completes, is canceled, fails permanently, or reaches its resume deadline | On success, the uploaded file owns the name and the duplicate is rejected. In every other trial the name is available immediately, even if incomplete data remains. | FR-4.5.3, FC-4.3.1, FC-4.3.2, FC-3.1.4 | ![Proposed][proposed] |

#### 7.4.6 Uploads during session lock

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-4.6.1 | The session is locked in a verified browser profile | The owner uploads a file with protection enabled into a standard folder, then tries to upload into a protected folder | The first upload succeeds and appears as “Locked File.” The second requires unlocking before the folder opens. Files uploaded there inherit protection. | FR-4.6.1, FR-7.1.2, FR-7.2.1 | ![Proposed][proposed] |
| AC-4.6.2 | An upload into a protected folder is progressing and a protected preview is open | In separate trials the owner selects Lock or leaves all tabs in the session idle for five minutes | The preview closes and the folder becomes inaccessible. The upload continues as “Protected File” with an updating percentage. Neither the filename nor the destination path appears during transfer or on completion. | FR-4.1.2, FR-4.6.2, FR-4.6.3, FR-7.2.1, FR-7.2.2, FR-7.2.4 | ![Proposed][proposed] |
| AC-4.6.3 | A protected upload loses its connection and the session locks with the page open | In separate trials the connection returns before the original resume deadline or at the deadline | Before the deadline the upload resumes automatically without unlocking. At the deadline a fresh upload is required. Neither outcome reveals the filename or destination path. | FR-4.3.1, FR-4.6.2, FR-4.6.3, FC-4.3.1 | ![Proposed][proposed] |
| AC-4.6.4 | A standard file is uploading into a standard folder | The owner locks the session | The filename and progress remain visible and the upload continues to completion. | FR-4.6.2, FR-4.6.3 | ![Proposed][proposed] |

### 7.5 Preview

#### 7.5.1 Formats and fallback

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-5.1.1 | A supported photo is in Trips / May | The owner opens and closes its preview | The photo displays and the owner returns to Trips / May | FR-5.1.1 | ![Proposed][proposed] |
| AC-5.1.2 | A ZIP archive is in the current folder | The owner requests a preview | The app shows the FR-5.1.2 unsupported-format message and a working Download button | FR-5.1.2, NFR-6.1.2 | ![Proposed][proposed] |
| AC-5.1.3 | Each [supported format](#supported-formats) has a valid standard sample within the preview limit and a protected copy | On each NFR-8.5.1 combination, open the standard samples, unlock, and open the protected copies | Each image and document displays and each video and audio sample plays using native browser controls. | FR-5.1.1, FR-7.2.1, NFR-8.5.1 | ![Proposed][proposed] |
| AC-5.1.4 | Test files include an unlisted format, an MP4 with HEVC video, and a listed file whose native preview fails | On each NFR-8.5.1 combination, try to preview and download each file, then repeat with unlocked protected copies | The unlisted format shows the FR-5.1.2 unsupported-format message. The other files show the preview-failure message. Each original downloads as an unchanged attachment. | FR-5.1.2, FR-7.2.1, NFR-9.4.1, NFR-8.5.1 | ![Proposed][proposed] |

#### 7.5.2 Size limits

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-5.2.1 | Each category has valid samples exactly at its default preview limit and one byte above it | Upload standard and protected copies. On each NFR-8.5.1 combination, unlock and request each preview. | All uploads succeed. Files at the limit preview. Larger files show the FR-5.1.2 too-large message with a working download of the unchanged original. | FR-4.1.1, FR-5.1.1, FR-5.1.2, FC-5.2.1, FR-7.2.1, NFR-6.1.1, NFR-8.5.1 | ![Proposed][proposed] |
| AC-5.2.2 | Each category has a previewable file at its default limit | Lower one category’s limit at a time, request all previews again, then restore the default | Only the affected category’s sample loses its preview and shows the FR-5.1.2 too-large message. Restoring the default restores the preview. The upload limit stays unchanged throughout. | FC-5.2.1, FC-3.2.2, FR-5.1.2 | ![Proposed][proposed] |

#### 7.5.5 Changes while open

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-5.5.1 | A standard video is playing in a locked or unlocked session | From another device, delete the file or its parent folder in separate trials | Deletion succeeds during playback. On notification the video and audio stop, the preview clears and closes, and the nearest surviving accessible folder opens with the FR-5.5.1 deletion message. | FR-5.1.1, FR-5.5.1, FR-2.4.2, FR-2.3.3, FR-8.3.1 | ![Proposed][proposed] |
| AC-5.5.2 | A locked session is playing a standard video | From another device, protect the file or its parent folder. Repeat with the viewing page suspended and then resume it. | On notification or refresh, playback stops and the preview clears and closes. The nearest accessible folder opens with the FR-5.5.1 protection message and no protected name or path. Dismiss leaves the session locked. Unlock requires the master password before previewing again. | FR-5.1.1, FR-5.5.1, FR-7.1.2, FR-7.2.1, FR-8.3.1, FR-8.3.2 | ![Proposed][proposed] |
| AC-5.5.3 | An unlocked session has a file open in preview | From another device, add and remove protection, rename the file, then move its parent folder. Close the preview and open the original saved link. | The preview stays open through each change and shows the current name and path. Closing returns to the current parent. The old link shows “404 Not Found”. | FR-5.1.1, FR-5.5.2, FR-2.4.2, FR-1.2.2, FR-8.3.1 | ![Proposed][proposed] |

### 7.6 Download

#### 7.6.1 Original files

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-6.1.1 | The original file is available for comparison | The owner renames it, moves it, then downloads it | Only the destination lists the file, with its new name and identical bytes | FR-6.1.1, FR-2.2.1, NFR-6.1.1 | ![Proposed][proposed] |
| AC-6.1.2 | The owner uploads `Café.PDF` with é encoded as U+0065 U+0301 | The owner reloads the folder, downloads the file, renames it to `MyFile.Pdf`, and downloads it again | The listing and first download name preserve the original character sequence and case. The second download uses the exact new name. | FC-3.1.4, FR-6.1.1, FR-2.2.1 | ![Proposed][proposed] |
| AC-6.1.3 | A standard file and a protected file are each exactly at the default FC-3.2.2 limit | On each NFR-8.5.1 combination, unlock and download both files | Both downloads succeed and match the original bytes. | FC-6.1.1, FR-6.1.1, NFR-6.1.1, NFR-8.5.1 | ![Proposed][proposed] |

#### 7.6.2 Concurrency

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-6.2.1 | A file is downloading from a nested folder | From another tab and another device, try to rename, move, delete, or change protection on the file and its ancestors. Then rename an unrelated file in the same folder. | Each conflicting change fails immediately with the FR-6.2.1 warning. No partial changes occur. The unrelated rename succeeds and the download finishes with the original bytes. | FR-6.2.1, FR-2.3.3, NFR-6.1.1, FR-2.4.4 | ![Proposed][proposed] |
| AC-6.2.2 | Two unlocked devices can access a protected photo | Start a download on one device and lock its session. On the other device, try to rename the photo, preview it, and start a second download. Retry the rename after the first download ends while the second is still active. | Both renames are blocked. The preview and second download work. Locking the first session leaves the original transfer and its shared lock in effect. | FR-6.3.1, FR-6.2.1, FR-6.2.2, FR-2.4.4 | ![Proposed][proposed] |
| AC-6.2.3 | One download of a file remains active | In separate trials, let it complete, force a transfer failure, or cancel it. Immediately rename the file from another authorized device. | The rename succeeds in every trial without waiting for an exclusive lock lease to expire. | FR-6.2.2, FR-2.4.2, FR-2.4.4 | ![Proposed][proposed] |
| AC-6.2.4 | A file is being renamed, moved, or deleted, directly or through a parent folder | For each operation, try to download the file from another tab and another device. Retry after the operation succeeds and, in separate trials, after it fails or is canceled. | Each first attempt shows a prompt that names the operation and advises trying again later. No download starts, then or automatically afterward, and the operation is unaffected. Each retry downloads the original bytes, except after a successful deletion, which reports that the file no longer exists. | FR-6.2.3, FR-2.4.1, FR-2.4.2, FR-2.4.3, NFR-6.1.1 | ![Proposed][proposed] |

#### 7.6.3 Downloads during session lock

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-6.3.1 | The owner starts a protected download while unlocked | In separate trials, the owner locks the session or stays idle for five minutes during transfer, then tries to browse a protected folder and start another protected download | The original transfer finishes without another prompt and its bytes match the original. Cloud Drive hides protected metadata and blocks both new actions until the owner unlocks. | FR-6.3.1, FR-7.2.1, FR-7.2.2, FR-7.2.4, NFR-6.1.1 | ![Proposed][proposed] |

### 7.7 Encryption

#### 7.7.1 Protecting items

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-7.1.1 | The owner selects protection for one of two photos before upload | They upload both, lock protected items, try to preview and download both photos, and enter a wrong password when prompted | The standard photo remains accessible. The protected photo appears as “Locked File” without its name or thumbnail. Both preview and download are blocked. | FR-7.1.1, FR-7.2.1 | ![Proposed][proposed] |
| AC-7.1.2 | An existing folder contains nested files | The owner protects it, creates a subfolder, uploads a file there, and moves another folder into it | A warning precedes conversion. All existing, new, and moved descendants are protected. | FR-7.1.1, FR-7.1.2 | ![Proposed][proposed] |
| AC-7.1.3 | A file and a nested folder inherit protection | The owner tries to remove it in place, then moves both to the root | Removal is blocked. Both items and all descendants remain protected after the move. | FR-7.1.3, FR-7.1.4 | ![Proposed][proposed] |
| AC-7.1.4 | A protected file at the root is unlocked | The owner tries removal with a wrong password, cancels after a correct password, then repeats and confirms | Only the final attempt makes the file standard. Its bytes are unchanged. | FR-7.1.4, NFR-6.1.1 | ![Proposed][proposed] |
| AC-7.1.5 | A new protected folder and document have distinctive test names and contents | The owner uploads, previews, and downloads the document while inspecting service requests, stored data, and logs | Inspection finds no readable protected names, contents, previews, thumbnails, passwords, recovery keys, or usable decryption keys. | NFR-7.1.1, NFR-7.1.2 | ![Proposed][proposed] |
| AC-7.1.6 | A protected upload or folder conversion is underway | Encryption fails midway | The app reports failure, preserves existing originals, sends no standard upload, and shows no false success or folder protection status. | NFR-7.1.3 | ![Proposed][proposed] |
| AC-7.1.7 | A protected folder at the root contains a file and a subfolder | The owner removes protection from the parent, then adds a file and a folder to both the parent and the existing subfolder using the defaults | The parent becomes standard. Its existing file and subfolder stay protected. New items are standard in the parent and protected in the existing subfolder. | FR-7.1.2, FR-7.1.4 | ![Proposed][proposed] |
| AC-7.1.8 | The session is locked or locks before confirmation | The owner tries to rename or move a protected file, a protected folder, or a standard folder containing a protected item | Nothing changes until the owner unlocks. After unlocking, valid renames and moves succeed and protected items stay protected. | FR-2.2.1, FR-7.1.3, FR-7.1.5 | ![Proposed][proposed] |
| AC-7.1.9 | The session is locked in a verified browser profile | Protect an existing standard file and a standard folder containing both standard and protected items | Both changes succeed without a password prompt. The session stays locked and shows “Locked File” and “Locked Folder” without revealing protected details. After unlocking, the owner can verify that every descendant is protected. | FR-7.1.1, FR-7.1.2, FR-7.2.1 | ![Proposed][proposed] |
| AC-7.1.10 | Two unlocked devices show a standard folder with nested standard and protected items | Add protection on one device while checking the folder on the other. Force a failure midway, reload both devices, then retry successfully. | Neither device sees a partial change. After failure, the owner sees an error and each item retains its original protection setting. On success, the folder and all descendants become protected together. | FR-7.1.2, FR-7.1.6, NFR-7.1.3 | ![Proposed][proposed] |
| AC-7.1.11 | Two unlocked devices show a protected folder at the root with nested contents | Confirm removal of folder protection on one device while checking the folder on the other. Force a failure midway, reload both devices, then retry successfully. | Both devices show the folder and all descendants as protected until removal succeeds. The failure is reported. On success, only the selected folder becomes standard. | FR-7.1.4, FR-7.1.6, NFR-7.1.3 | ![Proposed][proposed] |
| AC-7.1.12 | A folder contains a protected file whose name is known to the tester | While locked, try to create a standard folder with that name and inspect the service response. Separately, use only a copy of the stored drive data to try to read or confirm the name. | The conflict shows only the FC-3.1.10 message. The response reveals nothing else about the conflicting item. The copied data neither reveals the name nor confirms the guess. | FC-3.1.4, FC-3.1.10, NFR-7.1.4 | ![Proposed][proposed] |
| AC-7.1.13 | The browser profile is verified, the session is locked, and a standard file and a protected folder share a parent folder | Try to move the file into the protected folder and cancel the unlock prompt. Retry and unlock with the master password. In a separate trial, protect the file in place while locked. | Canceling leaves the file standard and in its original location. After unlocking, the owner can see the destination’s name and complete the move, and the file becomes protected. Protecting the file in place succeeds without a password prompt and the session stays locked. | FR-2.2.1, FR-7.1.1, FR-7.1.2, FR-7.1.5 | ![Proposed][proposed] |

#### 7.7.2 Session lock

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-7.2.1 | A protected PDF and a protected photo are in different folders | On each device the owner unlocks once, previews both files, and downloads them | One unlock per session allows local previews and unchanged downloads on each supported platform. Touch controls on iPhone and iPad work without horizontal scrolling. | FR-7.2.1, FR-6.1.1, FR-5.1.1, NFR-8.4.1 | ![Proposed][proposed] |
| AC-7.2.2 | Multiple protected items are unlocked and a protected preview is open | In separate trials, the owner clicks Lock once, stays idle for five minutes, or closes the browser and reopens it after the grace period | All protected items lock. The preview closes and protected names disappear. New previews and downloads require another unlock. No readable preview or thumbnail remains in browser storage. | FR-7.2.1, FR-7.2.2, FC-7.2.1, NFR-7.1.2 | ![Proposed][proposed] |
| AC-7.2.3 | A locked folder contains files and subfolders | The owner opens “Locked Folder” and enters an incorrect master password, then the correct one | The app prompts for the password. The folder’s actual name, thumbnails, and contents stay hidden until the correct password opens the folder. | FR-7.2.1 | ![Proposed][proposed] |
| AC-7.2.4 | The owner starts sessions in two laptop browsers, on a phone, and on another computer | The owner unlocks one laptop browser, then unlocks the phone and locks the laptop browser | Initially all sessions are locked. The first unlock affects only the selected browser. The phone stays unlocked when the laptop locks. The other sessions stay locked throughout. | FR-7.2.1, FR-7.2.2 | ![Proposed][proposed] |
| AC-7.2.5 | A standard folder contains a protected file and a protected subfolder | The owner locks the session and inspects both entries and their details | Only “Locked File” and “Locked Folder” appear. Neither entry reveals a name, size, timestamp, thumbnail, or other metadata. | FR-7.2.1 | ![Proposed][proposed] |
| AC-7.2.6 | A laptop and phone have unlocked sessions with protected previews open | In separate trials the owner changes or resets the master password on the laptop, then unlocks only the phone with the new password | Both sessions lock automatically, close protected previews, and hide protected names. Unlocking the phone leaves the laptop locked. | FR-7.2.1, FR-7.3.2, FR-7.2.3 | ![Proposed][proposed] |
| AC-7.2.7 | Two Cloud Drive tabs share a browser profile on one device | Unlock in the first tab, browse in the second after four minutes, then leave both idle for five minutes. Unlock again and select Lock in the second tab. | Both tabs unlock together, stay unlocked past the original deadline, and lock together five minutes after the last activity. Manual locking in either tab locks both immediately. | FR-7.2.1, FR-7.2.2 | ![Proposed][proposed] |
| AC-7.2.8 | The owner has started adding or removing protection on a file or folder | In separate trials, select Lock or leave the session idle for five minutes during the change | All tabs lock and hide protected details. The change finishes without another prompt. The session stays locked. After unlocking, the owner sees the requested protection status. | FR-7.1.1, FR-7.1.4, FR-7.2.1, FR-7.2.2, FR-7.2.4 | ![Proposed][proposed] |
| AC-7.2.9 | An authorized rename, move, or confirmed deletion of a protected item is underway | Lock the session during each operation and try to rename another protected item | The original operation finishes without another prompt. The second change requires unlocking. | FR-2.2.1, FR-2.3.2, FR-7.1.5, FR-7.2.4 | ![Proposed][proposed] |
| AC-7.2.10 | Two tabs share an unlocked session | Leave both tabs idle, first with the default warning interval and then with a custom interval | Both tabs show the countdown after 4 minutes 40 seconds by default or when the configured interval remains. With no response, both lock after five minutes of inactivity in either trial. | FR-7.2.2, FR-7.2.5 | ![Proposed][proposed] |
| AC-7.2.11 | Two tabs show the inactivity warning | Select “Stay Unlocked” in one tab before expiry. When the warning next appears, select “Lock Now” in the other tab. | The first choice dismisses both warnings and starts a fresh five-minute timer without a password prompt. The second immediately locks both tabs. | FR-7.2.2, FR-7.2.5 | ![Proposed][proposed] |
| AC-7.2.12 | A protected upload, download, or file or folder change is underway | For each operation, change or reset the master password from the same device and, in a separate trial, from another device | All sessions lock and hide protected details. The original operation finishes without interruption or another password prompt. A new protected download still requires unlocking with the new password. | FR-4.6.2, FR-6.3.1, FR-7.2.1, FR-7.2.3, FR-7.2.4 | ![Proposed][proposed] |
| AC-7.2.13 | An unlocked session is playing a video or audio clip longer than five minutes or displaying a PDF | Leave all tabs idle through the warning and timeout. Repeat for standard and protected copies of each file. | The session locks five minutes after the last interaction. Protected playback stops and protected previews close. Standard playback continues and standard previews stay open. | FR-5.1.1, FR-7.2.1, FR-7.2.2, FR-7.2.5 | ![Proposed][proposed] |
| AC-7.2.14 | Two tabs share an unlocked session | After four idle minutes, use Play, Pause, video seeking, manual volume adjustment, or PDF scrolling in one tab. Test each action separately. | Both tabs stay unlocked past the original deadline and lock five minutes after the action if there is no further interaction. | FR-5.1.1, FR-7.2.2 | ![Proposed][proposed] |
| AC-7.2.15 | One Cloud Drive tab is open | Open a second tab while locked. Unlock, open a third tab, and close the first two. After four idle minutes, refresh the only remaining tab, let it return within the grace period, and switch to an unrelated tab. | The second tab initially opens locked and the third opens unlocked. The remaining tab stays unlocked through the refresh and locks five minutes after the last Cloud Drive interaction. | FR-7.2.1, FR-7.2.2, FC-7.2.1 | ![Proposed][proposed] |
| AC-7.2.16 | Two browser profiles are unlocked on the same device | Close the last Cloud Drive tab in one profile, leave the browser open, and reopen Cloud Drive in that profile after the grace period. | Standard items remain available. Protected items are hidden and require the master password to unlock. The other profile stays unlocked. | FR-7.2.1, FR-7.2.2, FC-7.2.1 | ![Proposed][proposed] |
| AC-7.2.17 | An unlocked session has a protected video playing, a standard photo loaded, and a protected upload in progress across three tabs | Disconnect the device, then reconnect before the resume deadline with the upload page still open and the master password unchanged. | On confirmed loss, all tabs lock immediately, the video stops and closes, and the photo stays open. On reconnect, the views refresh and the upload resumes with protected details hidden. Unlocking still requires the current password. | FR-4.3.1, FR-4.6.2, FR-7.2.1, FR-7.2.6, FR-8.3.2, FC-4.3.1 | ![Proposed][proposed] |
| AC-7.2.18 | A previously unlocked device has locked after losing connectivity | Change or reset the master password on another device, then reconnect the first device and try both passwords. | The first device refreshes and stays locked. The old password fails and only the new password unlocks protected items. | FR-7.2.3, FR-7.2.6, FR-8.3.2 | ![Proposed][proposed] |
| AC-7.2.19 | An unlocked session has been idle for four minutes | Interrupt only live updates while Cloud Drive remains reachable. Restore updates before the inactivity deadline. | Updates reconnect automatically. The session stays unlocked until the original five-minute deadline and then locks without further interaction. | FR-7.2.2, FR-7.2.6 | ![Proposed][proposed] |
| AC-7.2.20 | One unlocked tab is open, with the default grace period in one trial and a custom one in another | Close the tab and reopen Cloud Drive just before the grace period ends. Repeat, reopening just after it ends. Then unlock, close the tab shortly before the inactivity deadline, and reopen after the deadline but within the grace period. Finally, unlock, select Lock, and refresh. | Only the first reopening stays unlocked, with its inactivity deadline unchanged. Every other case requires the master password. | FR-7.2.2, FC-7.2.1 | ![Proposed][proposed] |
| AC-7.2.21 | A standard folder contains a protected photo and the session is locked | Open the photo, unlock, close the preview, then reopen the photo before timeout. Repeat using the option to open another tab. | The first preview opens in the same tab and closes back to the original folder. Returning preserves the unlock deadline. Reopening needs no second password. Only the explicit new-tab action opens another tab. | FR-7.2.7, FR-7.2.1, FR-5.1.1 | ![Proposed][proposed] |
| AC-7.2.22 | An active upload, download or protection change depends on the current page | Choose a destination that would interrupt the operation. Select “Stay here,” then try again and select “Open in new tab.” | The first choice leaves the view unchanged. The second opens the requested destination in another tab with the usual access checks. Neither choice cancels or restarts the original operation. | FR-7.2.7, FR-7.2.8 | ![Proposed][proposed] |
| AC-7.2.23 | An interrupted upload or protection change is still resumable | Open a destination through the new-tab prompt. Restore connectivity before the deadline. | The original page resumes the operation under the existing deadline without repeating completed work. | FR-7.2.8, FR-4.3.1, FR-7.5.4 | ![Proposed][proposed] |
| AC-7.2.24 | An upload is running | Browse another folder without interrupting the upload. After completion, open a protected item. | Both actions use the current tab without a navigation prompt. The normal unlock rules apply. | FR-7.2.7, FR-7.2.8 | ![Proposed][proposed] |

#### 7.7.3 Master password

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-7.3.1 | The owner forgot the master password | On a new authorized device the owner tries an invalid recovery key, then resets the password with the current key | The invalid key fails. The reset issues a new key, invalidates the previous key, and allows a byte-identical download using the new password. | FR-7.4.1, FR-7.3.2, NFR-6.1.1 | ![Proposed][proposed] |
| AC-7.3.2 | The status is “Not set” | The owner uploads a standard file, then separately tries each first-use action in FR-7.3.1 and cancels setup | The standard upload succeeds. Each protected action waits for setup. Cancellation leaves the status and drive unchanged. | FR-7.3.1 | ![Proposed][proposed] |
| AC-7.3.3 | The owner starts setup for a protected upload | They try mismatched entries and a weak password, then enter a valid password twice and complete setup | Each rejection explains the error and leaves the upload pending. After setup, the upload can proceed. The status remains “Set” after locking. | FR-7.3.1, FR-7.3.2 | ![Proposed][proposed] |
| AC-7.3.4 | The session is unlocked and protected files exist | The owner tries changing the password without a recovery key, then with the current key and mismatched passwords, then with the same key and matching valid entries | Both failures leave the password and key unchanged. Success replaces the key and automatically locks the session. The old password fails and the new password unlocks byte-identical downloads. | FR-7.4.1, FR-7.3.2, FR-7.2.3, NFR-6.1.1 | ![Proposed][proposed] |
| AC-7.3.5 | Setup, change, and reset each have valid prerequisites | In each flow, submit matching, unlisted passwords of 14, 15, 128, and 129 code points, then mismatched entries | Only the matching 15 and 128 cases pass. Rejections explain the reason without echoing the password or changing credentials. | FC-7.3.1, FC-7.3.4, FR-7.3.2 | ![Proposed][proposed] |
| AC-7.3.6 | Valid passphrases include lowercase-only text, emoji, accented letters, and leading and trailing spaces | Paste or autofill the entries, then unlock with equivalent Unicode spellings and separately with changed case or removed spaces | Equivalent spellings unlock. Changed case or removed spaces fail. No character mix is required. | FC-7.3.1, FC-7.3.2 | ![Proposed][proposed] |
| AC-7.3.7 | The local list contains a length-valid example from each blocked category | During setup, change, and reset, submit each example and an otherwise valid passphrase containing one example | Each complete match fails with an explanation. The longer unlisted passphrase passes. Rejections preserve existing credentials. | FC-7.3.3, FC-7.3.4 | ![Proposed][proposed] |
| AC-7.3.8 | A valid master password has been set | Advance the test clock by a year and unlock with the same password | Protected items unlock without a forced password change. | FC-7.3.5 | ![Proposed][proposed] |
| AC-7.3.9 | Test passwords are unique and identifiable | Inspect requests, logs, and analytics during accepted and rejected entries in all three flows | Screening runs locally with no remote lookup. No password appears in requests, logs, or analytics. | NFR-7.1.1, NFR-7.3.1 | ![Proposed][proposed] |
| AC-7.3.10 | Protection is set up in another profile | In a fresh profile, try a protected upload into a standard folder. Cancel, try a wrong password, then verify successfully. Lock, refresh and repeat. Clear site data and retry. | No upload starts on cancellation or failure. Standard uploads remain available. The verified profile can upload while locked without another prompt until site data is cleared. | FR-7.3.5, FR-4.6.1 | ![Proposed][proposed] |
| AC-7.3.11 | A verified profile is locked | Present a different drive encryption key and attempt a protected upload. Reload and retry. | Both attempts show a security warning. No protected data is uploaded and the trusted key remains unchanged. | FR-7.3.6, FR-4.6.1 | ![Proposed][proposed] |
| AC-7.3.12 | The owner has verified a browser profile | Change or reset the master password, then add protection to a standard file in place while locked. | The existing key remains trusted and the session stays locked. No new verification prompt appears. | FR-7.3.5, FR-7.1.1, FR-7.2.3 | ![Proposed][proposed] |

#### 7.7.4 Recovery key

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-7.4.1 | The owner has two Cloud Drive tabs open | In separate trials, complete setup, a password change, a reset, and key regeneration | Only the initiating tab shows the new key and both warnings. After a password change or reset, all sessions remain locked while the dialog is visible. | FR-7.4.1, FR-7.2.3 | ![Proposed][proposed] |
| AC-7.4.2 | The session is unlocked and the owner requests a new recovery key without supplying the old key | The owner tries an incorrect master password, then the current one | The first attempt changes nothing. The second displays a new key with the warning. The unchanged password still unlocks existing protected files. | FR-7.4.1, FR-7.4.2 | ![Proposed][proposed] |
| AC-7.4.3 | The owner has saved both the previous and replacement keys after a password change, reset, or key regeneration | For each case, the owner attempts a password reset with the previous key, then the replacement | The previous key fails. The replacement allows the reset. | FR-7.4.1, FR-7.3.2, FR-7.4.2 | ![Proposed][proposed] |
| AC-7.4.4 | The owner has just regenerated the recovery key | They immediately request another key and enter the current master password again | The second request succeeds without a waiting period. Only the newest key can reset the password. | FR-7.4.1, FR-7.4.2 | ![Proposed][proposed] |
| AC-7.4.5 | A new recovery key is visible | In one trial, copy the key and select “I have saved my recovery key”. In another, select ✕ without copying. Reload after each trial. | Copy places the exact key on the clipboard. Both choices close the dialog without further confirmation. The operation stays complete and the key cannot be viewed again. | FR-7.4.1, FR-7.4.3, FR-7.4.4 | ![Proposed][proposed] |
| AC-7.4.6 | The owner has copied a new recovery key | Let the countdown expire without acknowledgment, first with the default timeout and then with a custom timeout. Use the copied key to reset the password. | The countdown starts at 02:00 by default or the configured duration. The dialog closes at zero. The copied key still works. | FR-7.3.2, FR-7.4.3, FR-7.4.4 | ![Proposed][proposed] |
| AC-7.4.7 | A regenerated key is visible in an unlocked session | Select Lock in another tab of the session before the countdown ends, then unlock again | The dialog closes immediately. Unlocking does not reveal the key again. | FR-7.2.2, FR-7.4.1, FR-7.4.4 | ![Proposed][proposed] |
| AC-7.4.8 | The owner has copied a recovery key and left its dialog open | Regenerate the key from another tab and, in a separate trial, another device. Dismiss the notification in the original tab. | On notification the old dialog closes immediately. The warning contains neither key. Dismissal leaves the dialog closed. Only the requesting tab shows the new key. The clipboard and all session lock states remain unchanged. | FR-7.4.1, FR-7.4.2, FR-7.4.3, FR-7.4.4, FR-7.4.6 | ![Proposed][proposed] |
| AC-7.4.9 | A recovery key dialog is open on one device | On another device, change or reset the master password using the displayed key. Test both flows. | All sessions lock. The original tab replaces the old dialog with the FR-7.4.6 notification. Only the initiating tab shows the new key after locking. | FR-7.4.1, FR-7.2.3, FR-7.4.4, FR-7.4.6 | ![Proposed][proposed] |
| AC-7.4.10 | A tab displaying a recovery key is suspended or disconnected | Replace the key on another device, then resume or reconnect the original tab before the original countdown expires. | The invalidated key never reappears or becomes available to copy. The replacement key remains confined to the initiating tab. | FR-7.4.1, FR-7.4.6, FR-8.3.2 | ![Proposed][proposed] |

#### 7.7.5 Protection conversion

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-7.5.1 | A standard folder contains one large file, several small files, and a protected file | Request protection and cancel at the first prompt. Request it again, confirm, and lock the session during the conversion. | The prompt shows the count and total size of the standard files and warns that the page must stay open. Canceling changes nothing. After confirmation, the percentage follows data size and the file count advances. Progress continues without names or paths while locked. The folder appears protected only on completion. | FR-7.5.1, FR-7.5.2, FR-7.5.5, FR-7.2.4 | ![Proposed][proposed] |
| AC-7.5.2 | A conversion is active or interrupted within its resume window | From another locked device, dismiss the cancellation prompt, then retry and confirm. In a separate trial, confirm an old prompt after the conversion finishes and another starts. | Dismissal preserves the conversion. Confirmation leaves every item standard and unchanged, releases its exclusive and shared locks immediately, and prevents resumption. Partial encrypted copies are later removed under FC-4.3.2. The old prompt reports that its conversion finished and does not affect the new one. | FR-7.5.3, FR-7.5.5, FR-7.5.6, FC-4.3.2 | ![Proposed][proposed] |
| AC-7.5.3 | A folder conversion has completed several files when the connection drops and the session locks | The connection returns before the resume deadline with the page still open. Repeat with automatic recovery failing and retry manually. | The conversion resumes without unlocking or repeating completed files. On success, all items are protected and each download matches its original bytes after unlocking. | FR-7.5.4, FR-7.5.5, FC-4.3.1, NFR-6.1.1 | ![Proposed][proposed] |
| AC-7.5.4 | A folder conversion is partly complete | In separate trials, reload the page, close it, or stay disconnected through the resume deadline | The conversion cannot resume. All items stay standard and unchanged. Its exclusive and shared locks end no later than the resume deadline. Partial encrypted copies are eventually removed. | FR-7.5.4, FR-7.5.5, FR-7.5.6, FC-4.3.1, FC-4.3.2 | ![Proposed][proposed] |
| AC-7.5.5 | An unlocked session shows a standard folder and a protected destination folder | Move the standard folder into the protected folder while watching both locations from another device. Force a failure midway, then retry successfully. | The folder stays readable in its original location until the move succeeds. After failure, nothing has changed. On success, it appears only in the destination with all contents protected. | FR-7.1.2, FR-7.5.1, FR-7.5.5, FR-7.1.6 | ![Proposed][proposed] |
| AC-7.5.6 | A conversion is disconnected for longer than the FC-2.4.1 timeout but is still resumable | From another device, try to change or download an affected file, rename a parent folder, upload into the folder, preview an affected file, and rename an unrelated file. For a move, also try to claim the reserved destination name. | The preview and unrelated rename succeed. Every other action fails with an explanation and changes nothing. The conversion can still resume. | FR-2.4.2, FR-7.5.6, FC-2.4.1 | ![Proposed][proposed] |
| AC-7.5.7 | An upload is active in one trial and a conversion in another | From another tab and another device, try to start an upload and a conversion. Retry after the original operation ends. | Each first attempt is blocked with an explanation and an offer to cancel the original operation. Nothing is queued. Each retry can start immediately. | FR-4.4.1, FR-4.5.2, FR-7.5.3 | ![Proposed][proposed] |
| AC-7.5.8 | A large protected file at the root is unlocked | Request removal, enter the master password, and confirm. Lock the session and drop the connection midway, then reconnect before the resume deadline. | One prompt shows the file size and warns that the page must stay open. The conversion resumes without another password prompt. Until it succeeds, progress omits the name and path, and the file appears as “Locked File”. On success, the file becomes standard, its download matches the original bytes, and the session stays locked. | FR-7.1.4, FR-7.2.4, FR-7.5.7, FC-4.3.1, NFR-6.1.1 | ![Proposed][proposed] |
| AC-7.5.9 | Protection removal from a file is partly complete | In separate trials, cancel from another device, force a failure, close the page, or stay disconnected through the resume deadline. During the removal, try to start an upload and rename the file from another device. | The upload and rename are blocked with an explanation. In every trial the file stays protected and unchanged and no readable copy can be opened. Removal of partial readable copies starts when the conversion ends. | FR-4.5.2, FR-7.5.6, FR-7.5.7, NFR-7.1.1, NFR-7.1.3 | ![Proposed][proposed] |

### 7.8 User experience

#### 7.8.1 Folder view

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-8.1.1 | A listing includes an empty folder, a folder with nested files, a protected folder, and a standard file | View the listing while locked, then unlock | No folder shows a size. The standard folders show their names. “Locked Folder” changes to the protected folder’s name with a protection indicator. The file shows its name and size throughout. | FR-8.1.1, FR-7.1.1, FR-7.2.1 | ![Proposed][proposed] |

#### 7.8.2 Sorting and grouping

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-8.2.1 | A folder contains standard folders `Trips` and `books`, standard files `Photo10.jpg` and `Photo2.jpg`, and protected folders and files | The owner opens the folder while locked and reloads it | Both times the list shows `books`, `Trips`, all “Locked Folder” entries, `Photo2.jpg`, `Photo10.jpg`, then all “Locked File” entries. | FR-8.2.1, FR-7.2.1 | ![Proposed][proposed] |
| AC-8.2.2 | Standard and protected items share a folder | The owner unlocks the session, then locks it again | Unlocked items join their respective alphabetical groups and retain a protection indicator. Locking restores the original groups and hides protected details. | FR-8.2.1, FR-7.1.1, FR-7.2.1 | ![Proposed][proposed] |

#### 7.8.3 Live updates

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-8.3.1 | Multiple tabs and devices show the source and destination folders in locked and unlocked sessions | On one device, create a folder, upload a file, rename it, move it, protect it, and delete it. Check each step on every connected page. | Listings and paths update without manual reload. Locked sessions hide protected details. An unrelated transfer continues, scroll position and unrelated draft input are preserved, and idle sessions lock on schedule. | FR-8.3.1, FR-7.2.1, FR-7.2.2 | ![Proposed][proposed] |
| AC-8.3.2 | One page is disconnected and another suspended | On a third device, move a file, delete another, and protect a folder. Reconnect the first page and resume the second. | Both pages automatically show the current listings and protection status under their own session rules, with no duplicate or stale entries. | FR-8.3.2, FR-7.2.1 | ![Proposed][proposed] |

#### 7.8.4 Responsive layout

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-8.4.1 | The owner opens the drive in each combination in NFR-8.5.1, using portrait mode on iPhone and iPad | They create a folder, upload a JPEG, preview it, and download it | The workflow succeeds without horizontal page scrolling. Every step works by touch on iPhone and iPad. | NFR-8.4.1, FR-4.1.1, FR-6.1.1, FR-5.1.1, FR-2.1.1 | ![Proposed][proposed] |

#### 7.8.5 Browser support

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-8.5.1 | A V1 release candidate is ready | Review the recorded results for each browser and platform in NFR-8.5.1 | The recorded versions match NFR-8.5.1 at release time. All six combinations have passing results for every applicable in-scope feature test. | NFR-8.5.1 | ![Proposed][proposed] |

### 7.9 File safety

#### 7.9.1 Content validation

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-9.1.1 | An HTML file has a JPEG extension and a client-declared JPEG content type | The owner requests a preview | The app shows the FR-5.1.2 preview-failure message and offers the original as an attachment. | FR-5.1.2, NFR-9.4.1, NFR-9.1.2 | ![Proposed][proposed] |

#### 7.9.2 Execution prevention

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-9.2.1 | The owner uploads a script, an HTML file, and a ZIP archive | They request a preview and download each file | Each downloads unchanged as an attachment. No script runs, no archive is extracted, and no file is marked malware-free. | FC-3.3.1, NFR-9.1.1, NFR-9.2.1, NFR-9.4.1 | ![Proposed][proposed] |

#### 7.9.3 Preview isolation

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-9.3.1 | A test PDF contains embedded actions | The owner requests a preview | The app isolates the preview or offers download only. No embedded action runs, no other file or session data is exposed, and the drive stays unchanged. | NFR-9.2.1, NFR-9.3.1, NFR-9.4.1 | ![Proposed][proposed] |

### 7.12 Performance

#### 7.12.1 Responsiveness

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-12.1.1 | The reference library is loaded | Launch the drive, browse folders and preview a small image. Repeat navigation during a large transfer. | Record per-operation P95 by platform and review misses separately under load. | NFR-12.1.1 | ![Proposed][proposed] |
| AC-12.1.2 | A profile has verified the drive | Unlock, refresh while unlocked and manually lock with a protected preview open. | Record each P95 and review misses. Confirm the preview closes and protected details disappear. | NFR-12.1.2, FR-7.2.1 | ![Proposed][proposed] |
| AC-12.1.3 | Two active devices display the same folder | Rename a file on one device. | Measure when the other device displays the new name, record P95 and review misses. | NFR-12.1.3, FR-8.3.1 | ![Proposed][proposed] |

#### 7.12.2 File transfers

| ID | Given | When | Then | Covers | &numsp;&numsp;Status&numsp;&numsp; |
| --- | --- | --- | --- | --- | --- |
| AC-12.2.1 | Standard and protected test files are available | Upload and download each file. In separate runs, interrupt uploads and reconnect within the resume window. | Record first-progress P95, throughput and time to resume. Review misses and verify every download matches the original. | NFR-12.2.1, NFR-12.2.2, NFR-6.1.1 | ![Proposed][proposed] |

## 8. Open Questions

None.

## Appendix A. Terminology

These terms have the same meaning throughout the document. The last column
points to the full rules, which take precedence over the summary here.

### A.1 Access and sessions

| Term | Meaning | Rules |
| --- | --- | --- |
| **Owner** | The only user of Cloud Drive in V1. | FR-1.1.1 |
| **Drive** | All files and folders that belong to one owner, with their names, structure, and settings. V1 has one drive. Cloud Drive is the product. | – |
| **Private network** | The restricted network that a device must join to reach Cloud Drive. | FR-1.1.1 |
| **Direct link** | The address of one file or folder in Cloud Drive. | FR-1.2.1 through FR-1.2.3 |
| **Browser session** | All Cloud Drive tabs in one browser profile on one device. | [Browser session behavior](#browser-session-behavior) |
| **Session lock** | The state in which a browser session hides protected items until the owner enters the master password. | [5.7.2](#572-session-lock), FR-7.2.1, FR-7.2.2 |
| **Inactivity timer** | The countdown to an automatic session lock when the owner stops interacting. | FR-7.2.2, [Inactivity timer](#inactivity-timer) |
| **Grace period** | The short wait before a session locks after its last tab closes. | FC-7.2.1 |

### A.2 Protection

| Term | Meaning | Rules |
| --- | --- | --- |
| **Item** | A file or folder. | – |
| **Standard item** | An item without extra encryption. It is visible even while the session is locked. | FR-7.1.1 |
| **Protected item** | An item with client-side encryption. Its details and contents are visible only while the session is unlocked. | FR-7.1.1, FR-7.2.1 |
| **Client-side encryption** | Encryption performed on the owner’s device, so that stored copies are unreadable without the owner’s credentials. | NFR-7.1.1 |
| **Protection conversion** | The process of encrypting existing standard items. Removing protection from a file works the same way in reverse. | FR-7.5.1 through FR-7.5.7 |
| **Master password** | The one password that unlocks all protected items. | FR-7.2.1, FR-7.3.2 |
| **Recovery key** | A generated key, shown once, that is required to change or reset the master password. | FR-7.4.1, FR-7.3.2 |

### A.3 Locks and concurrency

| Term | Meaning | Rules |
| --- | --- | --- |
| **Exclusive lock** | A lock on files or folders, on every device, that lets one operation change them and blocks conflicting operations, including new uploads and downloads. | FR-6.2.3, FR-2.4.1, FR-2.4.3, FR-7.5.6 |
| **Lease** | A time limit on an exclusive lock. An active operation keeps renewing it, so an interrupted one cannot block an item forever. | FR-2.4.2, FC-2.4.1 |
| **Shared lock** | A lock on files or folders, on every device, that several operations can hold at once. It blocks changes until the last one ends. | FR-2.4.1, FR-2.4.4, FR-7.5.6 |
| **Reservation** | A claim on a name in a folder that prevents another item from taking it before an operation finishes. | FR-4.5.3 |
| **Optimistic concurrency control** | Rejecting a submitted change if the item has changed since the owner began the action. | FR-2.4.5 |

A session lock controls what the owner can **see**. Exclusive and shared
locks control what can be **changed**. For example, a locked session can
still have an upload running that holds a shared lock on its destination.

### A.4 Transfers

| Term | Meaning | Rules |
| --- | --- | --- |
| **Transfer** | An upload or a download. | FR-2.4.4 |
| **Active** | Currently running. | FR-4.5.2 |
| **Resumable** | Interrupted, but still able to continue in the same open page before the resume deadline. | FR-4.3.1, FC-4.3.1 |
| **Resume window** | The time allowed for resuming after an interruption. It ends at the **resume deadline**. | FC-4.3.1 |
| **Original** | The file exactly as the owner uploaded it, byte for byte. | FR-6.1.1, NFR-6.1.1 |

[proposed]: ../assets/status/proposed.svg
[deferred]: ../assets/status/deferred.svg
[implemented]: ../assets/status/implemented.svg
[verified]: ../assets/status/verified.svg
[retired]: ../assets/status/retired.svg
