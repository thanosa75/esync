# Decisions

Status: **no question blocks the start of work**, 2026-12-28. The user stories rest on assumptions that the owner has not confirmed (section 6). Section 0 holds the owner's decisions. Sections 1 and 3 hold working
defaults, adopted on 2026-12-28 because the owner asked for the gaps to be closed. The owner has not confirmed each one and can change any of them by number.
Section 2 lists what only the owner can do.
In all documents, "v1" means the first release (Mac and Windows) and the second release (iPhone and iPad) together.

## 0. Settled by the owner

VD-16, VD-35 to VD-37, VD-39, VD-40 and VD-42 were settled on 2026-12-28, as were VD-02 and VD-25. VD-31 to VD-34 were settled on 2026-12-27, the others on 2026-12-23.

| ID | Decision |
|---|---|
| VD-01 | The transfer engine becomes a library and the `esync` command uses it. The vault gets its own, more granular sync (`peer`, `replica`). |
| VD-04 | Sync works between different networks in v1, through a relay that cannot read the content, with direct connections where possible. |
| VD-28 | A device can join from any network in v1. Joining is not limited to the local network. |
| VD-20 | Sync is multi-way among 6 to 20 devices, which are not all connected to each other at all times. |
| VD-21 | Each device uses its own key pairs and a shared key. |
| VD-22 | Records carry timestamps, and devices check their clocks against each other. |
| VD-31 | The interface follows design option A, the native list. Options B and C are dropped. |
| VD-32 | The Mac layout, modelled on macOS 26, is the same on all supported macOS versions (macOS 13 and later). |
| VD-33 | An entry can hold an optional time-based one-time code in v1. |
| VD-34 | One app holds several separate groups, such as Home and Office. |
| VD-16 | The app is called Krypton, from the Greek κρυπτόν, "hidden". The module and folder names do not change. The name is not cleared for use yet (GAP-52). |
| VD-35 | Each group has its own master password. The earlier proposal, one password for all groups, is withdrawn. Consequence: more to remember (GAP-53). The plan reads this as one password for each group on each device, so a person may choose a different one on each device. |
| VD-36 | Each group has its own recovery kit and its own backup file. The user must store several kits (GAP-50). |
| VD-37 | An entry can only be copied to another group, after a warning. The two copies can drift apart (GAP-48). |
| VD-39 | The logo and icon use orange `#FF3600`, the nearest standard screen colour to the 605.8 nm line of krypton. Buttons and links use teal `#00797C`, so that red buttons are left for actions such as Delete. |
| VD-40 | The Mac and Windows apps are built and released first. The iPhone and iPad apps come later. Consequence: until then, only people with a Mac or a PC can take part, and problems with iOS are found late. |
| VD-02 | The licence is BSD-3-Clause. It has no explicit patent grant. The module path is `github.com/thanosa75/esync`, a working default that the owner has not confirmed. |
| VD-25 | The relays are chosen from Tailscale's public list, <https://controlplane.tailscale.com/derpmap/default>. The project runs no relay. Consequence: sync between networks depends on a service that gives this project no guarantee, and permission is still to be obtained (GAP-36). |
| VD-42 | The canvas [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea) is the approved screen design. The apps are built and checked against it. Its Checklist page lists all 54 screens, and [SCREENS.md](SCREENS.md) has the same list with the requirements. Where it differs from a written rule, see Q-31 in section 6. |

## 1. Main working defaults

| ID | Question | Adopted | Alternative and its consequence | Needed in phase |
|---|---|---|---|---|
| VD-03 | What if Wails fails the iPhone trial? | Keep Wails on macOS and Windows; write a SwiftUI shell over the same Go core | Wait for a later Wails release that fixes the fault, with no known date. Or build all shells natively and drop Wails. | 6 |
| VD-05 | What does "link entries" mean? | Move an entry into a shared vault | Share individual entries with chosen people. This needs a key and member list per entry and a more complex interface. | 3 |
| VD-06 | Is iOS AutoFill required for the first iPhone release? | No, but it is the first item after it, and storage is prepared for it | Yes: adds a Swift extension to phase 6. Better adoption, larger iOS work. | 6 |
| VD-07 | Who manages a shared vault? | One administering device adds people, removes people or devices, and changes the key. It is transferable and has a printed recovery kit. Members add their own further devices from a device they already have. All other edits and sync work without it. | Several administrators. Requires rules for conflicting offline membership changes. | 3 |
| VD-41 | How does the recovery kit prevail over a lost administering device? | The kit holds a separate recovery key that no device keeps. Only this key can raise the recovery number of the member list, and the higher number always wins (WALKTHROUGH section 9) | The kit holds a copy of the group signing key. The lost device could then sign competing changes with equal authority. | 2 |

## 2. Actions for the owner

These do not prevent user stories from being written. Each is needed before the work named in the last column.

| No. | Action | Needed before |
|---|---|---|
| 1 | Ask Tailscale for written permission to use the relays in its default list for Krypton (GAP-36). If it is refused, name another list | First release, phase 5. Best asked before phase 2 |
| 2 | Provide an Apple Silicon Mac and a Windows PC for tests. Tests on Windows arm64 need such a device or a virtual machine. The layout check needs macOS 13 and macOS 26, each on a machine or in a virtual machine, because GitHub offers no hosted macOS 13 machine | Phase 0 |
| 3 | Have the name Krypton checked for trademarks, app stores and domains (GAP-52) | Identifiers are registered, at the latest in phase 5 |
| 4 | Join the Apple Developer Program and obtain a Windows code signing certificate (GAP-19). Its key must be held in hardware or by a cloud signing service | Phase 5. The Apple membership is needed before phase 4 if phase 0 finds that Touch ID or the Mac key store requires it (Q-37) |
| 5 | Appoint an independent security reviewer (GAP-20). The specifications of `peer` and `replica` also need a reviewer other than their author | Phase 5. Specifications: phases 2 and 3 |
| 6 | Provide an iPhone and an iPad (GAP-22) | Phase 6 |

## 3. Other working defaults

| ID | Question | Adopted | Reason |
|---|---|---|---|
| VD-08 | Session protocol | QUIC with standard TLS 1.3 and pinned ML-DSA-65 certificates | One protocol for local, direct and relayed paths, without custom handshake code. The session cipher may be AES-128-GCM, but entries inside use AES-256-GCM (GAP-16). |
| VD-09 | Signatures | ML-DSA-65 alone, with a version field | Hybrid Ed25519 + ML-DSA-65 protects against a flaw in the newer algorithm at the cost of 64 bytes and more code. A reviewer may prefer it. |
| VD-10 | Local storage | SQLite through `modernc.org/sqlite` in the vault module only | Tested crash recovery without a separate C library. Its behaviour on macOS and Windows is checked in phase 0, on iOS in phase 6. |
| VD-11 | Does `transfer` support Windows? | Not in this work | The vault does not use it. `DEF-05` stays deferred. |
| VD-12 | Upgrade the CLI handshake to post-quantum? | Later, as protocol version 3 | It breaks compatibility and does not affect the vault. The pairing secret already protects recorded traffic unless the code leaks. |
| VD-13 | Repository | One repository, with the vault as a nested module | `replica` and the vault will change together at first. |
| VD-14 | Interface technology | TypeScript with Svelte | Small output and an existing Wails template. React is equally possible if preferred. |
| VD-15 | Distribution | Mac and Windows: signed downloads outside the stores. iPhone and iPad: TestFlight during testing, App Store decided in phase 6 | Avoids store review during development. |
| VD-17 | May a device carry vaults its owner cannot open? | Not in v1; only devices of a vault's members carry it | Simpler, and hides activity in personal vaults. Consequence: a person with only a phone and tablet must open both to sync a personal vault. |
| VD-18 | When is old history deleted? | Not in the first release. If phase 6 needs it on iPhone, an absent device stops holding back the cleanup after 90 days. On return it receives a fresh copy, and its unsent edits are merged | At the capacity target, signatures need about 165 MB, which a Mac or PC can store. Deletion rules add risk to the sync code. |
| VD-19 | How do devices get a new group key after a removal? | Automatically, with an optional new scan | Scanning up to 20 devices after each removal is laborious. A scan adds protection that does not depend on public-key algorithms. |
| VD-23 | Which code is used for joining? | The existing pairing code, 47 characters or more, as QR and text | Its 128-bit secret is sufficient for a single-use code, and it is implemented and tested. A longer word-based code would be easier to read aloud but adds a word list and no needed strength. |
| VD-24 | Which value is current after independent edits to one field? | The latest timestamp; the others are kept and flagged | Discarding older values is simpler, but a wrong clock could then lose a valid password. |
| VD-26 | When are direct connections built? | In phase 7, not a condition for either release | The relay is needed in every case, because hole punching does not always succeed. Records are small. |
| VD-27 | Should the relay store records for offline devices? | Not in v1 | One Mac or PC left on gives the same result. Storage adds quotas, deletion rules and more metadata on the server. |
| VD-29 | Relay technology | DERP, not TURN | One service provides both contact and forwarding, over HTTPS, with a Go implementation. TURN is a formal standard but needs a second service for contact. |
| VD-30 | Is there a group key pair as well as the shared group key? | Yes, for administration only, held by the administering device | It proves who may change the group. The recovery kit has its own key (VD-41). |
| VD-38 | What is a set of people called? | "Group", with a name chosen by the user | "Family" does not fit an office. "Vault" is already the name of a container inside it. |

## 4. Changes to existing project rules

Accepting this plan changes these statements in `doc/ARCHITECTURE.md`, `doc/INITIAL_REQS.md` and `AGENTS.md`:

- §17 "nothing imports `sender` or `receiver` except `main`" becomes "except `transfer`".
- `NG-01`, `NG-02`, `NG-04`, `CON-02`, `CON-03` and `CON-05` are marked as applying to the CLI only.
- `DEF-01` points to the `replica` specification.
- "Only dependency `golang.org/x/text`" continues to hold for the module containing `transfer`. `peer` with `replica`, and `apps/vault`, are separate modules.

## 5. Next steps

1. Confirm or change the assumptions in section 6. The user stories are written ([stories/README.md](stories/README.md)).
2. Run phase 0 and add its results here.
3. Write the detailed `peer` and `replica` specifications (message formats, key schedule, test vectors) for review before coding them.

## 6. Assumptions that wait for the owner

The stories use 41 assumptions, Q-01 to Q-41. All of them are in [stories/README.md](stories/README.md), section 5, with the stories that depend on each one.
None is an owner decision. The table lists those that add a rule to the design or concern a contradiction in the documents.

| No. | Question | Assumption used in the stories | Best decided before |
|---|---|---|---|
| Q-24 | How does a device that was offline receive new keys after a removal? | The old group key and relay address stay in use until all remaining devices have confirmed the new key. A session under the old key carries only the member list and wrapped keys | Specification in phase 2 |
| Q-26 | What if the same recovery kit is used on two devices at the same time? | The change with the lower SHA-256 hash wins, and the other device is told | Specification in phase 2 |
| Q-27 | Which records of a removed device remain valid? | Those up to the last record number named in the signed removal | Specification in phase 2 |
| Q-30 | How does a locked device receive new keys? | Each device has two receiving key pairs. One works while the group is locked and receives only the new session part | Specification in phase 2 |
| Q-40 | Who replaces the key of a personal vault after a device of that person is removed? | Another device of the same person. Without one, the key is not replaced | Specification in phase 2 |
| Q-41 | Who confirms the six-digit number when a member adds a further device? SEC-V17 names the administrator | The member, on the device that shows the code | Specification in phase 2 |
| Q-34 | Is there one administering device for each group or for each shared vault? VD-07 and earlier text of GAP-14 say "shared vault" | One for each group | Specification in phase 2 |
| Q-39 | After management has moved, may the group kit open older backups that hold the personal vault of the former administrator? VLT-19 says no | Yes, because files saved earlier cannot be changed. The app says so before the move | Phase 4 |
| Q-31 | Are deleted entries removed after 30 days? The approved design says so on screens 2.9 and 2.11. VD-18 deletes nothing in the first release | They are kept until restored, and the texts of the two screens change. Other values that only the design gives are used as drawn | Phase 4 |
