# Cloud Drive V1 — Product Requirements Document

| Field | Value |
| --- | --- |
| Status | In Progress |
| Revision | 0.81 |
| Owner | Kun Xie |
| Last updated | 2026-12-28 |

## 1. Overview

Cloud Drive is a private, cross-platform cloud storage service for storing,
organizing, previewing, retrieving, and selectively encrypting personal files.

V1 provides **a responsive web interface** for desktop and mobile browsers.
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
**private network** (FR-501). They switch between their own Mac, iPhone, and
iPad (NFR-902), and are responsible for keeping the master password and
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

### Possible future access options

The owner could sign in at a public URL without joining a private network.
Separately, the service could let other people register and manage their own
private libraries. Neither capability has a scheduled release.

## 5. Functional Requirements

**Proposed** entries are planned for V1. **Deferred** entries are outside
V1. See the [status definitions and release rule](../README.md#requirement-status).

Each subsection lists its requirements, then any constraints. Apply the
file constraints in 5.2 through 5.6 to the original file before encryption.
Limits are inclusive. Lowering a limit preserves existing items and their
accessibility. If an operation violates a constraint, explain the violation
and leave the affected files and folders unchanged.

### 5.1 Access control

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-501 | Owner verification | V1 treats anyone granted access to Cloud Drive by the private network as the owner. No separate app sign-in is required. | 🔵 Proposed |
| FR-502 | Direct file links | After [access checks](#511-direct-link-behavior), open the file preview under FR-301 or offer the original download under FR-302. Start a download only when the owner explicitly selects it. | 🔵 Proposed |
| FR-503 | Invalid direct links | A successful rename or move invalidates previous links to the file or folder and, for a folder, all its descendants. Opening an invalid link shows the standard “404 Not Found” page without redirecting, prompting for a password, or revealing item details. | 🔵 Proposed |
| FR-504 | Getting a link | Every file and folder has its own link. Opening an item shows its link in the browser’s address bar, and the item’s menu offers a copy option. For protected items, offer the copy option only while unlocked. Links never include file names, folder names, or paths, for standard or protected items. | 🔵 Proposed |

#### 5.1.1 Direct link behavior

Check network access first (FR-501). For authorized requests, handle
invalid links under FR-503 before applying the tables below. The browser
session determines whether protected items are unlocked (FR-605).

##### File links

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

##### Folder links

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

The folder view shows the current path. The owner can navigate back
to any parent folder, including the root. Empty folders
offer upload and folder creation. Failed operations show what happened and
what the owner can do next.

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-401 | Folder navigation | Create and browse folders at the root and inside other folders. | 🔵 Proposed |
| FR-402 | Rename and move | Rename files and folders and move them between folders without changing file contents. | 🔵 Proposed |
| FR-403 | Move validation | Prevent moving a folder into itself or a descendant. | 🔵 Proposed |
| FR-404 | Permanent deletion | Selecting Delete opens a confirmation dialog warning that deletion cannot be undone. For a folder, the warning covers all files and subfolders at every level. Canceling or dismissing the dialog leaves everything unchanged. | 🔵 Proposed |
| FR-405 | Protected deletion | If the selection or any descendant is protected, the current browser session must be unlocked at confirmation. If locked, prompt for the master password before showing the confirmation dialog. A failed or canceled unlock leaves the entire selection unchanged. | 🔵 Proposed |
| FR-406 | Exclusive changes | Lock affected items across tabs, browsers, and devices when a rename, move, or protection change is submitted. For deletion, follow FR-409. Include descendants when the operation affects the whole folder tree. Reject conflicts immediately without queuing them. Explain which operation is blocking the change and when to refresh and retry. | 🔵 Proposed |
| FR-407 | Modification lock lifecycle | Automatically renew the lock while the operation is active. Release it immediately on completion, failure, or cancellation. An expired lock cannot authorize further changes. Modification locks are independent of session locking and the transfer restrictions in FR-410. Browsing, previewing, and downloading do not acquire an exclusive modification lock. Protection conversions follow FR-628 instead. | 🔵 Proposed |
| FR-408 | All-or-nothing deletion | After confirmation, permanently delete the selected item and all its descendants together. No device may see a partially deleted folder. If deletion fails, report the failure and leave the entire selection intact and unchanged. | 🔵 Proposed |
| FR-409 | Deletion lock | After any required unlock, lock the selection and all descendants before opening the deletion dialog. Renew the lock while the dialog is open and through deletion. Block changes to the selection, including changes through an ancestor, uploads, folder creation, and moves into, out of, or within the folder tree. Canceling or dismissing the dialog releases the lock immediately. If the lock expires, discard the pending confirmation and require a new deletion request. | 🔵 Proposed |
| FR-410 | Transfer path lock | Each upload or download locks the filename and every folder on its path across all tabs and devices. Reject attempts to rename, move, delete, or change protection on the file or any of those folders without interrupting the transfer. Unrelated items remain editable. Each folder stays locked until the last transfer using it releases its lock under FR-109 or FR-204. | 🔵 Proposed |
| FR-411 | Outdated changes | Reject a rename, move, deletion, or protection change if the target was renamed, moved, or changed protection since the owner began the action. Ask the owner to refresh and retry. If the target was deleted, report that it no longer exists. Never apply the action to a replacement item. | 🔵 Proposed |

**Constraints**

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-401 | Modification lock timeout | A modification lock expires after a configurable interval since acquisition or the last successful renewal, whichever is later. V1 defaults to 60 seconds. This timeout does not apply to protection conversions (FR-628). | 🔵 Proposed |
| FC-402 | Maximum folder depth | The configurable maximum defaults to 5 levels. The root is level 0. Each nested folder adds one level. Files do not add a level. | 🔵 Proposed |
| FC-403 | Maximum relative path length | The configurable maximum defaults to 1,024 UTF-8 bytes. Count the original names from the root through the target file or folder, including one `/` between names and no leading or trailing separator. | 🔵 Proposed |

Check FC-402 and FC-403 on creation, upload, rename, and move. Include
all affected descendants.

### 5.3 File properties and naming

Measure each individual name including any extension and excluding the
parent path.

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-701 | Minimum filename length | 1 character | 🔵 Proposed |
| FC-702 | Maximum filename length | 255 bytes when encoded in UTF-8 | 🔵 Proposed |
| FC-703 | Minimum file size | 0 bytes (empty files allowed) | 🔵 Proposed |
| FC-704 | Maximum file size | The per-file limit is configurable. V1 defaults to 10 GiB (10,737,418,240 bytes). | 🔵 Proposed |
| FC-705 | File types | Allow any file type for storage subject to the upload constraints and NFR-801 through NFR-805. Evaluate preview eligibility separately. | 🔵 Proposed |
| FC-706 | Prohibited filenames | Reject filenames that violate the [cross-platform naming rules](#531-cross-platform-naming-rules). | 🔵 Proposed |
| FC-707 | Duplicate filenames | Reject duplicate names among files and folders in the same parent folder. Use Unicode canonical normalization and ignore case only when comparing names. Preserve the exact name supplied at creation, upload, or the latest rename for storage, display, and download. Allow the same name in different folders. | 🔵 Proposed |
| FC-708 | Hidden files | Accept hidden files, including dotfiles such as `.env`. | 🔵 Proposed |
| FC-709 | Extensions | Accept files without extensions, such as `README`. | 🔵 Proposed |
| FC-710 | Unicode support | Support international characters, including Chinese characters and emoji. | 🔵 Proposed |
| FC-711 | Folder naming | Apply the same naming constraints to files and folders. | 🔵 Proposed |
| FC-712 | Naming consistency | Apply naming constraints during creation, upload, rename, and move operations. | 🔵 Proposed |
| FC-713 | Name conflict message | For uploads, folder creation, renames, and moves, use the same message for any existing or reserved name, whether standard or protected. Display “This name is unavailable in the destination folder. Choose another name and try again.” Reveal no details about the conflicting item or reservation. | 🔵 Proposed |

#### 5.3.1 Cross-platform naming rules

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

### 5.4 Upload

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-101 | Single file | Upload a single file into the current folder subject to the [file constraints](#53-file-properties-and-naming). | 🔵 Proposed |
| FR-102 | Progress | Show progress and a clear completion or failure message. | 🔵 Proposed |
| FR-103 | Batch upload | Select multiple files for upload and see each result separately. | ⚪ Deferred |
| FR-104 | Resume | When the connection returns before expiration, automatically resume from the last completed part in the same open page. Offer manual retry if automatic recovery fails. Reloading or closing the page requires a fresh upload. | 🔵 Proposed |
| FR-105 | Cancel | Let the owner cancel an active or resumable upload from any authorized tab, browser, or device. When an upload blocks a new one under FR-111, offer cancellation and require confirmation. Apply FR-108 while locked. Notify the original tab of remote cancellation immediately if connected or when it reconnects. | 🔵 Proposed |
| FR-106 | Starting while locked | Allow standard and protected uploads into a standard folder while locked. To start an upload into a protected folder, unlock the session with the master password first. | 🔵 Proposed |
| FR-107 | Lock during transfer | Manual or automatic locking leaves active uploads running while the page stays open. Previously authorized uploads can resume while locked under FR-104. Locking never changes the FC-101 deadline. | 🔵 Proposed |
| FR-108 | Progress while locked | Keep progress visible. For protected uploads, show “Protected File” and the percentage. Hide filenames and destination paths, including in completion and error messages. Standard uploads keep their filenames. | 🔵 Proposed |
| FR-109 | Destination path | Apply FR-410 to the destination path while an upload is active or resumable. For blocked folder changes, explain why the upload prevents the change and when to retry. Handle filename conflicts under FR-112. | 🔵 Proposed |
| FR-110 | Name conflict | Reject uploads that conflict with an existing file or folder under FC-707. Show the message in FC-713. | 🔵 Proposed |
| FR-111 | One upload at a time | While an upload is active or resumable, reject new uploads across all folders, tabs, browsers, and devices. Explain that the owner must finish or cancel the current upload. Do not queue new uploads. Allow the next upload as soon as the current one ends, without waiting for cleanup. A protection conversion (FR-623) counts as an upload under this rule, so neither can start while the other is active or resumable. | 🔵 Proposed |
| FR-112 | Filename reservation | Reserve the destination filename while the upload is active or resumable. Across all tabs and devices, reject any creation, rename, or move that would claim that name in the same folder under FC-707. Show the conflict message in FC-713. On success, the completed file takes the name. Otherwise, release the name as soon as the upload ends, without waiting for cleanup. | 🔵 Proposed |
| FR-113 | Cancellation outcome | Cancellation and completion cannot both succeed. Once canceled, an upload cannot accept more data, resume, or complete. If completion wins, report that the upload already finished and leave the file intact. A cancellation request applies only to the upload shown for confirmation. | 🔵 Proposed |

**Constraints**

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-101 | Resume timeout | The configurable resume window defaults to 30 minutes from interruption. Failed retries do not extend it. Once the window expires, the owner must restart from the beginning. The same window applies to protection conversions (FR-626). | 🔵 Proposed |
| FC-102 | Cleanup policy | Automatically remove abandoned upload data after a configurable interval from upload initiation, defaulting to one day. Never clean up an active upload or one still eligible to resume under FC-101. If the interval has elapsed, wait until the upload is neither active nor resumable. Cleanup may occur asynchronously. Apply the same policy to partial encrypted copies from protection conversions, measured from the start of the conversion. | 🔵 Proposed |

### 5.5 Preview

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-301 | Supported formats | Preview [supported formats](#551-supported-formats) within the limits in FC-301 using only the browser’s built-in viewers and playback controls. When the preview closes, return to the file’s current parent folder or the nearest accessible ancestor, including the root. | 🔵 Proposed |
| FR-302 | Fallback | When a file cannot be previewed, display an appropriate message and offer to download the original file. For oversized files, identify the category and its current preview limit. | 🔵 Proposed |
| FR-303 | Thumbnails | Show thumbnails for supported images and videos when browsing folders, subject to FR-605. Show a generic icon when a thumbnail is unavailable. Thumbnail generation failure must not prevent file upload. | ⚪ Deferred |
| FR-304 | Additional details | Show details such as user-defined tags and descriptions when browsing folders or previewing files, subject to FR-605. | ⚪ Deferred |
| FR-305 | Loss of access | As soon as the page learns that the file was deleted or became protected while the session is locked, stop playback, clear the preview, and close it under FR-301. Include changes inherited from a parent folder. For deletion, show “This file has been deleted and is no longer available.” For protection, hide the name and path and show “This file is now protected. Unlock to preview it again.” Offer Unlock and Dismiss. | 🔵 Proposed |
| FR-306 | Continued access | Keep the preview open when protection is removed or added in an unlocked session. After a rename or move of the file or an ancestor, keep the preview open and update the name and path if the session still has access. Otherwise apply FR-305. | 🔵 Proposed |

**Constraints**

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-301 | Maximum preview size | Configure a separate limit for each [preview category](#551-supported-formats). For both standard and protected files, disable preview if the original size before encryption exceeds the category limit. Use the same limits on every supported device. Preview limits do not affect uploads (FC-704) or downloads. | 🔵 Proposed |
| FC-302 | Separate size limits | Allow preview and download size limits to differ between standard and protected files or by device. | ⚪ Deferred |

#### 5.5.1 Supported formats

| Category | Supported formats | Default maximum preview size (FC-301) |
| --- | --- | ---: |
| Images | JPEG, PNG, WebP, GIF | 50 MiB |
| PDF | PDF | 50 MiB |
| Plain text | `.txt` | 5 MiB |
| Audio | MP3 | 100 MiB |
| Video | MP4 with H.264 video and AAC audio | 500 MiB |

All other formats are download-only, even if the browser can display them.
Examples include HEIC, MOV, HEVC video, Office documents, and archives.
Opening a protected preview or starting a protected download requires an unlocked session.
If a native preview fails or cannot be safely isolated, follow FR-302 and NFR-804.

### 5.6 Download

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-201 | Original file | Download the original file with its current name from the folder view. | 🔵 Proposed |
| FR-202 | Lock during transfer | A protected download started while unlocked continues through any lock covered by FR-615. Cloud Drive hides protected details throughout the locked session under FR-605. | 🔵 Proposed |
| FR-203 | Source path | Apply FR-410 to the source path. For blocked changes, show “This file is currently being downloaded. Wait for the download to finish or cancel it before making changes.” Allow authorized previews and additional downloads of the same file. | 🔵 Proposed |
| FR-204 | Restriction duration | Apply FR-203 when the first download starts. Keep it in effect across session locks until the last active download of that file completes, fails, or is canceled. Release it immediately afterward. | 🔵 Proposed |

**Constraints**

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-201 | Download size | Apply no separate download size limit. Every stored file, standard or protected, can be downloaded on every supported device. | 🔵 Proposed |

### 5.7 Encryption

#### 5.7.1 Protecting items

All items are owner-only. **Standard** is the default outside protected
folders. **Protected** adds client-side encryption. Protection belongs to each file or
folder. Lock status belongs to the browser session.

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-601 | Selection | The owner can protect files before upload, folders at creation, and existing standard files or folders. Once the master password is set, the owner can add protection to existing standard items while locked without entering the password. The session stays locked. Show which items are protected. | 🔵 Proposed |
| FR-602 | Inheritance | A protected folder automatically protects every file and subfolder inside it, at every level. This includes items added or moved in later. Moving in standard items follows FR-623. | 🔵 Proposed |
| FR-603 | Moves | Files and folders stay protected when moved out of a protected folder. Everything inside a moved folder stays protected too. | 🔵 Proposed |
| FR-604 | Removal | Removing protection makes only the selected file or folder standard. Existing contents stay protected. The owner must enter the master password and confirm, even when unlocked. Items inside a protected folder must stay protected. Removing protection from a file follows FR-629. | 🔵 Proposed |
| FR-611 | Locked items | Block new changes to protected items while locked. Require an unlocked session to rename or move a protected item or any folder containing one, or to move any item into a protected folder. Protecting an existing standard item in place does not require unlocking (FR-601). If the session locks before the owner confirms one of these changes, require unlocking again. | 🔵 Proposed |
| FR-620 | Atomic folder protection | Apply all changes required by FR-602 or FR-604 together when adding or removing folder protection. No device may see a partially applied change. If the operation fails, the folder and every descendant retain their original protection settings. | 🔵 Proposed |

Protection applies from the time it succeeds. Warn before converting existing
items that earlier copies may remain readable in backups or version history.
For sensitive files, choose protection before the first upload.

#### 5.7.2 Locking and unlocking

Each browser session starts locked. All Cloud Drive tabs in the same browser
profile on one device share a session. Other profiles, browsers, and devices
have independent sessions except when the master password changes (FR-614).
Unlocking is separate from owner verification (FR-501) and leaves stored
copies encrypted.

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-605 | Unlock and Access | The owner uses one master password to unlock all protected items. Locking stops protected playback and closes protected previews. Standard previews stay open and standard playback continues. While locked, show only “Locked File” or “Locked Folder” for each protected item. Hide names, sizes, timestamps, thumbnails, and all other item metadata. Upload progress follows FR-108. Block browsing protected folders and starting new protected downloads. Standard items remain accessible. | 🔵 Proposed |
| FR-606 | Session lock | Unlocking or selecting Lock in one tab affects every tab in the session. One click locks all protected items. Only [explicit owner interactions](#inactivity-timer) in Cloud Drive reset the shared five-minute inactivity timer across tabs. Apply the [browser session rules](#browser-session-behavior) when tabs open, refresh, or close and when the timer expires. Background operations and automatic retries do not count as owner activity. | 🔵 Proposed |
| FR-614 | Lock all sessions | A successful master password change or reset automatically locks every browser session on every device, including the session that made the change. Each session must unlock separately with the new password. | 🔵 Proposed |
| FR-615 | Operations during lock | A manual lock or inactivity timeout never interrupts an authorized operation already underway. The same rule applies on every device when the master password changes or is reset. Uploads, downloads, and file or folder changes, including protection changes, continue without another password prompt. Authorization covers only the original operation. Keep protected details hidden under FR-605. Completion never unlocks the session. | 🔵 Proposed |
| FR-616 | Inactivity warning | Show a countdown in all tabs of the unlocked session before the inactivity timer expires. The warning interval is configurable and defaults to 20 seconds. “Stay Unlocked” resets the shared timer without a password. “Lock Now” locks the session immediately. The warning itself never extends the deadline. | 🔵 Proposed |
| FR-621 | Connectivity loss | Apply the [connectivity loss and recovery rules](#connectivity-loss-and-recovery) immediately on confirmed loss of access to Cloud Drive. If only live updates disconnect and the drive remains reachable, reconnect automatically without changing the session’s lock status or inactivity deadline. | 🔵 Proposed |

**Constraints**

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-606 | Last tab grace period | After the last Cloud Drive tab in a session closes, wait for a configurable interval before locking, defaulting to 10 seconds. If a Cloud Drive tab opens or finishes refreshing in the same browser profile before the interval ends, keep the session unlocked. The grace period never extends the inactivity deadline. Selecting Lock always locks immediately. | 🔵 Proposed |

##### Browser session behavior

These rules apply within one browser profile on one device (FR-606).
Unless otherwise stated, each example begins after the owner unlocks.
Only protected items require unlocking.

| Action | Session status |
| --- | --- |
| Close one tab while other Cloud Drive tabs remain open | The remaining tabs stay unlocked. |
| Open another Cloud Drive tab in the same browser profile | The new tab inherits the current lock status and inactivity timer. |
| Refresh an existing Cloud Drive tab while others remain open | The session stays unlocked until the existing deadline. |
| Refresh the only Cloud Drive tab | The session stays unlocked until the existing deadline if the page returns within the grace period (FC-606). Otherwise it locks. |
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
| An active upload is interrupted | Follow FR-104 and FR-107. The resume window defaults to 30 minutes from interruption (FC-101). |
| An active protection conversion is interrupted | Follow FR-626 with the same resume window. |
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

#### 5.7.3 Master password and recovery key

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-607 | Recovery key | Issue a new recovery key on successful setup, password change, reset, or key regeneration. Each new key immediately replaces the previous key. Show it once with the warnings in the [recovery key dialog](#recovery-key-dialog), only in the tab that requested it. After a password change or reset, show the dialog after locking all sessions under FR-614. | 🔵 Proposed |
| FR-608 | First use | Show the drive’s master password status as “Set” or “Not set” independently of session lock status. Allow standard use without setup. If unset, prompt for setup before creating a protected folder, uploading a protected file, or protecting an existing item. Canceling leaves the item unchanged and starts no upload. | 🔵 Proposed |
| FR-609 | Master password | Use the same form for setup, changes, and resets. Require the current recovery key to change or reset the password, even when unlocked. Enter the new password twice. Apply the [master password policy](#master-password-policy). Preserve access to existing protected items. | 🔵 Proposed |
| FR-610 | Regenerate recovery key | Allow regeneration without a cooldown. Require the current master password each time, even when unlocked. No existing recovery key is needed. Keep the password, protected items, and each session’s lock status unchanged. | 🔵 Proposed |
| FR-612 | Password assistance | Offer a strength meter and advanced password analysis. | ⚪ Deferred |
| FR-613 | Password history | Check new passwords against previously used passwords. | ⚪ Deferred |
| FR-617 | Save recovery key | Let the owner copy the key to the clipboard and close the dialog with ✕ or “I have saved my recovery key”. Neither copying nor acknowledgment is required. Once closed, the dialog cannot show that key again. The owner can generate a replacement under FR-610. | 🔵 Proposed |
| FR-618 | Recovery key display timeout | Count down from a configurable duration, defaulting to 120 seconds from display. Close the dialog when the countdown ends, the session locks, or the key is replaced under FR-622, whichever comes first. Closing the dialog never invalidates the key or reverses the completed operation. | 🔵 Proposed |
| FR-619 | Recovery key export | Offer download and print controls for the recovery key. | ⚪ Deferred |
| FR-622 | Replaced recovery key | As soon as a tab learns that its displayed recovery key was replaced, close the old dialog and show the [replacement notification](#recovery-key-replacement-notification) without either key. Leave the clipboard unchanged. Never restore an invalidated dialog on reconnect or resume. | 🔵 Proposed |

##### Master password policy

The primary reference is [NIST SP 800-63B-4, section 3.1.1](https://pages.nist.gov/800-63-4/sp800-63b.html#passwords).
Its guidance addresses centrally verified passwords. Cloud Drive adapts
that guidance for local encryption without claiming NIST compliance.
The 128-character maximum is a V1 choice. Encourage a unique, long
passphrase or a password generated by a password manager.

| ID | Constraint | V1 rule | Status |
| --- | --- | --- | --- |
| FC-601 | Password length | Accept 15–128 Unicode code points inclusive after NFC normalization. Reject overlong entries without truncating them. | 🔵 Proposed |
| FC-602 | Password input | Allow printable Unicode characters and spaces. Preserve case and spaces. Require no mix of uppercase letters, lowercase letters, digits, or symbols. Allow paste and password managers. | 🔵 Proposed |
| FC-603 | Weak passwords | Reject whole-password matches on a local blocklist covering common and compromised passwords, predictable sequences, repeated characters, and Cloud Drive-specific guesses. A matching substring alone does not disqualify a passphrase. | 🔵 Proposed |
| FC-604 | Validation | Apply the same rules at setup, change, and reset. Require matching entries. Explain each rejection without displaying the password or changing the existing password or recovery key. | 🔵 Proposed |
| FC-605 | Expiration | Never require a password change solely because of its age. | 🔵 Proposed |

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

#### 5.7.4 Protection conversion

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-623 | Protection conversion | Adding protection to existing standard items, or moving them into a protected folder, starts a protection conversion that encrypts them on the owner’s device. Before starting, show the number of files to convert and their total size, warn that the page must stay open, and ask for confirmation. Canceling leaves everything unchanged. | 🔵 Proposed |
| FR-624 | Conversion progress | Show the overall percentage by data size, the number of files completed out of the total, and a clear completion or failure message. While locked, keep progress visible but omit names and paths. Do not show the items as protected until the conversion succeeds. | 🔵 Proposed |
| FR-625 | Cancel conversion | Let the owner cancel an active or resumable conversion from any authorized tab, browser, or device after confirmation, including while locked. When a conversion blocks an upload or another conversion under FR-111, offer cancellation. Cancellation and completion cannot both succeed. If completion wins, report that the conversion already finished. A request applies only to the conversion shown for confirmation. | 🔵 Proposed |
| FR-626 | Interrupted conversion | When the connection returns within the FC-101 window, automatically resume in the same open page, even while locked, without repeating completed files. Offer manual retry if automatic recovery fails. Reloading or closing the page abandons the conversion, and the owner must start again. An abandoned conversion ends no later than the resume deadline. | 🔵 Proposed |
| FR-627 | Conversion outcome | Until the conversion succeeds, keep all items standard, readable, and in their original location. On success, apply protection and any move to everything at once and permanently remove the previous readable copies. If the conversion fails, is canceled, or is abandoned, leave all items unchanged. | 🔵 Proposed |
| FR-628 | Conversion restrictions | While a conversion is active or resumable, including while disconnected, block other changes and new downloads for the affected items and their descendants. Also block renaming, moving, deleting, or changing protection on any folder in the source or destination path. For a move, reserve the destination name under FR-112. Explain what is blocking the action. Allow browsing and previews. Release all restrictions as soon as the conversion ends, without waiting for cleanup. | 🔵 Proposed |
| FR-629 | Protection removal from a file | Treat removal as a protection conversion under FR-623 through FR-626 and FR-628, with one prompt combining the FR-604 and FR-623 confirmations. Keep the file protected until the conversion succeeds, then make it standard at once. If the conversion fails, is canceled, or is abandoned, the file stays protected and unchanged. Start removing partial readable copies as soon as the conversion ends, without waiting for the FC-102 interval. | 🔵 Proposed |

### 5.8 User experience

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-901 | Default item ordering | List visible folders, locked folders, visible files, then locked files. Sort each visible group alphabetically by name, ignoring case and comparing numbers naturally. Keep each locked group in a stable order independent of hidden names. | 🔵 Proposed |
| FR-902 | Customizable ordering | Let the owner choose the sort field and direction. | ⚪ Deferred |
| FR-903 | Customizable grouping | Let the owner group files by attributes such as file type or user-defined tags. | ⚪ Deferred |
| FR-904 | Folder view | Show only the name for each folder and the name and size for each file. Apply the protection indicators in FR-601 and locked labels in FR-605. | 🔵 Proposed |
| FR-905 | Folder sizes | Calculate and display the total size of files in each folder and its subfolders. | ⚪ Deferred |
| FR-906 | Automatic refresh | Every successful change to shared drive state triggers an automatic refresh of affected content in all connected Cloud Drive tabs, browsers, and devices. Apply each session’s access and lock rules. Update in place without interrupting ongoing transfers, losing scroll position or unrelated input, or resetting the inactivity timer. | 🔵 Proposed |
| FR-907 | Missed updates | When a page reconnects or resumes after suspension, automatically refresh it to reflect all changes made while it was away. | 🔵 Proposed |

### 5.9 Future capabilities

| ID | Feature | Requirement | Status |
| --- | --- | --- | --- |
| FR-1401 | Trash bin | A future version could replace permanent deletion in FR-404 and FR-408 with a trash bin. Allow restoration until automatic removal after a configurable retention period, defaulting to one month from deletion. | ⚪ Deferred |
| FR-1601 | Library backup and restore | Automatically back up files and metadata so the owner can restore the library after data loss or corruption, including folder structure and access to protected files. | ⚪ Deferred |

## 6. Non-Functional Requirements

| ID | Category | Quality | Release criteria | Status |
| --- | --- | --- | --- | --- |
| NFR-101 | Upload | Reliability | Only completed uploads appear as files in the drive. Retrying cannot silently overwrite an existing file. Remove incomplete data according to FC-102. | 🔵 Proposed |
| NFR-201 | Download | Data integrity | Downloaded file contents must be byte-for-byte identical to the uploaded original, regardless of renaming, moving, encryption, or decryption. | 🔵 Proposed |
| NFR-202 | Download | Portability | Original files remain retrievable in their uploaded formats without conversion. | 🔵 Proposed |
| NFR-501 | Access control | Privacy | Opening a file or folder through a [direct link](#511-direct-link-behavior) must follow the same access and protection rules as browsing the drive. A link alone must never grant access or reveal protected information. | 🔵 Proposed |
| NFR-601 | Encryption | Confidentiality | Encrypt protected file contents and file and folder names on the owner’s device before transmission. For existing standard items, apply this rule to the protected replacement. Send readable contents or names of a protected item only to complete a removal the owner confirmed under FR-604. Keep the master password, recovery key, and usable decryption keys off the service and storage provider. | 🔵 Proposed |
| NFR-602 | Encryption | Local preview | Decrypt and validate protected previews on the owner’s device. Never persist readable protected previews or thumbnails in browser storage or send them to the service. | 🔵 Proposed |
| NFR-603 | Encryption | Failure handling | If a protected upload or a change to protection fails, report the failure and preserve existing originals. Never fall back to a standard upload. | 🔵 Proposed |
| NFR-604 | Encryption | Local password validation | Validate the master password entirely on the owner’s device. Never send the password or any part of a password-derived lookup value to a service for screening. Keep passwords out of logs and analytics. | 🔵 Proposed |
| NFR-605 | Encryption | Name conflict privacy | Detect name conflicts with protected items even while locked, without giving the service readable protected names. Someone with only a copy of the stored library data must not be able to read a protected name or confirm a guess. | 🔵 Proposed |
| NFR-801 | File safety | Untrusted uploads | Treat every upload as untrusted, including owner uploads. Keep archives intact and never label files as malware-free based on upload or preview success. | 🔵 Proposed |
| NFR-802 | File safety | Execution prevention | Neither the service nor the browser interface may run uploaded programs, scripts, macros, or embedded active content. | 🔵 Proposed |
| NFR-803 | File safety | Preview isolation | Preview only validated formats on the [preview list](#551-supported-formats). Isolate previews so file content cannot read other files, access the owner’s session, or modify the library. | 🔵 Proposed |
| NFR-804 | File safety | Download safety | If preview is unsupported, fails, or cannot be isolated, offer the original as a download attachment without displaying it inline. | 🔵 Proposed |
| NFR-805 | File safety | Content validation | Check file contents before preview. A filename extension and a client-supplied content type are insufficient. If the format is uncertain or inconsistent, disable preview. | 🔵 Proposed |
| NFR-901 | User experience | Responsive layout | Upload, download, preview, folder, and protection controls fit the browser width on all supported platforms. On iPhone and iPad, all controls work by touch without horizontal page scrolling. | 🔵 Proposed |
| NFR-902 | User experience | Browser compatibility | Support only the latest stable release of Chrome and Safari available on each of macOS, iPhone, and iPad at V1 release time. Older and prerelease versions are outside V1 support. | 🔵 Proposed |
| NFR-903 | User experience | Additional browsers and platforms | Extend support to other browser and platform combinations. | ⚪ Deferred |

### Operating constraints

- The first release is cloud-hosted and requires an internet connection.
- The initial operating budget is $20–30 per month. Actual storage volume
  and download traffic are unknown. Review measured usage before setting quotas.
- The owner must keep an independent copy of irreplaceable files until backup and restoration have been tested successfully.

## 7. Success Metrics and Acceptance Criteria

Before relying on V1 for personal files, run the acceptance scenarios with
a representative sample of documents, photos, videos, and archives. Target
all in-scope scenarios passing, zero mismatched downloads, and zero
unauthorized reads. Record sample sizes, platforms, browser versions, and results for each combination in NFR-902.

| ID | Category | Given | When | Then | Covers | Status |
| --- | --- | --- | --- | --- | --- | --- |
| AC-101 | Upload | The owner is viewing the root folder | They create Trips, open it, create May, and upload a photo there | Progress ends in success and Trips / May still lists the photo after reload | FR-101, FR-102, FR-401 | 🔵 Proposed |
| AC-102 | Upload | An upload is in progress | The connection drops before completion | The app shows the interruption. The partial file cannot be browsed, previewed, or downloaded. | FR-102, NFR-101 | 🔵 Proposed |
| AC-103 | Upload | An upload has completed several parts when the connection drops | The connection returns before expiration with the page still open | The app resumes automatically without resending completed parts. The finished file downloads unchanged. | FR-104, FC-101, NFR-201 | 🔵 Proposed |
| AC-104 | Upload | Automatic recovery fails | The owner retries before expiration on the same page | The app resumes from the last completed part. A failed retry leaves the original deadline unchanged. | FR-104, FC-101 | 🔵 Proposed |
| AC-105 | Upload | An interrupted upload reaches the default or a custom resume timeout | The owner tries to resume at the deadline while incomplete data still exists | The app requires a fresh upload. The cleanup policy removes the abandoned parts even if the owner never reconnects. | FC-101, FC-102, NFR-101 | 🔵 Proposed |
| AC-106 | Upload | In separate trials an upload is active or interrupted | The owner cancels and disconnects | The upload cannot resume or appear as a file. Any remaining parts are removed under FC-102. | FR-105, FC-102, NFR-101 | 🔵 Proposed |
| AC-107 | Upload | An upload is incomplete under the default or a custom cleanup policy | The owner reloads or closes the page and abandons the upload | A new page requires a fresh upload. Cleanup eligibility follows the configured interval from upload initiation. After cleanup, no abandoned parts remain. | FR-104, FC-102 | 🔵 Proposed |
| AC-108 | Upload | The session is locked and protection is set up | The owner uploads a file with protection enabled into a standard folder, then tries to upload into a protected folder | The first upload succeeds and appears as “Locked File.” The second requires unlocking before the folder opens. Files uploaded there inherit protection. | FR-106, FR-602, FR-605 | 🔵 Proposed |
| AC-109 | Upload | An upload into a protected folder is progressing and a protected preview is open | In separate trials the owner selects Lock or leaves all tabs in the session idle for five minutes | The preview closes and the folder becomes inaccessible. The upload continues as “Protected File” with an updating percentage. Neither the filename nor the destination path appears during transfer or on completion. | FR-102, FR-107, FR-108, FR-605, FR-606, FR-615 | 🔵 Proposed |
| AC-110 | Upload | A protected upload loses its connection and the session locks with the page open | In separate trials the connection returns before the original resume deadline or at the deadline | Before the deadline the upload resumes automatically without unlocking. At the deadline a fresh upload is required. Neither outcome reveals the filename or destination path. | FR-104, FR-107, FR-108, FC-101 | 🔵 Proposed |
| AC-111 | Upload | A standard file is uploading into a standard folder | The owner locks the session | The filename and progress remain visible and the upload continues to completion. | FR-107, FR-108 | 🔵 Proposed |
| AC-112 | Upload | A file is uploading to a folder | From the same device and another device, try to rename, move, delete, or change protection on the destination, directly or through a parent | Each affected operation fails without changing any items or interrupting the upload. A visible error explains that an upload is in progress and advises waiting or canceling it before retrying. | FR-109, FR-108, FR-410 | 🔵 Proposed |
| AC-113 | Upload | An upload is interrupted but still resumable | The owner tries to rename the destination, then retries after the last upload completes, is canceled, fails permanently, or reaches its resume deadline | The first attempt fails with a visible message explaining that the upload can still resume. The later rename succeeds without waiting for incomplete data cleanup. | FR-109, FR-105, FC-101, FC-102, FR-410 | 🔵 Proposed |
| AC-114 | Upload | The session is locked and a standard folder contains both standard and protected items | The owner attempts uploads with names that conflict with each type of item | Each upload fails visibly with the same message specified in FC-713. The error reveals no item details and the folder remains unchanged. | FR-106, FR-110, FC-707, FC-713 | 🔵 Proposed |
| AC-115 | Upload | The cleanup interval elapses during a resume window | In separate trials, reconnect on the same page just before the resume deadline or leave the upload interrupted through the deadline | The first upload resumes with all completed parts intact and continues past the deadline. The second becomes eligible for cleanup at the deadline and its parts are eventually removed. | FR-104, FC-101, FC-102 | 🔵 Proposed |
| AC-116 | Upload | A file is uploading | Try to upload another file to the same or a different folder from the current tab, another tab, another browser, and another device | Each attempt shows why it was blocked. The original upload continues. No rejected upload starts automatically when it finishes. | FR-111 | 🔵 Proposed |
| AC-117 | Upload | An interrupted upload can still resume | Try another upload, then retry after the original upload resumes and completes, is canceled, fails permanently, or reaches its resume deadline | The first attempt is blocked without affecting resume. Each retry after the original upload ends can start immediately, even if incomplete data remains. | FR-104, FR-105, FR-111, FC-101, FC-102 | 🔵 Proposed |
| AC-118 | Upload | A protected upload to a standard folder is active or resumable | From another locked device, try to claim the reserved name by creating a folder, renaming a file, or moving an item into the destination. Include case and Unicode variants. | Each conflict shows the FC-713 message without revealing protected details. The upload is unaffected. An unrelated rename in the same folder and creating the same name in another folder both succeed. | FR-108, FC-713, FR-112, FC-707, FR-410 | 🔵 Proposed |
| AC-119 | Upload | An upload has reserved a filename | Try to create a folder with that name immediately after the upload completes, is canceled, fails permanently, or reaches its resume deadline | On success, the uploaded file owns the name and the duplicate is rejected. In every other trial the name is available immediately, even if incomplete data remains. | FR-112, FC-101, FC-102, FC-707 | 🔵 Proposed |
| AC-120 | Upload | A protected upload is active or interrupted within its resume window | From another locked tab, browser, or authorized device, try a new upload. Dismiss cancellation, then retry and confirm. | The prompt shows “Protected File” and progress without a name or path. Dismissal preserves the upload. Confirmation releases its path and name immediately. A new upload can start manually before cleanup. The original tab reports cancellation immediately or on reconnect and cannot continue or resume. | FR-105, FR-108, FR-109, FR-111, FR-112, FR-113, FR-410, FC-102 | 🔵 Proposed |
| AC-121 | Upload | Another device shows a cancellation prompt | Confirm just before completion in one trial. In another, let the upload finish and start a new upload before confirming the old prompt. | If cancellation succeeds, completion fails and no file appears. If completion succeeds, the prompt reports that the upload finished. The completed file and the new upload remain unaffected. | FR-105, FR-113, NFR-101 | 🔵 Proposed |
| AC-201 | Download | The original file is available for comparison | The owner renames it, moves it, then downloads it | Only the destination lists the file, with its new name and identical bytes | FR-201, FR-402, NFR-201 | 🔵 Proposed |
| AC-202 | Download | The owner uploads `Café.PDF` with é encoded as U+0065 U+0301 | The owner reloads the folder, downloads the file, renames it to `MyFile.Pdf`, and downloads it again | The listing and first download name preserve the original character sequence and case. The second download uses the exact new name. | FC-707, FR-201, FR-402 | 🔵 Proposed |
| AC-203 | Download | The owner starts a protected download while unlocked | In separate trials, the owner locks the session or stays idle for five minutes during transfer, then tries to browse a protected folder and start another protected download | The original transfer finishes without another prompt and its bytes match the original. Cloud Drive hides protected metadata and blocks both new actions until the owner unlocks. | FR-202, FR-605, FR-606, FR-615, NFR-201 | 🔵 Proposed |
| AC-204 | Download | A file is downloading from a nested folder | From another tab and another device, try to rename, move, delete, or change protection on the file and its ancestors. Then rename an unrelated file in the same folder. | Each conflicting change fails immediately with the FR-203 warning. No partial changes occur. The unrelated rename succeeds and the download finishes with the original bytes. | FR-203, FR-408, NFR-201, FR-410 | 🔵 Proposed |
| AC-205 | Download | Two unlocked devices can access a protected photo | Start a download on one device and lock its session. On the other device, try to rename the photo, preview it, and start a second download. Retry the rename after the first download ends while the second is still active. | Both renames are blocked. The preview and second download work. Locking the first session leaves the original transfer and the restriction in effect. | FR-202, FR-203, FR-204, FR-410 | 🔵 Proposed |
| AC-206 | Download | One download of a file remains active | In separate trials, let it complete, force a transfer failure, or cancel it. Immediately rename the file from another authorized device. | The rename succeeds in every trial without waiting for the modification lock timeout. | FR-204, FR-407, FR-410 | 🔵 Proposed |
| AC-207 | Download | A standard file and a protected file are each exactly at the default FC-704 limit | On each NFR-902 combination, unlock and download both files | Both downloads succeed and match the original bytes. | FC-201, FR-201, NFR-201, NFR-902 | 🔵 Proposed |
| AC-301 | Preview | A supported photo is in Trips / May | The owner opens and closes its preview | The photo displays and the owner returns to Trips / May | FR-301 | 🔵 Proposed |
| AC-302 | Preview | A ZIP archive is in the current folder | The owner requests a preview | The app explains that preview is unavailable and offers a working download | FR-302, NFR-202 | 🔵 Proposed |
| AC-303 | Preview | Each [supported format](#551-supported-formats) has a valid standard sample within the preview limit and a protected copy | On each NFR-902 combination, open the standard samples, unlock, and open the protected copies | Each image and document displays and each video and audio sample plays using native browser controls. | FR-301, FR-605, NFR-902 | 🔵 Proposed |
| AC-304 | Preview | Test files include an unlisted format, an MP4 with HEVC video, and a listed file whose native preview fails | On each NFR-902 combination, try to preview and download each file, then repeat with unlocked protected copies | The app reports preview unavailability and offers each original as an unchanged download attachment. | FR-302, FR-605, NFR-804, NFR-902 | 🔵 Proposed |
| AC-305 | Preview | Each category has valid samples exactly at its default preview limit and one byte above it | Upload standard and protected copies. On each NFR-902 combination, unlock and request each preview. | All uploads succeed. Files at the limit preview. Larger files show the category and limit with a working download of the unchanged original. | FR-101, FR-301, FR-302, FC-301, FR-605, NFR-201, NFR-902 | 🔵 Proposed |
| AC-306 | Preview | Each category has a previewable file at its default limit | Lower one category’s limit at a time, request all previews again, then restore the default | Only the affected category’s sample loses its preview. The message shows the custom limit. Restoring the default restores the preview. The upload limit stays unchanged throughout. | FC-301, FC-704, FR-302 | 🔵 Proposed |
| AC-307 | Preview | A standard video is playing in a locked or unlocked session | From another device, delete the file or its parent folder in separate trials | Deletion succeeds during playback. On notification the video and audio stop, the preview clears and closes, and the nearest surviving accessible folder opens with the FR-305 deletion message. | FR-301, FR-305, FR-407, FR-408, FR-906 | 🔵 Proposed |
| AC-308 | Preview | A locked session is playing a standard video | From another device, protect the file or its parent folder. Repeat with the viewing page suspended and then resume it. | On notification or refresh, playback stops and the preview clears and closes. The nearest accessible folder opens with the FR-305 protection message and no protected name or path. Dismiss leaves the session locked. Unlock requires the master password before previewing again. | FR-301, FR-305, FR-602, FR-605, FR-906, FR-907 | 🔵 Proposed |
| AC-309 | Preview | An unlocked session has a file open in preview | From another device, add and remove protection, rename the file, then move its parent folder. Close the preview and open the original saved link. | The preview stays open through each change and shows the current name and path. Closing returns to the current parent. The old link shows “404 Not Found”. | FR-301, FR-306, FR-407, FR-503, FR-906 | 🔵 Proposed |
| AC-401 | File and folder management | Trips contains May | The owner tries to move Trips into May | The app rejects the move and leaves both folders unchanged | FR-403 | 🔵 Proposed |
| AC-402 | File and folder management | A standard folder contains nested files and folders | The owner selects Delete and, in separate trials, cancels or dismisses the dialog | The dialog warns that deletion includes all contents and cannot be undone. The folder and all contents remain unchanged. | FR-404 | 🔵 Proposed |
| AC-403 | File and folder management | A standard file and a nested standard folder tree have no protected items | The owner confirms each deletion while a second device checks the folder, reloads, then creates a folder with the deleted folder’s name | The second device sees the folder intact until it disappears entirely. After reload, the deleted items are gone and unrelated items remain. The new folder is empty. The old links no longer work and no restore option is available. | FR-401, FR-404, FR-408 | 🔵 Proposed |
| AC-404 | File and folder management | The session is locked and the target is a protected file, a protected folder, or a standard folder with a protected descendant | For each target the owner selects Delete, tries a wrong password, then cancels the unlock prompt | No confirmation dialog opens. Nothing is deleted, including standard siblings inside the target. | FR-405, FR-605 | 🔵 Proposed |
| AC-405 | File and folder management | The session is locked and a standard folder contains both standard and protected files | The owner selects Delete for the folder, unlocks with the master password, cancels confirmation, then retries and confirms while unlocked | Cancel preserves every item. The retry requires only confirmation and deletes the folder and all its contents. | FR-404, FR-405, FR-408, FR-605 | 🔵 Proposed |
| AC-406 | File and folder management | A deletion confirmation includes a protected item | The session locks before the owner confirms | Nothing is deleted until the owner unlocks again and confirms. | FR-405, FR-606 | 🔵 Proposed |
| AC-407 | File and folder management | A file rename is in progress | The owner tries to move the same file from another tab, browser, or device | The move fails immediately with a conflict message and retry instructions. It never runs automatically. A valid retry succeeds after the rename finishes. | FR-406, FR-407 | 🔵 Proposed |
| AC-408 | File and folder management | A folder move runs longer than the configured timeout | After the first interval, another device tries to rename a nested file and an unrelated file | Automatic renewal keeps the nested file locked. The unrelated rename succeeds. The nested file can be renamed as soon as the operation finishes, fails, or is canceled, subject to protection rules. | FR-406, FR-407, FC-401 | 🔵 Proposed |
| AC-409 | File and folder management | An operation stops renewing its lock under the default timeout and, separately, a custom timeout | Another device submits a conflicting change just before expiry and retries at expiry. The original operation then tries to finish. | The first attempt is blocked. The retry succeeds. The expired operation cannot overwrite the new change. | FR-407, FC-401 | 🔵 Proposed |
| AC-410 | File and folder management | Test the default depth and a custom depth with short names | The owner creates a folder at the limit, uploads a file there, then tries to create another subfolder | The folder and file are accepted. The additional subfolder is rejected with a depth error. | FC-402, FR-401, FR-101 | 🔵 Proposed |
| AC-411 | File and folder management | Test the default path limit and a custom limit with valid multibyte names within the depth limit | The owner creates folders and uploads files with relative paths exactly at the limit and one byte over it | Paths at the limit succeed. Longer paths fail with a path length error. | FC-403, FR-401, FR-101 | 🔵 Proposed |
| AC-412 | File and folder management | A folder contains nested files and folders | The owner tries a move that exceeds the depth limit for a descendant, then a rename and a move that exceed the path limit only for a descendant | Each operation fails with the relevant limit error. All names, locations, and contents remain unchanged. | FC-402, FC-403, FR-402 | 🔵 Proposed |
| AC-413 | File and folder management | An existing folder contains a file | In separate trials, lower the depth or path limit below the existing hierarchy, then browse to the file and download it | The hierarchy remains intact and the original file is accessible. | FC-402, FC-403 | 🔵 Proposed |
| AC-414 | File and folder management | Two unlocked devices can browse a folder containing nested standard and protected items | Confirm deletion on one device and force a failure midway while browsing on the other. Reload both devices and download every file. | The initiating device reports failure. Neither device ever shows a partial deletion. All names, paths, and protection settings remain unchanged, and each download matches the original bytes. | FR-405, FR-408, NFR-201 | 🔵 Proposed |
| AC-415 | File and folder management | A folder deletion dialog is open on one device | From another tab or device, try uploads, folder creation, moves into, out of, and within the tree, renames, protection changes, and deletions. Repeat during confirmed deletion. | Every conflicting action fails immediately with a deletion warning and retry guidance. Nothing is queued. Unrelated items remain editable. | FR-406, FR-409 | 🔵 Proposed |
| AC-416 | File and folder management | A deletion dialog stays open beyond one modification lock interval | Try to upload into a nested folder from another device, then cancel or dismiss the dialog and retry | The renewed lock blocks the first upload. Cancellation or dismissal preserves the tree and allows the retry immediately. | FR-404, FR-407, FR-409, FC-401 | 🔵 Proposed |
| AC-417 | File and folder management | A pending deletion lock expires after renewal stops | Add a file from another device, then try to confirm the original deletion | The addition succeeds. The stale confirmation cannot delete anything. The owner must request deletion again. | FR-407, FR-409, FC-401 | 🔵 Proposed |
| AC-418 | File and folder management | An upload to `Trips/May/photo.jpg` and a download of `Trips/June/video.mp4` overlap | From another device, try renaming `Trips`, `May`, and `June` during both transfers, after the upload completes, and after the download finishes | Initially all three renames are blocked. After the upload, only `May` can be renamed. Once the download ends, `Trips` and `June` can also be renamed. | FR-109, FR-203, FR-204, FR-410 | 🔵 Proposed |
| AC-419 | File and folder management | One device has started editing an item but has not submitted the change | Before the view refreshes, another device finishes a rename, move, or protection change. Submit the original action. Repeat after deletion and creation of a replacement at the old path. | The outdated action fails with refresh and retry guidance or a notice that the original item no longer exists. The newer state and any replacement remain unchanged. | FR-411 | 🔵 Proposed |
| AC-501 | Access control | One device is outside the private network and another is connected but lacks permission for Cloud Drive | Each opens copied links to standard and protected files and folders, then attempts an upload, rename, or move | Access is denied, no private data is disclosed, and the library stays unchanged. | FR-501, FR-502, NFR-501 | 🔵 Proposed |
| AC-502 | Access control | The owner copies a protected folder link from an unlocked laptop to a locked browser session on an authorized phone | On the phone, the owner tries an incorrect password, cancels, then reopens the link and enters the correct password | The first attempt reveals no protected details. Cancel returns to the root. The correct password opens the requested folder. The laptop session is unchanged. | FR-605, NFR-501 | 🔵 Proposed |
| AC-503 | Access control | The owner has direct links to standard and protected folders on an authorized device | The owner opens the standard link while locked and the protected link while unlocked | Each link opens the requested folder without another password prompt. | FR-501, FR-605, NFR-501 | 🔵 Proposed |
| AC-504 | Access control | An authorized device has links to a previewable JPEG, a ZIP archive, and a PDF above its preview limit | Open standard file links while locked and unlocked, then open protected copies while unlocked | The JPEG opens in preview. The ZIP and PDF show the appropriate messages and offer the original downloads. No password prompt appears. Downloads start only when selected. | FR-502, FR-301, FR-302, FC-301, NFR-501 | 🔵 Proposed |
| AC-505 | Access control | An authorized device has a locked session | In separate trials, open a protected JPEG link and a protected ZIP link. Enter an incorrect password, then the correct one. | Until unlock, only “Locked File” and the password prompt appear. After unlock, the JPEG opens in preview and the ZIP offers a download. Neither link starts a download automatically. | FR-502, FR-605, NFR-501 | 🔵 Proposed |
| AC-506 | Access control | The owner has saved links to standard and protected files and folders | Rename or move each item, then open its old and current links in locked and unlocked sessions on an authorized device | Each old link shows “404 Not Found” without a redirect, password prompt, or item details. Current links follow the normal access and preview rules. | FR-402, FR-502, FR-503, FR-605, NFR-501 | 🔵 Proposed |
| AC-507 | Access control | The owner has saved links to a folder, a nested subfolder, and a file inside it | Rename or move the parent folder, then recreate the original path with new items and open the saved links | All three saved links still show “404 Not Found”. None opens a replacement item. | FR-402, FR-503 | 🔵 Proposed |
| AC-508 | Access control | An unlocked session shows a standard folder, a standard file inside it, a protected folder, and a protected file | Open each item and compare its address bar link with the copied link. Protect the standard file, then open the link saved before protection. Lock the session and check the menus of the protected items. | Both links open the same item. No link contains a file name, folder name, or path. The earlier link still opens the newly protected file while unlocked. While locked, protected items offer no copy option. | FR-504, NFR-501 | 🔵 Proposed |
| AC-601 | Encryption | The owner selects protection for one of two photos before upload | They upload both, lock protected items, try to preview and download both photos, and enter a wrong password when prompted | The standard photo remains accessible. The protected photo appears as “Locked File” without its name or thumbnail. Both preview and download are blocked. | FR-601, FR-605 | 🔵 Proposed |
| AC-602 | Encryption | An existing folder contains nested files | The owner protects it, creates a subfolder, uploads a file there, and moves another folder into it | A warning precedes conversion. All existing, new, and moved descendants are protected. | FR-601, FR-602 | 🔵 Proposed |
| AC-603 | Encryption | A file and a nested folder inherit protection | The owner tries to remove it in place, then moves both to the root | Removal is blocked. Both items and all descendants remain protected after the move. | FR-603, FR-604 | 🔵 Proposed |
| AC-604 | Encryption | A protected file at the root is unlocked | The owner tries removal with a wrong password, cancels after a correct password, then repeats and confirms | Only the final attempt makes the file standard. Its bytes are unchanged. | FR-604, NFR-201 | 🔵 Proposed |
| AC-605 | Encryption | A protected PDF and a protected photo are in different folders | On each device the owner unlocks once, previews both files, and downloads them | One unlock per session allows local previews and unchanged downloads on each supported platform. Touch controls on iPhone and iPad work without horizontal scrolling. | FR-605, FR-201, FR-301, NFR-901 | 🔵 Proposed |
| AC-606 | Encryption | Multiple protected items are unlocked and a protected preview is open | In separate trials, the owner clicks Lock once, stays idle for five minutes, or closes the browser and reopens it after the grace period | All protected items lock. The preview closes and protected names disappear. New previews and downloads require another unlock. No readable preview or thumbnail remains in browser storage. | FR-605, FR-606, FC-606, NFR-602 | 🔵 Proposed |
| AC-607 | Encryption | The owner forgot the master password | On a new authorized device the owner tries an invalid recovery key, then resets the password with the current key | The invalid key fails. The reset issues a new key, invalidates the previous key, and allows a byte-identical download using the new password. | FR-607, FR-609, NFR-201 | 🔵 Proposed |
| AC-608 | Encryption | A new protected folder and document have distinctive test names and contents | The owner uploads, previews, and downloads the document while inspecting service requests, stored data, and logs | Inspection finds no readable protected names, contents, previews, thumbnails, passwords, recovery keys, or usable decryption keys. | NFR-601, NFR-602 | 🔵 Proposed |
| AC-609 | Encryption | A protected upload or folder conversion is underway | Encryption fails midway | The app reports failure, preserves existing originals, sends no standard upload, and shows no false success or folder protection status. | NFR-603 | 🔵 Proposed |
| AC-610 | Encryption | A protected folder at the root contains a file and a subfolder | The owner removes protection from the parent, then adds a file and a folder to both the parent and the existing subfolder using the defaults | The parent becomes standard. Its existing file and subfolder stay protected. New items are standard in the parent and protected in the existing subfolder. | FR-602, FR-604 | 🔵 Proposed |
| AC-611 | Encryption | A locked folder contains files and subfolders | The owner opens “Locked Folder” and enters an incorrect master password, then the correct one | The app prompts for the password. The folder’s actual name, thumbnails, and contents stay hidden until the correct password opens the folder. | FR-605 | 🔵 Proposed |
| AC-612 | Encryption | The owner starts sessions in two laptop browsers, on a phone, and on another computer | The owner unlocks one laptop browser, then unlocks the phone and locks the laptop browser | Initially all sessions are locked. The first unlock affects only the selected browser. The phone stays unlocked when the laptop locks. The other sessions stay locked throughout. | FR-605, FR-606 | 🔵 Proposed |
| AC-613 | Encryption | The owner has two Cloud Drive tabs open | In separate trials, complete setup, a password change, a reset, and key regeneration | Only the initiating tab shows the new key and both warnings. After a password change or reset, all sessions remain locked while the dialog is visible. | FR-607, FR-614 | 🔵 Proposed |
| AC-614 | Encryption | The status is “Not set” | The owner uploads a standard file, then separately tries each first-use action in FR-608 and cancels setup | The standard upload succeeds. Each protected action waits for setup. Cancellation leaves the status and library unchanged. | FR-608 | 🔵 Proposed |
| AC-615 | Encryption | The owner starts setup for a protected upload | They try mismatched entries and a weak password, then enter a valid password twice and complete setup | Each rejection explains the error and leaves the upload pending. After setup, the upload can proceed. The status remains “Set” after locking. | FR-608, FR-609 | 🔵 Proposed |
| AC-616 | Encryption | The session is unlocked and protected files exist | The owner tries changing the password without a recovery key, then with the current key and mismatched passwords, then with the same key and matching valid entries | Both failures leave the password and key unchanged. Success replaces the key and automatically locks the session. The old password fails and the new password unlocks byte-identical downloads. | FR-607, FR-609, FR-614, NFR-201 | 🔵 Proposed |
| AC-617 | Encryption | The session is unlocked and the owner requests a new recovery key without supplying the old key | The owner tries an incorrect master password, then the current one | The first attempt changes nothing. The second displays a new key with the warning. The unchanged password still unlocks existing protected files. | FR-607, FR-610 | 🔵 Proposed |
| AC-618 | Encryption | The owner has saved both the previous and replacement keys after a password change, reset, or key regeneration | For each case, the owner attempts a password reset with the previous key, then the replacement | The previous key fails. The replacement allows the reset. | FR-607, FR-609, FR-610 | 🔵 Proposed |
| AC-619 | Encryption | The owner has just regenerated the recovery key | They immediately request another key and enter the current master password again | The second request succeeds without a waiting period. Only the newest key can reset the password. | FR-607, FR-610 | 🔵 Proposed |
| AC-620 | Encryption | A standard folder contains a protected file and a protected subfolder | The owner locks the session and inspects both entries and their details | Only “Locked File” and “Locked Folder” appear. Neither entry reveals a name, size, timestamp, thumbnail, or other metadata. | FR-605 | 🔵 Proposed |
| AC-621 | Encryption | The session is locked or locks before confirmation | The owner tries to rename or move a protected file, a protected folder, or a standard folder containing a protected item | Nothing changes until the owner unlocks. After unlocking, valid renames and moves succeed and protected items stay protected. | FR-402, FR-603, FR-611 | 🔵 Proposed |
| AC-622 | Encryption | Setup, change, and reset each have valid prerequisites | In each flow, submit matching, unlisted passwords of 14, 15, 128, and 129 code points, then mismatched entries | Only the matching 15 and 128 cases pass. Rejections explain the reason without echoing the password or changing credentials. | FC-601, FC-604, FR-609 | 🔵 Proposed |
| AC-623 | Encryption | Valid passphrases include lowercase-only text, emoji, accented letters, and leading and trailing spaces | Paste or autofill the entries, then unlock with equivalent Unicode spellings and separately with changed case or removed spaces | Equivalent spellings unlock. Changed case or removed spaces fail. No character mix is required. | FC-601, FC-602 | 🔵 Proposed |
| AC-624 | Encryption | The local list contains a length-valid example from each blocked category | During setup, change, and reset, submit each example and an otherwise valid passphrase containing one example | Each complete match fails with an explanation. The longer unlisted passphrase passes. Rejections preserve existing credentials. | FC-603, FC-604 | 🔵 Proposed |
| AC-625 | Encryption | A valid master password has been set | Advance the test clock by a year and unlock with the same password | Protected items unlock without a forced password change. | FC-605 | 🔵 Proposed |
| AC-626 | Encryption | Test passwords are unique and identifiable | Inspect requests, logs, and analytics during accepted and rejected entries in all three flows | Screening runs locally with no remote lookup. No password appears in requests, logs, or analytics. | NFR-601, NFR-604 | 🔵 Proposed |
| AC-627 | Encryption | A laptop and phone have unlocked sessions with protected previews open | In separate trials the owner changes or resets the master password on the laptop, then unlocks only the phone with the new password | Both sessions lock automatically, close protected previews, and hide protected names. Unlocking the phone leaves the laptop locked. | FR-605, FR-609, FR-614 | 🔵 Proposed |
| AC-628 | Encryption | Two Cloud Drive tabs share a browser profile on one device | Unlock in the first tab, browse in the second after four minutes, then leave both idle for five minutes. Unlock again and select Lock in the second tab. | Both tabs unlock together, stay unlocked past the original deadline, and lock together five minutes after the last activity. Manual locking in either tab locks both immediately. | FR-605, FR-606 | 🔵 Proposed |
| AC-629 | Encryption | The owner has started adding or removing protection on a file or folder | In separate trials, select Lock or leave the session idle for five minutes during the change | All tabs lock and hide protected details. The change finishes without another prompt. The session stays locked. After unlocking, the owner sees the requested protection status. | FR-601, FR-604, FR-605, FR-606, FR-615 | 🔵 Proposed |
| AC-630 | Encryption | An authorized rename, move, or confirmed deletion of a protected item is underway | Lock the session during each operation and try to rename another protected item | The original operation finishes without another prompt. The second change requires unlocking. | FR-402, FR-405, FR-611, FR-615 | 🔵 Proposed |
| AC-631 | Encryption | Two tabs share an unlocked session | Leave both tabs idle, first with the default warning interval and then with a custom interval | Both tabs show the countdown after 4 minutes 40 seconds by default or when the configured interval remains. With no response, both lock after five minutes of inactivity in either trial. | FR-606, FR-616 | 🔵 Proposed |
| AC-632 | Encryption | Two tabs show the inactivity warning | Select “Stay Unlocked” in one tab before expiry. When the warning next appears, select “Lock Now” in the other tab. | The first choice dismisses both warnings and starts a fresh five-minute timer without a password prompt. The second immediately locks both tabs. | FR-606, FR-616 | 🔵 Proposed |
| AC-633 | Encryption | A new recovery key is visible | In one trial, copy the key and select “I have saved my recovery key”. In another, select ✕ without copying. Reload after each trial. | Copy places the exact key on the clipboard. Both choices close the dialog without further confirmation. The operation stays complete and the key cannot be viewed again. | FR-607, FR-617, FR-618 | 🔵 Proposed |
| AC-634 | Encryption | The owner has copied a new recovery key | Let the countdown expire without acknowledgment, first with the default timeout and then with a custom timeout. Use the copied key to reset the password. | The countdown starts at 02:00 by default or the configured duration. The dialog closes at zero. The copied key still works. | FR-609, FR-617, FR-618 | 🔵 Proposed |
| AC-635 | Encryption | A regenerated key is visible in an unlocked session | Select Lock in another tab of the session before the countdown ends, then unlock again | The dialog closes immediately. Unlocking does not reveal the key again. | FR-606, FR-607, FR-618 | 🔵 Proposed |
| AC-636 | Encryption | The master password is set and the session is locked | Protect an existing standard file and a standard folder containing both standard and protected items | Both changes succeed without a password prompt. The session stays locked and shows “Locked File” and “Locked Folder” without revealing protected details. After unlocking, the owner can verify that every descendant is protected. | FR-601, FR-602, FR-605 | 🔵 Proposed |
| AC-637 | Encryption | A protected upload, download, or file or folder change is underway | For each operation, change or reset the master password from the same device and, in a separate trial, from another device | All sessions lock and hide protected details. The original operation finishes without interruption or another password prompt. A new protected download still requires unlocking with the new password. | FR-107, FR-202, FR-605, FR-614, FR-615 | 🔵 Proposed |
| AC-638 | Encryption | Two unlocked devices show a standard folder with nested standard and protected items | Add protection on one device while checking the folder on the other. Force a failure midway, reload both devices, then retry successfully. | Neither device sees a partial change. After failure, the owner sees an error and each item retains its original protection setting. On success, the folder and all descendants become protected together. | FR-602, FR-620, NFR-603 | 🔵 Proposed |
| AC-639 | Encryption | Two unlocked devices show a protected folder at the root with nested contents | Confirm removal of folder protection on one device while checking the folder on the other. Force a failure midway, reload both devices, then retry successfully. | Both devices show the folder and all descendants as protected until removal succeeds. The failure is reported. On success, only the selected folder becomes standard. | FR-604, FR-620, NFR-603 | 🔵 Proposed |
| AC-640 | Encryption | An unlocked session is playing a video or audio clip longer than five minutes or displaying a PDF | Leave all tabs idle through the warning and timeout. Repeat for standard and protected copies of each file. | The session locks five minutes after the last interaction. Protected playback stops and protected previews close. Standard playback continues and standard previews stay open. | FR-301, FR-605, FR-606, FR-616 | 🔵 Proposed |
| AC-641 | Encryption | Two tabs share an unlocked session | After four idle minutes, use Play, Pause, video seeking, manual volume adjustment, or PDF scrolling in one tab. Test each action separately. | Both tabs stay unlocked past the original deadline and lock five minutes after the action if there is no further interaction. | FR-301, FR-606 | 🔵 Proposed |
| AC-642 | Encryption | One Cloud Drive tab is open | Open a second tab while locked. Unlock, open a third tab, and close the first two. After four idle minutes, refresh the only remaining tab, let it return within the grace period, and switch to an unrelated tab. | The second tab initially opens locked and the third opens unlocked. The remaining tab stays unlocked through the refresh and locks five minutes after the last Cloud Drive interaction. | FR-605, FR-606, FC-606 | 🔵 Proposed |
| AC-643 | Encryption | Two browser profiles are unlocked on the same device | Close the last Cloud Drive tab in one profile, leave the browser open, and reopen Cloud Drive in that profile after the grace period. | Standard items remain available. Protected items are hidden and require the master password to unlock. The other profile stays unlocked. | FR-605, FR-606, FC-606 | 🔵 Proposed |
| AC-644 | Encryption | An unlocked session has a protected video playing, a standard photo loaded, and a protected upload in progress across three tabs | Disconnect the device, then reconnect before the resume deadline with the upload page still open and the master password unchanged. | On confirmed loss, all tabs lock immediately, the video stops and closes, and the photo stays open. On reconnect, the views refresh and the upload resumes with protected details hidden. Unlocking still requires the current password. | FR-104, FR-107, FR-605, FR-621, FR-907, FC-101 | 🔵 Proposed |
| AC-645 | Encryption | A previously unlocked device has locked after losing connectivity | Change or reset the master password on another device, then reconnect the first device and try both passwords. | The first device refreshes and stays locked. The old password fails and only the new password unlocks protected items. | FR-614, FR-621, FR-907 | 🔵 Proposed |
| AC-646 | Encryption | An unlocked session has been idle for four minutes | Interrupt only live updates while Cloud Drive remains reachable. Restore updates before the inactivity deadline. | Updates reconnect automatically. The session stays unlocked until the original five-minute deadline and then locks without further interaction. | FR-606, FR-621 | 🔵 Proposed |
| AC-647 | Encryption | The owner has copied a recovery key and left its dialog open | Regenerate the key from another tab and, in a separate trial, another device. Dismiss the notification in the original tab. | On notification the old dialog closes immediately. The warning contains neither key. Dismissal leaves the dialog closed. Only the requesting tab shows the new key. The clipboard and all session lock states remain unchanged. | FR-607, FR-610, FR-617, FR-618, FR-622 | 🔵 Proposed |
| AC-648 | Encryption | A recovery key dialog is open on one device | On another device, change or reset the master password using the displayed key. Test both flows. | All sessions lock. The original tab replaces the old dialog with the FR-622 notification. Only the initiating tab shows the new key after locking. | FR-607, FR-614, FR-618, FR-622 | 🔵 Proposed |
| AC-649 | Encryption | A tab displaying a recovery key is suspended or disconnected | Replace the key on another device, then resume or reconnect the original tab before the original countdown expires. | The invalidated key never reappears or becomes available to copy. The replacement key remains confined to the initiating tab. | FR-607, FR-622, FR-907 | 🔵 Proposed |
| AC-650 | Encryption | A standard folder contains one large file, several small files, and a protected file | Request protection and cancel at the first prompt. Request it again, confirm, and lock the session during the conversion. | The prompt shows the count and total size of the standard files and warns that the page must stay open. Canceling changes nothing. After confirmation, the percentage follows data size and the file count advances. Progress continues without names or paths while locked. The folder appears protected only on completion. | FR-623, FR-624, FR-627, FR-615 | 🔵 Proposed |
| AC-651 | Encryption | A conversion is active or interrupted within its resume window | From another locked device, dismiss the cancellation prompt, then retry and confirm. In a separate trial, confirm an old prompt after the conversion finishes and another starts. | Dismissal preserves the conversion. Confirmation leaves every item standard and unchanged, releases all restrictions immediately, and prevents resumption. Partial encrypted copies are later removed under FC-102. The old prompt reports that its conversion finished and does not affect the new one. | FR-625, FR-627, FR-628, FC-102 | 🔵 Proposed |
| AC-652 | Encryption | A folder conversion has completed several files when the connection drops and the session locks | The connection returns before the resume deadline with the page still open. Repeat with automatic recovery failing and retry manually. | The conversion resumes without unlocking or repeating completed files. On success, all items are protected and each download matches its original bytes after unlocking. | FR-626, FR-627, FC-101, NFR-201 | 🔵 Proposed |
| AC-653 | Encryption | A folder conversion is partly complete | In separate trials, reload the page, close it, or stay disconnected through the resume deadline | The conversion cannot resume. All items stay standard and unchanged. Restrictions end no later than the resume deadline. Partial encrypted copies are eventually removed. | FR-626, FR-627, FR-628, FC-101, FC-102 | 🔵 Proposed |
| AC-654 | Encryption | An unlocked session shows a standard folder and a protected destination folder | Move the standard folder into the protected folder while watching both locations from another device. Force a failure midway, then retry successfully. | The folder stays readable in its original location until the move succeeds. After failure, nothing has changed. On success, it appears only in the destination with all contents protected. | FR-602, FR-623, FR-627, FR-620 | 🔵 Proposed |
| AC-655 | Encryption | A conversion is disconnected for longer than the FC-401 timeout but is still resumable | From another device, try to change or download an affected file, rename a parent folder, upload into the folder, preview an affected file, and rename an unrelated file. For a move, also try to claim the reserved destination name. | The preview and unrelated rename succeed. Every other action fails with an explanation and changes nothing. The conversion can still resume. | FR-407, FR-628, FC-401 | 🔵 Proposed |
| AC-656 | Encryption | An upload is active in one trial and a conversion in another | From another tab and another device, try to start an upload and a conversion. Retry after the original operation ends. | Each first attempt is blocked with an explanation and an offer to cancel the original operation. Nothing is queued. Each retry can start immediately. | FR-105, FR-111, FR-625 | 🔵 Proposed |
| AC-657 | Encryption | A folder contains a protected file whose name is known to the tester | While locked, try to create a standard folder with that name and inspect the service response. Separately, use only a copy of the stored library data to try to read or confirm the name. | The conflict shows only the FC-713 message. The response reveals nothing else about the conflicting item. The copied data neither reveals the name nor confirms the guess. | FC-707, FC-713, NFR-605 | 🔵 Proposed |
| AC-658 | Encryption | One unlocked tab is open, with the default grace period in one trial and a custom one in another | Close the tab and reopen Cloud Drive just before the grace period ends. Repeat, reopening just after it ends. Then unlock, close the tab shortly before the inactivity deadline, and reopen after the deadline but within the grace period. Finally, unlock, select Lock, and refresh. | Only the first reopening stays unlocked, with its inactivity deadline unchanged. Every other case requires the master password. | FR-606, FC-606 | 🔵 Proposed |
| AC-659 | Encryption | The master password is set, the session is locked, and a standard file and a protected folder share a parent folder | Try to move the file into the protected folder and cancel the unlock prompt. Retry and unlock with the master password. In a separate trial, protect the file in place while locked. | Canceling leaves the file standard and in its original location. After unlocking, the owner can see the destination’s name and complete the move, and the file becomes protected. Protecting the file in place succeeds without a password prompt and the session stays locked. | FR-402, FR-601, FR-602, FR-611 | 🔵 Proposed |
| AC-660 | Encryption | A large protected file at the root is unlocked | Request removal, enter the master password, and confirm. Lock the session and drop the connection midway, then reconnect before the resume deadline. | One prompt shows the file size and warns that the page must stay open. The conversion resumes without another password prompt. Until it succeeds, progress omits the name and path, and the file appears as “Locked File”. On success, the file becomes standard, its download matches the original bytes, and the session stays locked. | FR-604, FR-615, FR-629, FC-101, NFR-201 | 🔵 Proposed |
| AC-661 | Encryption | Protection removal from a file is partly complete | In separate trials, cancel from another device, force a failure, close the page, or stay disconnected through the resume deadline. During the removal, try to start an upload and rename the file from another device. | The upload and rename are blocked with an explanation. In every trial the file stays protected and unchanged and no readable copy can be opened. Removal of partial readable copies starts when the conversion ends. | FR-111, FR-628, FR-629, NFR-601, NFR-603 | 🔵 Proposed |
| AC-701 | File properties and naming | Otherwise valid files have distinct names, including multibyte characters | The owner uploads files with empty, minimum-length, maximum-length, and one-byte-over-limit names | Only the minimum and maximum cases succeed. Rejections identify the length violation. | FR-101, FC-701, FC-702 | 🔵 Proposed |
| AC-702 | File properties and naming | The drive uses the V1 default in one trial and a different configured limit in another | In each trial, the owner uploads three distinctly named files, one empty, one at the active limit, and one byte over the limit | The first two download unchanged. The last is rejected with a size error. | FR-101, FC-703, FC-704, NFR-201 | 🔵 Proposed |
| AC-703 | File properties and naming | A folder is empty | The owner uploads a ZIP archive, a dotfile, and an extensionless file | All three appear and can be downloaded unchanged. | FR-101, FC-705, FC-708, FC-709 | 🔵 Proposed |
| AC-704 | File properties and naming | Test filenames cover each prohibited character, control characters, whitespace-only names, trailing spaces or periods, and reserved names with and without extensions | The owner attempts each upload, then uploads `.env` and `COM10.txt` to the empty folder | Each prohibited name triggers a filename error and leaves the folder unchanged. Both valid files upload successfully. | FR-101, FC-706, FC-708 | 🔵 Proposed |
| AC-705 | File properties and naming | Folder A contains a file and folder B is empty | The owner uploads different content under the same name to A and then B | A reports a conflict and preserves the original. B accepts the upload. | FR-101, FC-707, NFR-101 | 🔵 Proposed |
| AC-706 | File properties and naming | A folder contains `Café.pdf` with é encoded as U+00E9 | The owner separately tries to upload `CAFÉ.PDF` and a copy of `Café.pdf` with é encoded as U+0065 U+0301 | Both uploads report a conflict. The existing file and its name remain unchanged. | FC-707, NFR-101 | 🔵 Proposed |
| AC-707 | File properties and naming | The owner creates a folder named `旅行🌏` | They upload `照片📷.jpg`, reload the folder, and download the file | Both names display unchanged and the download preserves the filename. | FC-710, FC-711, FC-712 | 🔵 Proposed |
| AC-708 | File properties and naming | A folder contains a file named `Notes` and a subfolder named `Trips` | The owner tries to create a folder named `NUL`, rename the file to `bad?.txt`, rename the subfolder to `notes`, and move another folder named `TRIPS` into the same parent | Each operation reports a naming error. All items retain their original names and locations. | FC-706, FC-707, FC-711, FC-712 | 🔵 Proposed |
| AC-709 | File properties and naming | A standard folder contains visible and protected files and folders | While locked, try to create a folder, rename an item, and move an item into the folder using names taken by visible and hidden items. Repeat after unlocking. | Every conflict shows only the FC-713 message. All names and locations remain unchanged. | FC-707, FC-711, FC-712, FC-713, FR-605 | 🔵 Proposed |
| AC-801 | File safety | The owner uploads a script, an HTML file, and a ZIP archive | They request a preview and download each file | Each downloads unchanged as an attachment. No script runs, no archive is extracted, and no file is marked malware-free. | FC-705, NFR-801, NFR-802, NFR-804 | 🔵 Proposed |
| AC-802 | File safety | An HTML file has a JPEG extension and a client-declared JPEG content type | The owner requests a preview | The app declines the preview and offers the original as an attachment. | FR-302, NFR-804, NFR-805 | 🔵 Proposed |
| AC-803 | File safety | A test PDF contains embedded actions | The owner requests a preview | The app isolates the preview or offers download only. No embedded action runs, no other file or session data is exposed, and the library stays unchanged. | NFR-802, NFR-803, NFR-804 | 🔵 Proposed |
| AC-901 | User experience | The owner opens the drive in each combination in NFR-902, using portrait mode on iPhone and iPad | They create a folder, upload a JPEG, preview it, and download it | The workflow succeeds without horizontal page scrolling. Every step works by touch on iPhone and iPad. | NFR-901, FR-101, FR-201, FR-301, FR-401 | 🔵 Proposed |
| AC-902 | User experience | A V1 release candidate is ready | Review the recorded results for each browser and platform in NFR-902 | The recorded versions match NFR-902 at release time. All six combinations have passing results for every applicable in-scope feature test. | NFR-902 | 🔵 Proposed |
| AC-903 | User experience | A folder contains standard folders `Trips` and `books`, standard files `Photo10.jpg` and `Photo2.jpg`, and protected folders and files | The owner opens the folder while locked and reloads it | Both times the list shows `books`, `Trips`, all “Locked Folder” entries, `Photo2.jpg`, `Photo10.jpg`, then all “Locked File” entries. | FR-901, FR-605 | 🔵 Proposed |
| AC-904 | User experience | Standard and protected items share a folder | The owner unlocks the session, then locks it again | Unlocked items join their respective alphabetical groups and retain a protection indicator. Locking restores the original groups and hides protected details. | FR-901, FR-601, FR-605 | 🔵 Proposed |
| AC-905 | User experience | A listing includes an empty folder, a folder with nested files, a protected folder, and a standard file | View the listing while locked, then unlock | No folder shows a size. The standard folders show their names. “Locked Folder” changes to the protected folder’s name with a protection indicator. The file shows its name and size throughout. | FR-904, FR-601, FR-605 | 🔵 Proposed |
| AC-906 | User experience | Multiple tabs and devices show the source and destination folders in locked and unlocked sessions | On one device, create a folder, upload a file, rename it, move it, protect it, and delete it. Check each step on every connected page. | Listings and paths update without manual reload. Locked sessions hide protected details. An unrelated transfer continues, scroll position and unrelated draft input are preserved, and idle sessions lock on schedule. | FR-906, FR-605, FR-606 | 🔵 Proposed |
| AC-907 | User experience | One page is disconnected and another suspended | On a third device, move a file, delete another, and protect a folder. Reconnect the first page and resume the second. | Both pages automatically show the current listings and protection status under their own session rules, with no duplicate or stale entries. | FR-907, FR-605 | 🔵 Proposed |

## 8. Open Questions

None.
