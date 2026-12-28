# Requirements

Status: **draft for owner review**, 2026-12-28. Keywords MUST, SHOULD and MAY follow [`doc/INITIAL_REQS.md`](../../doc/INITIAL_REQS.md) §1.2.
Origin: **S** = stated by the owner, **D** = derived from a stated requirement, **P** = proposed here.
These apply to the new packages and the vault. The `esync` CLI keeps its own specification.

## 1. Library

| ID | Requirement | Origin |
|---|---|---|
| LIB-01 | Another Go program MUST be able to import the packages with `go get`. | S |
| LIB-02 | A library call MUST NOT exit the process, install signal handlers, or write to stdout or stderr. | D |
| LIB-03 | Cancelling the caller's context MUST stop the operation and release its sockets and goroutines. | D |
| LIB-04 | Several operations MUST be able to run in one process without sharing logs, counters or fatal-error handling. | D |
| LIB-05 | Failures MUST be returned as errors that expose the existing `E<NNNN>` code. | D |
| LIB-06 | The CLI MUST use the public `transfer` API and keep its flags, output, exit codes and wire protocol. | S |
| LIB-07 | The library module MUST NOT depend on Wails, a database or cgo. | P |
| LIB-08 | Releases MUST carry semantic version tags. The API stays at v0 until the vault has used it. | P |

## 2. Vault functions

| ID | Requirement | Origin |
|---|---|---|
| VLT-01 | A user MUST be able to create, edit, search, delete and restore entries (title, username, password, URL, notes, custom fields, optional one-time code setup). | D |
| VLT-02 | The app MUST generate passwords. | P |
| VLT-03 | A user MUST be able to create a shared vault, invite a person and remove a person or device. | S |
| VLT-04 | An entry MUST be movable from a personal vault to a shared vault. | S |
| VLT-05 | Members MUST have one of three roles: administrator, editor, or reader. | P |
| VLT-06 | After a removal, the app MUST list the entries the removed member could read, and state which of them also need a new one-time code setup. | D |
| VLT-07 | Earlier values of a password MUST remain recoverable. | P |
| VLT-08 | The app MUST import a CSV export and create an encrypted backup. | P |
| VLT-09 | The app MUST produce a recovery kit and MUST prove that it works by a restore test. | P |
| VLT-10 | An entry MAY hold the setup key of a time-based one-time code (TOTP, RFC 6238 [R1]). The app MUST then show the current code and its remaining time, and copy the code in one action. | S |
| VLT-11 | After a password is copied, the app MUST offer the one-time code of the same entry as the next copy action. | P |
| VLT-12 | The app MUST accept a setup key as text or as an `otpauth://` link on all systems, and by camera on iPhone and iPad. It MUST refuse an invalid key and show a live code before saving. | P |
| VLT-13 | One app MUST be able to hold several separate groups, for example Home and Office. A user MUST be able to create, name and join a group. | S |
| VLT-14 | The app MUST list the entries of all groups together, of one group or of one vault. With more than one group, every entry MUST show its group. | P |
| VLT-15 | An entry MUST NOT be moved between groups. It MAY be copied, after a warning that names the receiving group and the people who can read it. | S |
| VLT-16 | After a member leaves a group or is removed from it, the app MUST delete that group's data from the member's devices when they learn of it. Other groups on the device MUST NOT be affected. | P |
| VLT-17 | Each group MUST have its own encrypted backup file, opened with the recovery kit of that group. | S |
| VLT-18 | Each group MUST open and lock on its own. Entries of a locked group MUST NOT be listed or searched, and the app MUST show that the group is locked. The app MUST be able to lock all groups in one action. | D |
| VLT-19 | A member who does not administer a group MUST be able to back up their personal vault and open the backup with a recovery kit of their own. The recovery kit of the group MUST NOT open the personal vaults of other members. | D |

## 3. Sync

| ID | Requirement | Origin |
|---|---|---|
| SYN-01 | All enrolled devices of a vault MUST converge on the same records, whichever devices meet and in whatever order. | S |
| SYN-02 | Every device MUST be fully usable offline. | D |
| SYN-03 | Concurrent edits MUST NOT discard a value without showing it to the user. | D |
| SYN-04 | Every record MUST carry a UTC timestamp, later than those of the records it replaces. Independent edits MUST be ordered by timestamp, with the device identifier as tie-break, so that all devices show the same current value. | S |
| SYN-05 | Interrupted sync MUST resume without loss or duplication. | D |
| SYN-06 | A device MUST detect an altered record and a gap in any author's sequence. Withheld newest records cannot be detected by this means; SYN-07 makes them visible as an old sync time. | D |
| SYN-07 | The app MUST show, for each device, when it last synced. | P |
| SYN-08 | A device MUST be able to exchange records of a group while that group is locked. | P |
| SYN-09 | A device MUST pass on records written by other members' devices, so that two devices need not meet directly. | S |
| SYN-10 | A device MUST join by pairing with one authorised device. Every other member device MUST then accept it without a new code. | D |
| SYN-11 | No single device may be required for ordinary edits and sync. Only membership changes MAY depend on the administering device. | D |
| SYN-12 | A device that has been away for a long time MUST NOT block history cleanup indefinitely, and its own unsent edits MUST survive its return. | D |
| SYN-13 | Devices MUST compare clocks at every sync and warn when one differs by more than 2 minutes. The limit MUST be 30 seconds on a device that shows one-time codes (proposed). | S |
| SYN-14 | A wrong clock MUST NOT make an edit replace one that was made with knowledge of it, or remove a competing value. | D |

### Connections

| ID | Requirement | Origin |
|---|---|---|
| NET-01 | A device MUST be identified by its public key on every network. An address MUST NOT be treated as identity. | S |
| NET-02 | Enrolled devices on different networks MUST be able to sync when no direct path exists, through a relay. | S |
| NET-03 | The relay MUST forward packets without being able to read or alter their content undetected. | S |
| NET-04 | Devices SHOULD open a direct connection when their networks allow it, by hole punching and router port mapping. | S |
| NET-05 | Loss of a path MUST lead to a retry on another path, and sync MUST resume. | D |
| NET-06 | A device MUST discard packets from relay addresses that do not belong to its group or to an open invitation, because a public relay accepts any client. | D |
| NET-07 | The address of the relay list MUST be configurable, and local sync MUST work without a relay. | P |
| NET-08 | The relay address of a device MUST differ from its device identifier and change when the group key changes. | P |
| NET-09 | A new device MUST be able to join from any network, through the relay when there is no local path. | S |
| NET-10 | The inviting device MUST listen at the temporary relay address only until the code is used or expires. | D |
| NET-11 | A device MUST use a different relay address in each group. The relay setting MUST be separate for each group. | P |
| NET-12 | Relays MUST by default be chosen from Tailscale's public list, <https://controlplane.tailscale.com/derpmap/default>. The app MUST contain a copy, refresh it at most once a day, and keep the last valid copy when a refresh fails. | S |
| NET-13 | All devices of a group MUST find each other when a relay region is unreachable or leaves the list. | D |
| NET-14 | The app MUST identify itself to the relay by its app name, limit its own traffic, and wait longer after each refusal. Automated load tests MUST NOT use the public relays. | D |

## 4. Security

| ID | Requirement | Origin |
|---|---|---|
| SEC-V01 | Every key exchange and key wrap MUST be hybrid X25519 + ML-KEM-768. A peer offering only classical exchange MUST be refused. | S |
| SEC-V02 | Device identities and records MUST be signed with ML-DSA-65. | S |
| SEC-V03 | Stored entries, including titles and URLs, MUST be encrypted with AES-256-GCM or stronger. | S |
| SEC-V04 | The algorithm set MUST be identified by a version in every record and session, so it can be replaced. | D |
| SEC-V05 | Each group MUST have its own master password on each device, processed with Argon2id. It MUST open that group only. Parameters are chosen per device and stored with the wrapped key. Unlocking by face or fingerprint MUST be switched on for each group separately. | S |
| SEC-V06 | Enrolment MUST use a single-use code that expires, offered as a QR code and as text in the existing pairing-code format, and MUST be confirmed on the inviting device. | S |
| SEC-V07 | Removing a member MUST replace the vault key, and removing a device from the group MUST also replace the group key. A device that has learned of the removal MUST NOT write under the old key. Offline devices may still do so until they sync, and the removed member could read those records if they obtained them. | D |
| SEC-V08 | All groups MUST lock after inactivity, on system sleep and on request. | P |
| SEC-V09 | Secrets, including one-time codes and their setup keys, MUST NOT appear in logs, crash reports or window titles. | D |
| SEC-V10 | The interface MUST receive a password only when the user reveals that entry. Copying MUST be done outside the web view. One-time codes MUST be computed in the Go core, and a saved setup key MUST NOT be sent to the interface. | P |
| SEC-V11 | The app MUST clear a copied password or one-time code after a set time, and exclude it from clipboard history and cross-device clipboard where the system allows. | P |
| SEC-V12 | Production builds MUST load no remote content, apply a strict content security policy and disable web view inspection. | P |
| SEC-V13 | An independent security review MUST precede use with real passwords. | P |
| SEC-V14 | Each device MUST hold its own key pairs and the shared 256-bit group key. Sessions and entry decryption MUST require both. | S |
| SEC-V15 | The group key MUST NOT appear in a code or on screen. The part used for sessions and the part used for entries MUST be derived separately, and the second MUST be unavailable while the group is locked. | D |
| SEC-V16 | Adding a person, removing a person or device, and handing over administration MUST be signed with the group signing key. Its private part MUST exist only on the administering device. | S |
| SEC-V17 | When a device joins through the relay, both devices MUST show a matching number derived from both device keys, and the administrator MUST confirm it before approval. | D |
| SEC-V18 | Groups MUST NOT share device key pairs, group keys, group signing keys, vault keys or recovery kits. A session MUST carry records of one group only. | D |
| SEC-V19 | The recovery key MUST exist only in the printed recovery kit once the kit has been checked. A change signed with it MUST prevail over every change signed with a group signing key that it replaces. | D |

**Open points.** The stories found three places where a rule is unclear or cannot be met as written. The owner has not decided them ([DECISIONS.md](DECISIONS.md), section 6):

- SEC-V17 names the administrator, but members add their own further devices (VD-07). Assumed: the member confirms the number for those (Q-41).
- SEC-V07 does not say who replaces the key of a personal vault. Assumed: another device of the same person (Q-40).
- VLT-19 cannot be met for group backups saved before management moved to another person (Q-39).

Metadata remains visible to anyone holding a device's store: device identifiers, vault identifiers, record
counts, sizes and causal order. The store must not contain entry titles or URLs in clear text.

## 5. Platforms

| ID | Requirement | Origin |
|---|---|---|
| PLT-01 | The first release MUST run on macOS on Apple Silicon and on Windows on amd64 and arm64. The second release MUST add iOS and iPadOS. | S |
| PLT-02 | The interface MUST use Wails v3 on macOS and Windows. | S |
| PLT-03 | iOS MUST use Wails v3 if the trial at the start of phase 6 passes; otherwise a native shell over the same Go core. | D |
| PLT-04 | The vault core MUST build and be tested without Wails. | P |
| PLT-05 | Published builds MUST be signed: Apple signing and notarisation for macOS, Apple distribution for iOS, code signing for Windows. | D |
| PLT-06 | The layout MUST work on a phone screen and by touch, keyboard and screen reader. | P |
| PLT-07 | The Mac layout MUST be the same on every supported macOS version, from macOS 13 (the minimum for Go 1.27 [G1]). | S |
| PLT-08 | The vault core MUST compile for iOS in CI from phase 4 onwards, before an iOS app exists. | D |

Proposed capacity target: 5,000 entries and 25 devices per shared vault. The stated range is 6 to 20 devices (3 to 10 mobile
and 3 to 10 desktop). Each key change produces one 1,168-byte wrapped key per device, or 29,200 bytes for 25 devices. If every entry had 10 versions, signatures alone
would need about 165 MB (50,000 × 3,309 bytes), so compaction or batch signing is needed at that size (GAP-13).

References [R1] and [G1] are listed in [README.md](README.md), section 8. The screens that meet these requirements are listed in [SCREENS.md](SCREENS.md) and drawn in the approved design, [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea) (VD-42).
The stories for each requirement are listed in [stories/README.md](stories/README.md), section 7.

## 6. Outside both releases

Linux, Android and Intel Mac apps; browser extensions; attachments; passkeys; web access; accounts or a hosted service;
sharing a single entry outside a shared vault; storing records on the relay.
