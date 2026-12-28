# Sync library and shared vault: high-level plan

| | |
|---|---|
| Status | **Draft for owner review.** Nothing described as proposed is implemented. |
| Version | 0.14, 2026-12-28. 0.2: multi-way sync across 6 to 20 devices. 0.3: shared group key, existing pairing code for joining, timestamps. 0.4: connections between different networks. 0.5: group setup and group signing key. 0.6: joining from any network. 0.7: walkthrough and rendered diagrams. 0.8: Wails v3.2.0. 0.9: one-time codes, chosen design and screen checklist. 0.10: several separate groups, such as Home and Office; "family" becomes "group". 0.11: app name Krypton, one master password for each group. 0.12: Mac and Windows first, iPhone and iPad later; a rule for every gap. 0.13: relays from Tailscale's public list, BSD-3-Clause licence. 0.14: user stories, approved screen design, open assumptions |
| Audience | Project owner |
| Base | `main` at `d7d144c`; Go 1.27.1; Wails v3.2.0 |
| Companions | [WALKTHROUGH.md](WALKTHROUGH.md) · [SCREENS.md](SCREENS.md) · [REQUIREMENTS.md](REQUIREMENTS.md) · [GAPS.md](GAPS.md) · [DECISIONS.md](DECISIONS.md) · [USER-STORIES-PROMPT.md](USER-STORIES-PROMPT.md) · [stories](stories/README.md) |
| Screen design | [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea), approved by the owner (VD-42). The canvas is private to its owner |

## 1. Summary

The file-transfer engine in esync should become an importable library, but it cannot serve as the
sync engine of a password manager. It copies one directory tree once, in one direction, between
machines that have no lasting identity. A shared vault needs repeated multi-way sync, conflict
handling and enrolled devices.

The plan therefore proposes three public packages in this repository and one application built on two
of them:

- `transfer`: the existing engine behind a library API. The `esync` command becomes a thin program that uses it.
- `peer`: device identity, pairing and post-quantum encrypted sessions. New.
- `replica`: multi-way sync of opaque signed records among any number of enrolled devices. New.
- `apps/vault`: the password manager, named Krypton (VD-16), for macOS (Apple Silicon) and Windows (amd64, arm64) first, then iPhone and iPad,
  using `peer` and `replica`.

Post-quantum protection is available from the Go 1.27 standard library, so no custom cryptographic
primitive is needed. A trial on 2026-12-23 confirmed this (section 5).

The Mac and Windows apps come first, and the iPhone and iPad apps follow (VD-40). Wails has supported iOS only since v3.2.0, released on
2026-12-23 [W1], and this project has not yet tested it. That test now takes place at the start of phase 6, so a problem with iOS
would be found late. The plan limits the effect by keeping the vault logic independent of Wails, so that a native iOS shell remains possible,
and by compiling that logic for iOS from phase 4 onwards.

**Requested from the owner:** the actions in [DECISIONS.md](DECISIONS.md), section 2. Every gap in [GAPS.md](GAPS.md) has a rule and a
phase. None of the code exists yet.

## 2. How the request was interpreted

| Request | Interpretation used here |
|---|---|
| "extract the sync part, so it can be used as a library" | Two needs: file transfer for other programs (`transfer`), and the secure sync a vault needs (`peer`, `replica`). |
| "link and sync entries between same apps, like a shared vault between a family" | Entries are placed in a shared vault with several members. An entry belongs to exactly one vault. Linking one entry to one person is outside v1 (VD-05). |
| "I need a home and an office vault" | One app holds several separate **groups**, for example Home and Office. Each group has its own people, devices, vaults and keys (VD-34). |
| "Post Quantum Encryption secured" | Hybrid X25519 + ML-KEM-768 for every key exchange and key wrap, ML-DSA-65 for signatures, and 256-bit symmetric keys for stored data. |
| "iOS, Mac Desktop (Apple Silicon) and Windows (intel and/or arm64)" | macOS and Windows are the first release, iPhone and iPad the second (VD-40). Linux, Android and Intel Macs are not. |

The expected group has 3 to 10 phones and tablets and 3 to 10 laptops and PCs, so 6 to 20 devices. Any of them may
edit at any time, and they are rarely all online together. The design target is 25 devices per shared vault.

## 3. Goal 1: what to extract

Table 1. The reusable parts of esync are the pairing code and the transfer engine; multi-way sync does not exist yet.

| Package | Source | What it offers a caller | Used by the vault |
|---|---|---|---|
| `transfer` | Wraps `internal/sender` and `internal/receiver` | Send or receive a directory, with progress events, cancellation and typed errors | No |
| `peer` | New; reuses `internal/paircode` | Enrol a device by QR code or typed code, then open mutually authenticated sessions to it | Yes |
| `replica` | New | Bring a group of devices to the same set of signed records, through exchanges between any two of them | Yes |

Proposed API outline, to be settled during implementation:

```go
// transfer: one-shot tree copy
func Send(ctx context.Context, opt SendOptions) (Summary, error)       // opt.OnCode receives the pairing code
func Receive(ctx context.Context, code string, opt ReceiveOptions) (Summary, error)

// peer: identity, enrolment, sessions
func (n *Node) Invite(ctx context.Context) (*Invitation, error)        // code or QR on the first device
func (n *Node) Join(ctx context.Context, code string) (Device, error)  // on the second device
func (n *Node) Dial(ctx context.Context, d DeviceID) (net.Conn, error)

// replica: knows nothing about passwords; the caller supplies storage and policy
func (r *Replica) Append(payload []byte, parents []RecordID) (RecordID, error)
func (r *Replica) Sync(ctx context.Context, conn net.Conn) (Stats, error)
```

`transfer` keeps the current wire protocol, so the `esync` command stays compatible. What prevents
library use today is listed in [GAPS.md](GAPS.md), section 1. The main items are the module path, output and
signal handling inside `Run`, a cancellation context that callers cannot reach, and process-wide
state in `obs`.

**Alternative rejected:** storing the vault as files and copying them with the existing engine. It
needs a new pairing code for each run, has no notion of who wrote a file, and overwrites one of two
concurrent edits.

## 4. Goal 2: the vault

![Components of the vault and the CLI, with their dependencies](../diagrams/vault-components.png)

*Figure 1. Arrows mean "depends on". The vault and the CLI share only the pairing code.*

- **Repository layout.** `apps/vault` has its own `go.mod`, so users of the library do not inherit Wails.
  `apps/vault/core` does not import Wails. `peer` and `replica` form their own module.
- **Groups.** A group is a set of people who share vaults, such as Home or Office. One app can hold several, and they are
  independent of each other (see [Several groups](#several-groups)).
- **Vaults.** Each person has a personal vault in each group. A shared vault has a member list. Each member may have
  several devices.
- **Changes as records.** Each edit is an immutable record, encrypted with the vault key and signed by
  the device that made it. Each record carries a UTC timestamp and names the versions it replaces.
- **New or old.** If one edit was made with knowledge of another, it is the newer one. This is known from the versions
  it names, whatever the clocks say. If two edits were made independently, the later timestamp is shown as current.
- **Clock check.** Devices compare clocks at every sync. Each uses the time set by its operating system, and the app warns
  when a device differs from the others by more than 2 minutes. A record is always stamped later than those it replaces.
  Apps cannot set the system clock on iOS, so the user corrects it in the system settings.
- **Conflicts.** Edits to different fields are merged. For competing edits to the same field, the latest becomes current and
  the others are kept and flagged, so a wrong clock cannot destroy a password. An edit made concurrently with a delete is kept.
- **Multi-way sync.** There is no master copy. Any two devices that meet compare the last record number they hold
  from *every* author and exchange what is missing, including records written by third devices. Changes therefore
  spread through the group: a phone can receive a tablet's edit from a PC without ever meeting the tablet.
- **One-time codes.** An entry may hold the setup key for a website's two-step sign-in (TOTP). The Go core computes the
  6-digit code, and everyone with access to the entry sees the same one. After the password is copied, the app offers the code as the next copy.
- **Layout.** The app draws its own sidebar, toolbar and cards, so the Mac layout is the same from macOS 13 to 26.
  The approved design is the canvas [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea) (VD-42). [SCREENS.md](SCREENS.md) lists its 54 screens for iPhone, iPad, Mac and Windows.
- **Joining.** An existing device shows a QR code, with the same code as text for a PC without a camera. It is the
  current esync pairing code: 47 characters for one IPv4 address, longer with more addresses or IPv6.
  The user then approves the new device on the existing one, which sends it the group key.
- **Joining once.** A new device pairs by code with one device. The signed member list then spreads like any other
  record, so the other devices accept it without further codes. Twenty devices need 19 pairings instead of 190.
- **Locked vaults.** Records are ciphertext, so a desktop can sync while its vault is locked. This requires a transport key
  that is separate from the keys protected by the master password (section 5). With several groups, a locked group keeps
  syncing while another one is open.
- **Topology.** iOS suspends background apps, so an iPhone starts the connection when the app is opened.
  Any Mac or PC of a member that is switched on acts as a meeting point, and there may be
  several. Two iPhones sync directly only while both apps are open. Devices on different networks connect as described below.

### Several groups

Everything in this section describes one group. An app that holds two groups runs the same design twice, side by side.

| Point | Rule |
|---|---|
| Keys | Each group has its own device key pairs, group key, group signing key pair and vault keys |
| People and administration | Each group has its own member list and administering device. A person can manage Home and be an ordinary member of Office |
| Sync and relay | Records are exchanged only within a group. A device has a different identifier and relay address in each group, and a group can use its own relay list |
| Unlocking | Each group has its own master password on each device, and opens and locks on its own (VD-35). Face ID, Touch ID or Windows Hello can be switched on for each group |
| Recovery and backup | One recovery kit and one encrypted backup file for each group (VD-36) |
| Moving entries | Within a group, an entry can be moved. Between groups it can only be copied, after a warning, and the original stays (VD-37) |
| Leaving or removal | The app deletes that group's data from the device. The other groups are unaffected |

*Table 2. The groups on a device have only the app itself in common.*

The password list shows all groups together or one group or vault at a time, and names the group of each entry. With a
single group, the app shows no group names in the list. Entries of a locked group are left out, and the app says which group is locked.
The lock button and the automatic lock close all groups.

**Copies between groups are not linked.** If the password changes later, only the edited copy is updated (GAP-48). The people of the
receiving group can read the copy, and removing it from the first group does not affect them.

### Setting up a group

These steps apply to each group. [WALKTHROUGH.md](WALKTHROUGH.md) shows this and the other processes step by step, with diagrams.

1. **First device.** The app creates the device's own key pairs, the shared group key and a group signing key pair. This device
   becomes the administering device, and the app prints the recovery kit.
2. **A new person.** The administering device shows a joining code. The person's first device creates its own key pairs, then scans
   or types the code. The administrator approves it. The device receives the group key and the member list.
3. **A person's further devices.** They join in the same way from any device that person already has.
4. **Afterwards.** Each device has paired once, with one device. All others accept it when they receive the signed member list.

**Joining works from any network.** The code can be scanned, read out or sent as text. The new device tries the local addresses in
the code and the relay at the same time. Both devices derive a temporary relay address from the secret in the code, so the
code keeps its present format and length. The secret also determines which relay region both devices use for joining, so the
code does not need to name one. A public relay cannot be told whom to admit. The inviting device therefore stops listening at the
temporary address when the code expires, and it refuses anyone who cannot prove knowledge of the secret.

**A code sent as text can be intercepted.** Both screens therefore show the same six-digit number, computed from the keys of both
devices after each has committed to its own. The two people compare it, for example by telephone, before the administrator
approves. A different number, or a new device that shows none, means that somebody else used the code.

After joining, a device stays current if it can sometimes reach at least one up-to-date device, directly or through the relay.

### Connections between different networks

**A device is identified by its key, not by its address.** Its identifier is the SHA-256 hash of its public identity key.
The signed member list holds this identifier, a separate relay address and the last known network addresses.
A device is recognised the same way on any network, because it must prove possession of its private key and of the group key.

**The relay protocol is DERP**, the open-source relay protocol of Tailscale (BSD-3-Clause) [T1]. It covers two of the three ideas
raised: DERP is itself a blind packet forwarder, and it also carries the messages that two devices need to
exchange before hole punching. A TURN server would forward packets but would need a separate service for those messages.

**The relays come from Tailscale's public list** (VD-25), <https://controlplane.tailscale.com/derpmap/default> [T2]. On 2026-12-28 it named 27 regions with
93 relays. The project runs no server of its own.

- *List.* The app contains a copy of the list and refreshes it once a day over HTTPS. If the refresh fails, it keeps the last valid copy.
- *Region of a group.* The first device measures the response times and chooses the three nearest regions. The signed member list holds them in order, so
  that all devices of the group meet in the same place. The administering device can change them.
- *Failure.* A device uses the first region that it can reach, and tries the earlier ones again at intervals. If a region leaves the list,
  the next one is used. If all three are gone, the devices compute the same replacement from the group key.
- *Joining.* Both devices rank the regions with a hash of the code secret and each region number, and try the first three. Small differences
  between their copies of the list seldom matter.
- *Limits.* The relays accept or refuse clients by Tailscale's rules, may limit the rate, and give this project no guarantee.
  Permission for other apps is not documented (GAP-36). The address of the list can be changed for each group, so a move to
  other relays needs no new version of the app.

![Relay, direct and local paths between group devices](../diagrams/vault-network-paths.png)

*Figure 2. The relay provides a connection first; a direct path replaces it when one can be opened.*

Table 3. Paths are tried in parallel, and the most direct one that works is used.

| Path | How it is opened | Limits |
|---|---|---|
| Local network | Bonjour or last known address | Same network only |
| Direct over the internet | Both devices learn their public address by STUN, exchange it through the relay, and send UDP packets to each other at the same time (hole punching). A Mac or PC may also ask its router to open a port by UPnP, NAT-PMP or PCP. | Fails with some routers and mobile networks. One large study of a comparable method measured about 70% success [N1] |
| Relay | Both devices hold an outgoing HTTPS connection to the relay | Depends on relays run by Tailscale. Works where only port 443 is open |

- **One session type.** All paths carry the same QUIC session with TLS 1.3 and the keys in section 5. If a path fails, the
  devices open a new session on another path and sync resumes.
- **Relay first.** Vault records are small, so the relay is fast enough for them. Direct connections reduce dependence on the relay and
  the metadata it sees. They add most of the networking complexity and are therefore built second (VD-26).
- **The relay does not store data.** Both devices must be online together. A Mac or PC left on at home meets this need. An
  encrypted mailbox for groups without one is a later option (VD-27).
- **What the relay operator, Tailscale, sees:** IP addresses, relay addresses, times and volumes. It can block traffic and cannot read or alter it undetected.

## 5. Security design

Table 4. Only key exchange and signatures need post-quantum replacements; 256-bit symmetric encryption is retained.

| Purpose | Mechanism | Source |
|---|---|---|
| Session encryption | QUIC with TLS 1.3, X25519MLKEM768 only, both sides pinned to enrolled device keys. Identical on local, direct and relayed paths | `crypto/tls`, `quic-go` |
| Group membership in each session | Both sides also prove possession of the shared group key, bound to that session | HMAC-SHA-256 over the TLS exporter |
| Device identity for sessions | ML-DSA-65 (FIPS 204) transport key in the OS key store, usable while the vault is locked | `crypto/mldsa` |
| Record signatures | A second ML-DSA-65 key, available only while the vault is open | `crypto/mldsa` |
| Giving a member the vault key | HPKE with MLKEM768-X25519 | `crypto/hpke` |
| Entry encryption | AES-256-GCM. The key is derived from the vault key **and** the group key, so both are needed to read an entry | `crypto/aes`, `crypto/cipher`, `crypto/hkdf` |
| Unlocking on a device | Argon2id over the master password of the group, wrapping random keys of that group only; Face ID, Touch ID or Windows Hello optional | `golang.org/x/crypto/argon2`, OS key store |
| First pairing | The 128-bit secret in the single-use code authenticates both device keys, bound to the TLS session, and additionally encrypts the group key in transit | `internal/paircode`, TLS exporter |

**Two kinds of key on every device, one for administration and one for recovery.**

- *Key pairs, unique to the device.* The private keys never leave it. They identify the device, so one device can be
  removed without affecting the others.
- *Group key, shared by all devices.* A random 256-bit symmetric key. It protects entries even if the public-key
  algorithms are broken later, because it does not depend on them.

- *Group signing key pair, for administration only.* An ML-DSA-65 pair. Every device knows the public key, which the group's first record names.
  The private key exists only on the administering device. It authorises people and removals. Sharing it with all devices would let
  any stolen device admit others.
- *Recovery key, on paper only.* A random secret printed in the recovery kit and erased from the device after the kit is checked. It can
  appoint a new administering device, and its signature outranks the group signing key (VD-41).

**Separation of groups.** No key is shared between groups, so a removed member or a stolen recovery kit of one group gives no access to
another. A person who knows the master password of one group cannot open another group on the same device, provided that the passwords differ.
Where Face ID, Touch ID or Windows Hello is switched on, anyone enrolled in it on that device can open those groups. The groups on one device are not protected from each other against malware on that device. A relay used by both groups can still link them by IP address and connection times (GAP-49).

For access, neither a device key nor the group key is sufficient alone. A device key without the group key cannot open entries, and the group key
without an enrolled device key cannot open a session.

**Why the 47-character code is sufficient.** It contains a 128-bit random secret, which is infeasible to guess and
comparable to AES-128, the reference for the lowest NIST post-quantum security category. It is an extra layer over
ML-KEM-768. An attacker would have to record the joining session, obtain the code and break the hybrid key exchange
to learn the group key. The code delivers the group key and does not contain it. A photograph of a used
code therefore cannot join a device or reveal the key by itself.

**Changing the group key.** Removing a device from the group replaces the group key as well as the vault keys. The remaining
devices receive the new one encrypted to their own key pairs. That delivery relies on the hybrid key exchange alone.
Scanning a new code on each device restores the independent protection, and is optional (VD-19).

**Trial results.** Run on Linux amd64 with Go 1.27.1, in throwaway code outside the repository:

- Mutual TLS 1.3 with ML-DSA-65 self-signed certificates and X25519MLKEM768 completed, and both sides
  derived the same exporter value.
- A peer with an unexpected certificate was refused.
- A 32-byte vault key wrapped with HPKE occupies 1,168 bytes per receiving device.
- An ML-DSA-65 signature is 3,309 bytes.
- A QUIC session with the same keys worked over a DERP relay and over direct UDP, all on one machine. 262,144 bytes were echoed
  correctly, no plaintext appeared in the relayed packets, and a wrong device was refused through the relay. Real
  routers, mobile networks and iOS have **not** been tested.

**Protected against:** recording traffic now and decrypting it later with a quantum computer, a hostile
network, a stolen locked device (subject to master password strength), and a relay operator
who tries to read or alter records. An operator can still delay or block them.

**Not protected against:** malware on an unlocked device, or a member who copies passwords before being
removed. The app on a removed device deletes its copy when it next
connects, but a copy could survive. Removing a member changes the vault key for future records only. The passwords that member
could read must be changed at their websites, and the app should list them.

**Existing CLI.** Its handshake uses X25519, which a quantum computer would break. The 128-bit pairing
secret is also mixed into the keys, so recorded traffic stays protected unless the code leaked too.
Upgrading it breaks the protocol and is a separate choice (VD-12).

## 6. Phases

Table 5. Each phase ends with a check that can fail. No durations are given. The first release follows phase 5.
The work of phases 0 to 5 is divided into 142 stories in [stories/README.md](stories/README.md), with their order and dependencies.

| Phase | Content | Exit check |
|---|---|---|
| 0. Desktop trials | A small Wails app on a Mac and a Windows PC that calls Go, uses the system key store, Touch ID or Windows Hello, and the clipboard options. SQLite on both systems (VD-10). Discovery and local network permission on both systems. Relays from Tailscale's list. | Post-quantum session between a Mac and a PC on the same network, and through a relay from Tailscale's list from two different networks. The result records whether the relays accept the app and at what rate. The same Mac layout on macOS 13 and 26 |
| 1. Library groundwork | Module path, licence, CI running `make ci`, `transfer` API, CLI moved onto it | Existing tests pass; `main` imports only `transfer` for file copying; an external sample program sends and receives a tree, and cancels cleanly |
| 2. `peer` | Key pairs, group key, enrolment by QR and text, sessions, clock comparison, removal, recovery; local network and relay paths; relay list and choice of region | A device joins locally and through the relay. Devices of a group still meet when their first region is unreachable. Tests refuse a wrong device, a wrong group key, a reused or expired code, an unapproved join and tampering. After recovery, changes signed by the lost administering device are refused |
| 3. `replica` | Records, exchange, gap detection | Randomised tests with 25 simulated devices: all converge after any order, loss or repetition of exchanges, including through intermediaries, after a network split and with wrong clocks |
| 4. Vault core, Mac app and Windows app | Encryption at rest, entries, one-time codes, merge, import, sharing, groups; the 54 screens on both systems, as in the approved design (VD-42). The core is also compiled for iOS in CI | A shared vault with three people and at least five devices (Macs and PCs, some simulated) handles a three-way conflict, relayed edits and member removal. One-time codes match the RFC 6238 test vectors. With two groups on one device, tests confirm that no record or key of one group reaches a device that is only in the other |
| 5. Desktop release gate | External security review, signed builds, recovery drill | Review findings resolved; restore from backup and recovery kit demonstrated on both systems. **First release: Mac and Windows** |
| 6. iPhone and iPad apps | Starts with a trial on a physical iPhone: Wails calling Go, Keychain, Face ID, and a session to a Mac on the local network and on mobile data. If it fails, the fallback in VD-03 applies. Then the same core and screens | The phase 4 scenario with at least two iPhones or iPads added, including after suspension and on mobile data. The phase 5 checks repeated for iOS. **Second release: iPhone and iPad** |
| 7. Direct connections | STUN, hole punching, router port opening | Direct path between two home networks; automatic return to the relay when it is blocked |
| 8. Later | iOS AutoFill, encrypted mailbox, browser extension | Decided separately |

Until phase 6, only people with a Mac or a Windows PC can take part in a group.

Real passwords should not be stored in the vault before phase 5 is complete, or phase 6 for iPhone and iPad. KeePassXC with KeeShare is an
existing option for sharing entries in the meantime (NOT VERIFIED for current iOS support).

## 7. Main risks

| Risk | Effect | Response |
|---|---|---|
| Wails iOS support, new in v3.2.0, changes or proves inadequate | iOS app delayed; found only in phase 6 | Core independent of Wails and compiled for iOS from phase 4; native SwiftUI fallback |
| No iOS AutoFill in the first iPhone release | People may not adopt the app | First item after phase 6 (VD-06); shared storage location prepared from the first iOS build |
| Defect in the new sync or encryption code | Lost or exposed passwords | Standard-library primitives, randomised tests, backups, external review |
| A device clock is wrong | An older password is shown as current | Clock comparison and warning; competing values kept |
| Password and one-time code are kept in the same vault | A compromised vault opens the account despite two-step sign-in | The code is optional; advise a separate authenticator for critical accounts (GAP-44) |
| Devices rarely online at the same time | Stale entries on phones; removals reach some devices late | Keep one Mac or PC on; show last sync time; later mailbox (VD-27) |
| Tailscale blocks the app, limits it or changes the list | No sync between networks, and nobody can join from another network | Local sync continues; written permission sought before release (GAP-36); the list address can be changed to other relays without a new version |
| Lost master password or administering device | Permanent loss of access | Printed recovery kit and encrypted backup for each group; own recovery kit for a personal vault (GAP-54) |
| A password is copied from one group to another | More people can read it than intended; copies drift apart | Copy only, with a warning that names the receiving group; the original stays (VD-37) |
| Several master passwords have to be remembered | A password is forgotten, or the same one is used for every group | Optional unlock by face or fingerprint; advice to choose different passwords (GAP-53) |
| Another security product was called Krypton | The name has to change after identifiers are registered | Trademark, app store and domain checks before registration (GAP-52) |

## 8. Sources

- [W1] Wails v3.2.0 repository, tag `v3.2.0` (commit `4dadd118`, 2026-12-23): `docs/mpress/content/status.md`, `faq.md`,
  `guides/mobile/ios.md`, `guides/build/private-macos-apis.md`, `v3/IOS.md` and `v3/pkg/application/webview_window_darwin.go`.
  The websites `wails.io` and `v3.wails.io` returned HTTP 403 to the
  automated reader, so the repository copy was used.
- [A1] Apple, TN3179 *Understanding local network privacy*,
  <https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy>, read through search excerpts only.
- [B1] Bitwarden mobile issue 2389, <https://github.com/bitwarden/mobile/issues/2389>, on Argon2id in iOS AutoFill, read through search excerpts only.
- [T1] Tailscale source v1.106.8 (2026-12-21): `LICENSE`, `derp/derp.go`, `cmd/derper/README.md`, `net/portmapper`, <https://github.com/tailscale/tailscale>.
- [T2] Read on 2026-12-28. Relay list: <https://controlplane.tailscale.com/derpmap/default>. Tailscale documentation on DERP servers:
  <https://tailscale.com/kb/1232/derp-servers>. Terms of service, updated 2026-08-25: <https://tailscale.com/terms>. The tool `tailcat` by Tailscale,
  sections "Bring your own DERP relay" and "Stability": <https://github.com/tailscale/tailcat>, with its relay list <https://tailcat.dev/derpmap.json>.
- [N1] *Challenging Tribal Knowledge: Large Scale Measurement Campaign on Decentralized NAT Traversal*, <https://arxiv.org/pdf/2510.27500>:
  70% ± 7.1%, for peers that reached the hole-punching stage. Read through search excerpts only.
- [A2] Apple Developer Forums, threads 655920 and 693199, <https://developer.apple.com/forums/thread/693199>, on multicast. Read through search excerpts only.
- [R1] RFC 6238, *TOTP: Time-Based One-Time Password Algorithm*, <https://www.rfc-editor.org/rfc/rfc6238>, sections 1.2, 3, 5.1 and 5.2.
- [G1] Go 1.27 release notes, <https://go.dev/doc/go1.27>: "Go 1.27 requires macOS 13 Ventura or later".
- [K1] Krypton authenticator by krypt.co: <https://github.com/kryptco/krypton-ios>, archived by its owner and marked as deprecated;
  <https://addons.mozilla.org/en-US/firefox/addon/krypton-authenticator/>. Read on 2026-12-28.
- Package facts: `go doc` for Go 1.27.1. Code facts: this repository at `d7d144c`.
