# User stories for Krypton

Status: **draft for owner review**, 2026-12-28. 142 stories for the Mac and Windows release: 48 user stories and 94 technical stories. No code exists yet.
The approved screen design is the canvas [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea) (VD-42), which is private to its owner. Its Checklist page lists all 54 screens.
They follow the plan in [../README.md](../README.md), version 0.14, and the rules in [../USER-STORIES-PROMPT.md](../USER-STORIES-PROMPT.md).

| Phase | Stories | Count | File |
|---|---|---|---|
| 0. Desktop trials | KR-001 to KR-009 | 9 | [phase-0.md](phase-0.md) |
| 1. Library groundwork | KR-010 to KR-021 | 12 | [phase-1.md](phase-1.md) |
| 2. Identity, sessions and relays (peer) | KR-022 to KR-049 | 28 | [phase-2.md](phase-2.md) |
| 3. Record sync (replica) | KR-050 to KR-064 | 15 | [phase-3.md](phase-3.md) |
| 4. Vault core, Mac app and Windows app | KR-065 to KR-131 | 67 | [phase-4.md](phase-4.md) |
| 5. Desktop release gate | KR-132 to KR-142 | 11 | [phase-5.md](phase-5.md) |
| 6 to 8 | Themes only | 11 | [later.md](later.md) |

## 1. How to read a story

- **Depends on** names the direct dependencies only. A story can start when all of them are complete. Stories without a common dependency can be built at the same time.
- **Owner action needed** uses OA-1 to OA-6, the numbered actions in [DECISIONS.md](../DECISIONS.md), section 2.
- **Design** names the screens that the story builds or changes, with the numbers and names of the approved design. Screens are built and checked against it.
- **Assumes** names the questions in section 5 of this file. A different answer changes the story.
- A story is complete when every criterion is met, its tests are in the same pull request, and `make ci` or the CI of its module passes.

**INVEST.** Each story has its own result and beneficiary, fits one pull request, has at most seven criteria, and contains no open question. No size estimates are given.

**SOLID.** The stories set these boundaries in the code:

| Principle | Where it applies |
|---|---|
| Single responsibility | `transfer` copies trees, `peer` handles identity and sessions, `replica` handles records, the vault core handles entries, and the app handles screens. Each story changes one of them |
| Open for extension | A new path (relay, local, later direct) or a new system (later iOS) is added as a further implementation, without changes to its callers |
| Substitution | Every implementation of a store, key store, clipboard or relay transport passes the same tests as the simulated one |
| Small interfaces | Key store, biometrics, clipboard, record store and relay transport each have their own narrow interface |
| Dependencies point inwards | `replica` receives storage and policy from its caller. The vault core does not import Wails. DERP stays behind an interface of `peer` |

## 2. Roadmap

```mermaid
flowchart LR
  P0[Phase 0: trials] --> P2[Phase 2: peer]
  P1[Phase 1: library] --> P2
  P2 --> P3[Phase 3: replica]
  P0 --> P4
  P3 --> P4[Phase 4: core and apps]
  P4 --> P5[Phase 5: release gate]
  P5 --> R1([Release: Mac and Windows])
  R1 --> P6[Phase 6: iPhone and iPad]
  P6 --> R2([Release: iPhone and iPad])
  R2 --> P7[Phase 7: direct connections]
  P7 --> P8[Phase 8: later]
```

*Figure 1. Order of the phases. A phase ends with its exit check. Stories of the next phase may start earlier when their own dependencies are complete.*

**Longest chain** (29 stories, counted by number and not by time): KR-001 → KR-002 → KR-022 → KR-023 → KR-025 → KR-027 → KR-029 → KR-031 → KR-032 → KR-038 → KR-039 → KR-042 → KR-076 → KR-077 → KR-078 → KR-084 → KR-085 → KR-086 → KR-098 → KR-099 → KR-100 → KR-102 → KR-103 → KR-129 → KR-132 → KR-133 → KR-134 → KR-141 → KR-142.

**Can start now** (no dependency on another story): KR-001, KR-007, KR-009, KR-010. Of these, the ones that name OA-2 also need the test machines.

**What the technology requires of the order**

| Constraint | Effect on the order |
|---|---|
| Tailscale v1.106.8 needs Go 1.27.4; the repository uses 1.27.1 | `peer` and `replica` form their own module with its own Go version (KR-026). The library module is not affected |
| Another program can import the packages only under a path that can be fetched | The module path (KR-011) changes before any public package or further module |
| Wails builds need a machine with the target system | macOS and Windows machines in CI (KR-066) come directly after the vault module (KR-065) |
| Go packages for `ios/arm64` need cgo and Apple's tools; the check fails on Linux (tried on 2026-12-28) | The iOS compile check (KR-067) runs on a macOS machine in CI |
| Behaviour of key store, Touch ID, Windows Hello and clipboard is not verified | Trials KR-002, KR-003 and KR-004 come before the stories that use them |
| Automated tests must not load the public relays (NET-14) | Tests use a local DERP server from KR-043 onwards. Only the trial KR-008 and manual checks use public relays |
| Message formats and keys are hard to change after use | Specifications and their reviews (KR-025, KR-051) come before the code |
| Signing needs an Apple membership and a Windows signing service | OA-4 comes before KR-138 and KR-139, and possibly before phase 4 (Q-37) |

## 3. Index in build order

### Phase 0: Desktop trials

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-001 | Run a small Wails app that calls Go on Mac and Windows | technical | none | OA-2 |
| KR-002 | Keep a key in the system key store | technical | KR-001 | OA-2 |
| KR-003 | Unlock a stored key with Touch ID or Windows Hello | technical | KR-002 | OA-2 |
| KR-004 | Copy text that expires and stays off other devices | technical | KR-001 | OA-2 |
| KR-005 | Show the same Mac layout on macOS 13 and 26 | technical | KR-001 | OA-2 |
| KR-006 | Find the other computer on the local network | technical | KR-001 | OA-2 |
| KR-007 | Open a post-quantum session between a Mac and a PC | technical | none | OA-2 |
| KR-008 | Try the session through Tailscale's public relays | technical | KR-007 | OA-2 |
| KR-009 | Check SQLite after a crash on Mac and Windows | technical | none | none |

### Phase 1: Library groundwork

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-010 | Run all checks before a build is published | technical | none | none |
| KR-011 | Give the module a path that others can fetch | technical | KR-010 | none |
| KR-012 | Stop a transfer when the caller cancels | technical | KR-010 | none |
| KR-013 | Give each operation its own log and counters | technical | KR-010 | none |
| KR-014 | Return a panic as the error of its own operation | technical | KR-013 | none |
| KR-015 | Move signals, printing and exit into the command | technical | KR-012, KR-013 | none |
| KR-016 | Return the cause of a failure as an error | technical | KR-015, KR-014 | none |
| KR-017 | Offer send and receive as a public package | technical | KR-011, KR-016 | none |
| KR-018 | Run the esync command on the public package | technical | KR-017 | none |
| KR-019 | Keep heavy dependencies out of the library | technical | KR-017 | none |
| KR-020 | Send, receive and cancel from a separate program | technical | KR-017 | none |
| KR-021 | Publish numbered versions | technical | KR-018, KR-020, KR-019 | none |

### Phase 2: Identity, sessions and relays (peer)

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-022 | Specify identities, sessions and keys of `peer` | technical | KR-007, KR-002 | none |
| KR-023 | Specify joining, membership, removal and recovery | technical | KR-022 | none |
| KR-024 | Specify how devices find and reach each other | technical | KR-022, KR-008, KR-006 | none |
| KR-025 | Have the `peer` specifications reviewed by someone else | technical | KR-023, KR-024 | none |
| KR-026 | Create the module for `peer` and `replica` | technical | KR-011 | none |
| KR-027 | Create the keys that identify a device in a group | technical | KR-025, KR-026 | none |
| KR-028 | Open an encrypted session to a known device | technical | KR-027 | none |
| KR-029 | Create a group with its shared secrets | technical | KR-027 | none |
| KR-030 | Accept a session only with the group key | technical | KR-028, KR-029 | none |
| KR-031 | Keep a signed list of members and devices | technical | KR-029 | none |
| KR-032 | Exchange the member list first in every session | technical | KR-031, KR-030 | none |
| KR-033 | Compare clocks when two devices meet | technical | KR-030 | none |
| KR-034 | Create a joining code that works once and expires | technical | KR-025, KR-026 | none |
| KR-035 | Let a new person's device join after approval | technical | KR-034, KR-032 | none |
| KR-036 | Compare a six-digit number before approval | technical | KR-035 | none |
| KR-037 | Add another device of the same person | technical | KR-035 | none |
| KR-038 | Remove a person or a device from the group | technical | KR-032 | none |
| KR-039 | Replace the keys after a removal | technical | KR-038 | none |
| KR-040 | Hand administration to another device | technical | KR-032 | none |
| KR-041 | Let a recovery overrule the lost device | technical | KR-032 | none |
| KR-042 | Take over the group with the recovery kit | technical | KR-039, KR-041 | none |
| KR-043 | Carry a session through a relay | technical | KR-030 | none |
| KR-044 | Limit what the app asks of a relay | technical | KR-043 | none |
| KR-045 | Load and refresh the list of relays | technical | KR-025, KR-026 | none |
| KR-046 | Meet in the same relay region | technical | KR-043, KR-045, KR-031 | none |
| KR-047 | Join a group from another network | technical | KR-036, KR-043, KR-045 | none |
| KR-048 | Find group devices on the local network | technical | KR-030, KR-031 | OA-2 |
| KR-049 | Use another path when one fails | technical | KR-046, KR-048 | none |

### Phase 3: Record sync (replica)

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-050 | Specify records and their exchange | technical | KR-025 | none |
| KR-051 | Have the `replica` specification reviewed by someone else | technical | KR-050 | none |
| KR-052 | Write and verify a signed record | technical | KR-051, KR-027 | none |
| KR-053 | Store records through an interface of the caller | technical | KR-052 | none |
| KR-054 | Exchange missing records between two devices | technical | KR-053, KR-032 | none |
| KR-055 | Continue after an interruption or a long absence | technical | KR-054 | none |
| KR-056 | Notice missing or contradictory records | technical | KR-054 | none |
| KR-057 | Give every device the same current version | technical | KR-053 | none |
| KR-058 | Refuse records from someone who may only read | technical | KR-054 | none |
| KR-059 | Ignore what a removed device writes later | technical | KR-054, KR-039 | none |
| KR-060 | Limit how many devices sync at once | technical | KR-054 | none |
| KR-061 | Keep the records of two groups apart | technical | KR-054, KR-043 | none |
| KR-062 | Prove that 25 devices always agree | technical | KR-056, KR-055, KR-057, KR-060 | none |
| KR-063 | Measure size and time at the capacity target | technical | KR-054 | none |
| KR-064 | Publish the module with `peer` and `replica` | technical | KR-062, KR-061, KR-021 | none |

### Phase 4: Vault core, Mac app and Windows app

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-065 | Create the vault module with a core that does not import Wails | technical | KR-001, KR-026 | none |
| KR-066 | Build and test the vault on macOS and Windows machines in CI | technical | KR-065 | none |
| KR-067 | Compile the vault core for iOS in CI | technical | KR-065 | none |
| KR-068 | Allow no remote content in the app window | technical | KR-065 | none |
| KR-069 | Draw the app frame with sidebar, toolbar and colours | user | KR-065, KR-005 | none |
| KR-070 | Store the records of each group in a local database | technical | KR-065, KR-053, KR-009 | none |
| KR-071 | Protect the keys of a group with its master password | technical | KR-065, KR-030 | none |
| KR-072 | Keep the transport key in the macOS Keychain | technical | KR-071 | OA-4 |
| KR-073 | Keep the transport key in the Windows key store selected in phase 0 | technical | KR-071 | none |
| KR-074 | Encrypt each entry with a key from the vault key and the group key | technical | KR-065, KR-051 | none |
| KR-075 | Turn records into current entries | technical | KR-074, KR-070 | none |
| KR-076 | Create a first group with its master password | user | KR-069, KR-072, KR-073, KR-070, KR-042 | none |
| KR-077 | Add a password and see it in the list | user | KR-076, KR-075 | none |
| KR-078 | Lock the group and open it again | user | KR-077 | none |
| KR-079 | Give each vault key to the devices of its members | technical | KR-074, KR-031 | none |
| KR-080 | Sync every group in the background | technical | KR-070, KR-071, KR-058, KR-060, KR-049, KR-044 | none |
| KR-081 | Enter a joining code on the new device | user | KR-076, KR-047 | none |
| KR-082 | Put secrets on the Mac clipboard with an expiry | technical | KR-065, KR-004 | none |
| KR-083 | Put secrets on the Windows clipboard with an expiry | technical | KR-065, KR-004 | none |
| KR-084 | Show a joining code for another device of mine | user | KR-078, KR-082, KR-083, KR-037 | none |
| KR-085 | Compare the numbers on both screens before joining | user | KR-084, KR-081 | none |
| KR-086 | Choose a master password and receive the entries on the new device | user | KR-085, KR-079, KR-080 | none |
| KR-087 | Copy a password or user name | user | KR-077, KR-082, KR-083 | none |
| KR-088 | Edit an entry with all its fields | user | KR-077 | none |
| KR-089 | Suggest a strong password | user | KR-077 | none |
| KR-090 | Search the entries | user | KR-077 | none |
| KR-091 | Delete an entry and restore it | user | KR-088 | none |
| KR-092 | Look up and reuse an earlier password | user | KR-088 | none |
| KR-093 | Compute one-time codes in the core | technical | KR-065 | none |
| KR-094 | Set up a one-time code for an entry | user | KR-093, KR-088 | none |
| KR-095 | See a one-time code and copy it after the password | user | KR-094, KR-087 | none |
| KR-096 | Combine edits made on different devices | technical | KR-075, KR-057 | none |
| KR-097 | Choose between two versions of an entry | user | KR-096, KR-077 | none |
| KR-098 | See the people, devices and vaults of a group | user | KR-086 | none |
| KR-099 | Create a shared vault | user | KR-098 | none |
| KR-100 | Add another person to the group | user | KR-099 | none |
| KR-101 | Change what a person can see and edit | user | KR-100 | none |
| KR-102 | Remove a device or a person | user | KR-100, KR-059 | none |
| KR-103 | List the passwords to change after a removal | user | KR-102, KR-093 | none |
| KR-104 | Move an entry to another vault of the group | user | KR-099, KR-088 | none |
| KR-105 | Add a second, separate group | user | KR-078 | none |
| KR-106 | Join another group on the same device | user | KR-105, KR-086 | none |
| KR-107 | Open and lock each group on its own | user | KR-105 | none |
| KR-108 | List entries of all groups, one group or one vault | user | KR-105 | none |
| KR-109 | Copy an entry to another group after a warning | user | KR-104, KR-108 | none |
| KR-110 | Set the automatic lock and the clearing time | user | KR-078, KR-087 | none |
| KR-111 | Print the recovery kit of a group | user | KR-076 | none |
| KR-112 | Write and read the encrypted backup of a group | technical | KR-075, KR-079, KR-042 | none |
| KR-113 | Prove that the printed kit works | user | KR-111, KR-112 | none |
| KR-114 | See and change the settings of a group | user | KR-098, KR-105, KR-113 | none |
| KR-115 | Choose the relays of a group | user | KR-114 | none |
| KR-116 | Open a group with Touch ID | user | KR-107, KR-114, KR-003 | OA-4 |
| KR-117 | Open a group with Windows Hello | user | KR-107, KR-114, KR-003 | none |
| KR-118 | Change the master password of a group | user | KR-116, KR-117 | none |
| KR-119 | Back up a group to a file | user | KR-113, KR-110 | none |
| KR-120 | Restore a group from a backup | user | KR-119 | none |
| KR-121 | Take over a group with the recovery kit | user | KR-120, KR-102 | none |
| KR-122 | Back up my personal vault with a kit of my own | user | KR-120, KR-114 | none |
| KR-123 | Move the management of a group to another device | user | KR-113, KR-040 | none |
| KR-124 | Import passwords from a CSV file | user | KR-094, KR-110 | none |
| KR-125 | See the sync status and a wrong clock | user | KR-093, KR-098, KR-033, KR-056 | none |
| KR-126 | Delete a group from the device after leaving or being removed | user | KR-114, KR-106, KR-102 | none |
| KR-127 | Use the menu bar and its shortcuts on a Mac | user | KR-095, KR-107, KR-089, KR-090 | none |
| KR-128 | Keep secrets out of logs, crash reports and window titles | technical | KR-095, KR-113, KR-086 | none |
| KR-129 | Demonstrate sharing with three people and five devices | technical | KR-097, KR-103, KR-101, KR-104, KR-126, KR-125 | none |
| KR-130 | Demonstrate that two groups on one device stay separate | technical | KR-109, KR-106, KR-119, KR-061 | none |
| KR-131 | Check all 54 screens on the Mac and on Windows | technical | KR-066, KR-067, KR-068, KR-091, KR-092, KR-121, KR-122, KR-123, KR-124, KR-118, KR-127, KR-128, KR-115, KR-126, KR-097, KR-103, KR-101, KR-109 | OA-2 |

### Phase 5: Desktop release gate

| Story | Title | Kind | Depends on | Owner action |
|---|---|---|---|---|
| KR-132 | Prepare the material for the external review | technical | KR-129, KR-130, KR-131, KR-063 | none |
| KR-133 | Have the design and code reviewed independently | technical | KR-132 | OA-5 |
| KR-134 | Resolve the findings of the review | technical | KR-133 | OA-5 |
| KR-135 | Decide the name before identifiers are registered | technical | KR-065 | OA-3 |
| KR-136 | Obtain permission for the relays or change the list | technical | KR-115 | OA-1 |
| KR-137 | Protect the release process of the apps | technical | KR-066, KR-064 | none |
| KR-138 | Sign and notarise the Mac app | technical | KR-135, KR-137 | OA-4 |
| KR-139 | Sign the Windows app and its installer | technical | KR-135, KR-137 | OA-4 |
| KR-140 | Install a verified update without losing data | user | KR-138, KR-139 | none |
| KR-141 | Rehearse the loss of the administering device | technical | KR-134, KR-140 | none |
| KR-142 | Publish the first release for Mac and Windows | user | KR-141, KR-136 | OA-1, OA-3, OA-4, OA-5 |

## 4. Owner actions and the stories that wait for them

| Action | Needed before | Stories |
|---|---|---|
| OA-1. Ask Tailscale for written permission to use its relays | First release, phase 5. Best asked before phase 2 | KR-136, KR-142 |
| OA-2. Provide an Apple Silicon Mac and a Windows PC for tests | Phase 0 | KR-001, KR-002, KR-003, KR-004, KR-005, KR-006, KR-007, KR-008, KR-048, KR-131 |
| OA-3. Have the name Krypton checked | Identifiers are registered, at the latest in phase 5 | KR-135, KR-142 |
| OA-4. Join the Apple Developer Program and obtain Windows code signing | Phase 5, possibly phase 4 | KR-072, KR-116, KR-138, KR-139, KR-142 |
| OA-5. Appoint an independent security reviewer | Phase 5 | KR-133, KR-134, KR-142 |
| OA-6. Provide an iPhone and an iPad | Phase 6 | none before phase 6 |

## 5. Questions and assumptions

No settled decision contradicts another one. The stories use these assumptions until the owner decides otherwise.

| No. | Question | Assumption | Stories |
|---|---|---|---|
| Q-01 | What is the module path, given that VD-16 says module names do not change? | `github.com/thanosa75/esync` (VD-02). VD-16 only says that the app name does not rename modules. | KR-011, KR-026, KR-065, KR-142 |
| Q-02 | Does the recovery kit hold a secret or a key pair? | The kit holds the secret. Every device knows only the public half derived from it. | KR-023, KR-029, KR-040, KR-042, KR-076, KR-111, KR-112, KR-121 |
| Q-03 | What stays usable while a group is locked? | The transport key and the session part of the group key, from the system key store. The entry part does not (SEC-V15). | KR-022, KR-027, KR-030, KR-071, KR-072, KR-073, KR-080, KR-086, KR-107 |
| Q-04 | Which keys change after a removal? | Removing a person or device from the group: vault keys and group key. Removing a person from one shared vault: only the key of that vault (SEC-V07). | KR-023, KR-038, KR-039, KR-079, KR-098, KR-101, KR-102 |
| Q-05 | Must the session cipher have 256 bits? | No. It may be AES-128-GCM (VD-08, GAP-16). Entries are encrypted with AES-256-GCM. | KR-007, KR-022, KR-028, KR-074 |
| Q-06 | How is the reader role enforced? | Other devices refuse records signed by a reader's device. A reader holds the vault key, so this is not an encryption limit. The administrator is the person with the administering device. | KR-031, KR-050, KR-058, KR-088, KR-092, KR-097, KR-098, KR-099, KR-100, KR-101, KR-123 |
| Q-07 | Is the six-digit check also used for local joins? | Yes. It is mandatory through the relay (SEC-V17), and WALKTHROUGH section 3 shows one process for both. | KR-023, KR-036, KR-047, KR-081, KR-084, KR-085, KR-100, KR-129 |
| Q-08 | Which times and sizes apply where the documents give none? | Joining code valid for 10 minutes, automatic lock after 5 minutes, clipboard cleared after 60 seconds, generated passwords of 20 characters. Deleted entries are kept without automatic removal (VD-18). | KR-004, KR-034, KR-035, KR-047, KR-081, KR-082, KR-083, KR-084, KR-087, KR-089, KR-091, KR-110 |
| Q-09 | Which Argon2id parameters are the minimum? | RFC 9106, second recommended option: 3 passes, 64 MiB, 4 lanes. Stored with the wrapped key. | KR-071, KR-118 |
| Q-10 | What happens after a wrong master password? | A message. Data does not change. There is no lockout or erasure. | KR-071, KR-078, KR-118 |
| Q-11 | What happens with a mistyped or wrong recovery kit, or a full disk? | The operation is refused with a message, and earlier data stays intact. | KR-053, KR-055, KR-070, KR-077, KR-111, KR-112, KR-113, KR-119, KR-120, KR-121, KR-122, KR-124, KR-141 |
| Q-12 | Which CSV formats can be imported? | A file with a header row. The user assigns the columns. Lines that cannot be read are listed. | KR-124 |
| Q-13 | Which Windows version is the minimum? | Windows 11, to be confirmed in phase 0. | KR-001, KR-066, KR-073, KR-083, KR-117, KR-131, KR-139 |
| Q-14 | What does "the same Mac layout" mean? | The same positions and sizes of everything the app draws. Window corners, buttons, menus and system dialogs may differ. | KR-005, KR-069, KR-131 |
| Q-15 | Which phase applies when documents differ (VD-05, VD-07, GAP-14, GAP-33, GAP-35)? | GAPS section 0 and README section 6. | order of phases, coverage tables |
| Q-16 | What can a member's own recovery kit do? | Open the backup of that member's personal vault. It cannot appoint an administering device. | KR-122 |
| Q-17 | Screens 1.11 and 4.6 cite the decision VD-07. Which requirements apply? | SEC-V19 and VLT-09 for 1.11, SEC-V16 for 4.6. | KR-040, KR-042 |
| Q-18 | When is SQLite checked on macOS and Windows? | In phase 0 (VD-10), although README section 6 does not list it. | KR-009, KR-070 |
| Q-19 | Which parts of PLT-06 belong to the first release? | Keyboard and screen reader. Touch and phone screens belong to phase 6. | KR-069, KR-131 |
| Q-20 | How long does the app wait after a relay refuses it? | 1 second, doubled after each refusal up to 5 minutes, with random variation. | KR-024, KR-044, KR-049, KR-080, KR-115, KR-129, KR-130 |
| Q-21 | Where do `peer` and `replica` live? | In the folder `sync/`, module `github.com/thanosa75/esync/sync`, tags `sync/v0.x.y`. | KR-026, KR-064 |
| Q-22 | Is the optional new scan after a removal (VD-19) in the first release? | No. New keys arrive automatically. | KR-023, KR-039 |
| Q-23 | When does leaving a group take effect? | Data on the device is deleted at once. The member list and keys change when the administering device signs the removal. | KR-023, KR-038 |
| Q-24 | How does a device that was offline receive new keys? | The old group key and relay address stay until all remaining devices have confirmed the new key. A session under the old key carries only the member list and wrapped keys. A removed device receives only the notice of its removal. | KR-023, KR-039, KR-059 |
| Q-25 | Can a device outside the group use the recovery kit? | Only together with the backup file. | KR-023, KR-042 |
| Q-26 | What if the recovery kit is used twice at the same time? | The change with the lower SHA-256 hash wins. The other device is told. | KR-023, KR-041 |
| Q-27 | Which records of a removed device remain valid? | Those up to the last record number named in the signed removal. The same rule applies when an editor becomes a reader. | KR-023, KR-038, KR-050, KR-058, KR-059 |
| Q-28 | How many devices sync at once? | At most 3 sessions for each group. Devices seen most often in the last 7 days come first. | KR-060 |
| Q-29 | How much may the app ask of a public relay? | Trial: 3 regions, 10 MiB in total, one connection per device per minute. App: 256 KiB per second for each group. | KR-008, KR-024, KR-044 |
| Q-30 | How does a locked device receive new keys? | Each device has two receiving key pairs. One works while locked, for the new session part. The other works only while open, for the group key and vault keys. | KR-022, KR-027, KR-039 |
| Q-31 | Which values apply where only the design canvas gives them? | The canvas is the approved screen design (VD-42). Where it contradicts a written rule, the rule applies until the owner decides. Used from it: master password of at least 12 characters; lock after 2, 5, 15 or 60 minutes; clear after 30, 60 or 120 seconds. Its texts about 30 days in Recently Deleted (screens 2.9 and 2.11) contradict VD-18 and are not used. | KR-076, KR-086, KR-087, KR-089, KR-090, KR-091, KR-104, KR-105, KR-110, KR-118, KR-127 |
| Q-32 | May the check of the recovery kit be postponed? | Yes. Until it succeeds, the recovery key stays on the device, encrypted under the master password. The kit may be saved as a PDF file. | KR-076, KR-111, KR-113, KR-114, KR-122 |
| Q-33 | What does a group backup contain? | The member list, all shared vaults and the personal vault of the administrator. Restoring never replaces a newer value. | KR-112, KR-119, KR-120, KR-121, KR-123, KR-141 |
| Q-34 | Is there one administering device for each group or for each shared vault? | One for each group. GAP-14 says "per shared vault". It belongs to every shared vault, and access is set for each vault. | KR-079, KR-098, KR-099, KR-100, KR-101, KR-121, KR-123 |
| Q-35 | Can a lost recovery kit be replaced? | No, because the old kit must be entered. The way out is a new group. | KR-113, KR-114 |
| Q-36 | Who sets the address of the relay list? | It is part of the signed group settings. A joining device enters an address other than the default by hand. | KR-115, KR-136 |
| Q-37 | Is the Apple membership needed before phase 5? | Only if phase 0 finds that Touch ID or the Mac key store needs a Developer ID signature. Then it is needed before phase 4. | KR-072, KR-116, KR-138 |
| Q-38 | What does a leaving device tell the group? | It tries for 10 seconds to send a signed notice. The administrator then confirms the removal. | KR-126 |
| Q-39 | After the management moves, may the group kit still open older group backups with the personal vault of the former administrator? | Yes, and screen 4.6 says so before the move. This is a limit of VLT-19: the app cannot change files that were saved earlier. The former administrator can delete them. | KR-123 |
| Q-40 | Who replaces the key of a personal vault when a device of that person is removed? | Another device of the same person, at its next sync. The administering device must not hold that key (VD-17, GAP-54). If the person has no other device, the key is not replaced and the vault can only be restored from their own backup. | KR-039, KR-079, KR-102 |
| Q-41 | SEC-V17 says that the administrator confirms the six-digit number. Who confirms it when members add their own further devices? | The member, on the device that shows the code (VD-07). The administrator confirms it for new people. | KR-036, KR-085 |

## 6. Demonstration of the exit checks

| Phase | Part of the exit check | Story |
|---|---|---|
| 0 | A small Wails app on a Mac and a Windows PC that calls Go | KR-001 |
| 0 | Uses the system key store | KR-002 |
| 0 | Uses Touch ID or Windows Hello | KR-003 |
| 0 | The clipboard options | KR-004 |
| 0 | The same Mac layout on macOS 13 and 26 | KR-005 |
| 0 | Discovery and local network permission on both systems | KR-006 |
| 0 | Post-quantum session between a Mac and a PC on the same network | KR-007 |
| 0 | A post-quantum session through a relay from Tailscale's list from two different networks; the result records whether the relays accept the app and at what rate | KR-008 |
| 1 | CI running make ci; existing tests pass | KR-010 |
| 1 | Module path | KR-011 |
| 1 | CLI moved onto `transfer`; `main` imports only `transfer` for file copying; existing tests pass | KR-018 |
| 1 | An external sample program sends and receives a tree, and cancels cleanly | KR-020 |
| 2 | Tests refuse a wrong device and tampering | KR-028 |
| 2 | Tests refuse a wrong group key | KR-030 |
| 2 | Tests refuse a reused or expired code | KR-034 |
| 2 | A device joins locally; tests refuse an unapproved join | KR-035 |
| 2 | After recovery, changes signed by the lost administering device are refused | KR-042 |
| 2 | Tests refuse tampering | KR-043 |
| 2 | Devices of a group still meet when their first region is unreachable | KR-046 |
| 2 | A device joins through the relay | KR-047 |
| 3 | Randomised tests with 25 simulated devices: all converge after any order, loss or repetition of exchanges, including through intermediaries, after a network split and with wrong clocks | KR-062 |
| 4 | Encryption at rest | KR-070 |
| 4 | Encryption at rest | KR-074 |
| 4 | One-time codes match the RFC 6238 test vectors | KR-093 |
| 4 | A shared vault with three people and at least five devices (Macs and PCs, some simulated) handles a three-way conflict, relayed edits and member removal | KR-129 |
| 4 | With two groups on one device, tests confirm that no record or key of one group reaches a device that is only in the other | KR-130 |
| 4 | The 54 screens on both systems; the core is also compiled for iOS in CI | KR-131 |
| 5 | Review findings resolved | KR-134 |
| 5 | Signed builds (Mac) | KR-138 |
| 5 | Signed builds (Windows) | KR-139 |
| 5 | Restore from backup and recovery kit demonstrated on both systems | KR-141 |
| 5 | First release: Mac and Windows | KR-142 |

## 7. Coverage of the requirements

| Requirement | Stories |
|---|---|
| LIB-01 | KR-011, KR-017, KR-020, KR-021, KR-026, KR-064 |
| LIB-02 | KR-013, KR-014, KR-015, KR-017, KR-027, KR-028, KR-064 |
| LIB-03 | KR-012, KR-017, KR-020, KR-028 |
| LIB-04 | KR-013, KR-014, KR-017 |
| LIB-05 | KR-014, KR-016, KR-017, KR-028 |
| LIB-06 | KR-018 |
| LIB-07 | KR-019, KR-026, KR-053 |
| LIB-08 | KR-021, KR-064 |
| VLT-01 | KR-075, KR-077, KR-087, KR-088, KR-090, KR-091 |
| VLT-02 | KR-089 |
| VLT-03 | KR-098, KR-099, KR-100, KR-102, KR-126, KR-129 |
| VLT-04 | KR-104 |
| VLT-05 | KR-058, KR-098, KR-099, KR-100, KR-101, KR-102 |
| VLT-06 | KR-103, KR-129 |
| VLT-07 | KR-075, KR-092 |
| VLT-08 | KR-112, KR-119, KR-120, KR-124 |
| VLT-09 | KR-111, KR-113, KR-114, KR-120, KR-121, KR-141 |
| VLT-10 | KR-093, KR-094, KR-095, KR-124, KR-127 |
| VLT-11 | KR-095 |
| VLT-12 | KR-093, KR-094, later (phase 6) |
| VLT-13 | KR-076, KR-086, KR-105, KR-106, KR-114, KR-123 |
| VLT-14 | KR-108 |
| VLT-15 | KR-109, KR-130 |
| VLT-16 | KR-126, KR-130 |
| VLT-17 | KR-111, KR-112, KR-119, KR-120, KR-122, KR-141 |
| VLT-18 | KR-107, KR-116, KR-117, KR-130 |
| VLT-19 | KR-112, KR-122, KR-141 |
| SYN-01 | KR-050, KR-054, KR-057, KR-059, KR-062, KR-080, KR-086, KR-129 |
| SYN-02 | KR-053, KR-070, KR-075, KR-080, KR-125, KR-140 |
| SYN-03 | KR-050, KR-057, KR-091, KR-096, KR-097, KR-129 |
| SYN-04 | KR-050, KR-052, KR-057, KR-075, KR-096 |
| SYN-05 | KR-050, KR-053, KR-055, KR-062, KR-080, later (phase 6) |
| SYN-06 | KR-050, KR-052, KR-056, KR-125 |
| SYN-07 | KR-054, KR-056, KR-098, KR-125 |
| SYN-08 | KR-054, KR-072, KR-073, KR-080, KR-107, later (phase 6) |
| SYN-09 | KR-054, KR-059, KR-062, KR-080, KR-129 |
| SYN-10 | KR-023, KR-031, KR-032, KR-035, KR-037, KR-079, KR-086 |
| SYN-11 | KR-023, KR-031, KR-032, KR-037, KR-054, KR-060, KR-062, KR-080, KR-129 |
| SYN-12 | KR-050, KR-055, KR-063, KR-096, later (phase 6) |
| SYN-13 | KR-022, KR-033, KR-125 |
| SYN-14 | KR-050, KR-052, KR-057, KR-062, KR-096, KR-097, KR-129 |
| NET-01 | KR-027, KR-028, KR-032, KR-048, KR-080 |
| NET-02 | KR-043, KR-049, KR-080, later (phase 6) |
| NET-03 | KR-043 |
| NET-04 | later (phase 7) |
| NET-05 | KR-024, KR-046, KR-049, KR-055, KR-080, KR-125, later (phase 6, 7) |
| NET-06 | KR-024, KR-043, KR-047 |
| NET-07 | KR-045, KR-048, KR-049, KR-115, KR-136 |
| NET-08 | KR-024, KR-039, KR-043 |
| NET-09 | KR-047, KR-081, KR-100, later (phase 6) |
| NET-10 | KR-023, KR-024, KR-034, KR-035, KR-047, KR-084 |
| NET-11 | KR-024, KR-043, KR-045, KR-061, KR-105, KR-106, KR-115, KR-130 |
| NET-12 | KR-024, KR-045, KR-115, KR-136 |
| NET-13 | KR-024, KR-046, KR-115 |
| NET-14 | KR-024, KR-043, KR-044, KR-060, KR-115, KR-136 |
| SEC-V01 | KR-022, KR-028, KR-035, KR-039, KR-079, KR-112 |
| SEC-V02 | KR-022, KR-027, KR-031, KR-050, KR-052, KR-058, KR-071 |
| SEC-V03 | KR-070, KR-074 |
| SEC-V04 | KR-022, KR-028, KR-031, KR-050, KR-052, KR-070, KR-074 |
| SEC-V05 | KR-071, KR-076, KR-078, KR-086, KR-105, KR-107, KR-116, KR-117, KR-118, later (phase 6) |
| SEC-V06 | KR-023, KR-034, KR-035, KR-036, KR-037, KR-081, KR-084, KR-085, KR-106, later (phase 6) |
| SEC-V07 | KR-023, KR-032, KR-038, KR-039, KR-042, KR-054, KR-059, KR-079, KR-086, KR-101, KR-102, KR-121, KR-129 |
| SEC-V08 | KR-078, KR-107, KR-110 |
| SEC-V09 | KR-027, KR-029, KR-034, KR-128 |
| SEC-V10 | KR-077, KR-087, KR-088, KR-092, KR-093, KR-094, KR-095 |
| SEC-V11 | KR-082, KR-083, KR-087, KR-095, KR-110, later (phase 6) |
| SEC-V12 | KR-068, KR-131, KR-138, KR-139 |
| SEC-V13 | KR-132, KR-133, KR-134, KR-141, KR-142, later (phase 6) |
| SEC-V14 | KR-022, KR-027, KR-029, KR-030, KR-071, KR-072, KR-073, KR-074, KR-076, KR-079, later (phase 6) |
| SEC-V15 | KR-022, KR-029, KR-030, KR-071, KR-072, KR-073, KR-074, KR-078, later (phase 6) |
| SEC-V16 | KR-023, KR-029, KR-031, KR-035, KR-037, KR-038, KR-040, KR-041, KR-042, KR-058, KR-076, KR-085, KR-099, KR-100, KR-101, KR-102, KR-121, KR-123, KR-126 |
| SEC-V17 | KR-023, KR-036, KR-047, KR-085 |
| SEC-V18 | KR-022, KR-027, KR-029, KR-042, KR-061, KR-070, KR-074, KR-079, KR-080, KR-099, KR-105, KR-106, KR-112, KR-122, KR-130 |
| SEC-V19 | KR-023, KR-029, KR-041, KR-042, KR-111, KR-113, KR-121, KR-123, KR-141 |
| PLT-01 | KR-001, KR-066, KR-129, KR-131, KR-138, KR-139, KR-142, later (phase 6) |
| PLT-02 | KR-001, KR-065 |
| PLT-03 | later (phase 6) |
| PLT-04 | KR-065 |
| PLT-05 | KR-137, KR-138, KR-139, KR-140, KR-142, later (phase 6) |
| PLT-06 | KR-069, KR-127, KR-131, later (phase 6) |
| PLT-07 | KR-005, KR-069, KR-131 |
| PLT-08 | KR-067 |

## 8. Coverage of the gaps

| Gap | State | Stories |
|---|---|---|
| GAP-01 | Rule fixed, work planned | KR-011, KR-017, KR-020, KR-064 |
| GAP-02 | Closed | no work: closed |
| GAP-03 | Rule fixed, work planned | KR-012 |
| GAP-04 | Rule fixed, work planned | KR-015 |
| GAP-05 | Rule fixed, work planned | KR-016 |
| GAP-06 | Rule fixed, work planned | KR-013, KR-014 |
| GAP-07 | Rule fixed, work planned | KR-010, KR-021 |
| GAP-08 | Accepted limit | no work: accepted limit (VD-11) |
| GAP-09 | Rule fixed, work planned | KR-050, KR-051, KR-052, KR-053, KR-054, KR-055, KR-056, KR-058, KR-059, KR-062, KR-129 |
| GAP-10 | Rule fixed, work planned | KR-022, KR-027, KR-028, KR-035 |
| GAP-11 | Rule fixed, work planned | KR-024, KR-048, KR-049 |
| GAP-12 | Rule fixed, work planned | KR-024, KR-043, KR-046, KR-049, later (phase 7) |
| GAP-13 | Rule fixed, work planned | KR-050, KR-063, later (phase 6) |
| GAP-14 | Rule fixed, work planned | KR-023, KR-029, KR-031, KR-040, KR-042 |
| GAP-15 | Rule fixed, work planned | KR-022, KR-028 |
| GAP-16 | Accepted limit | no work: accepted limit (VD-08) |
| GAP-17 | Accepted limit | KR-027, KR-071, KR-128 |
| GAP-18 | Rule fixed, work planned | KR-027, KR-029, KR-039, KR-071, KR-072, KR-073, later (phase 6) |
| GAP-19 | Needs an owner action | KR-137, KR-138, KR-139, KR-140, KR-142, later (phase 6) |
| GAP-20 | Needs an owner action | KR-132, KR-133, KR-134, KR-142, later (phase 6) |
| GAP-21 | Rule fixed, work planned | later (phase 6) |
| GAP-22 | Needs an owner action | later (phase 6) |
| GAP-23 | Rule fixed, work planned | later (phase 6) |
| GAP-24 | Rule fixed, work planned | later (phase 6) |
| GAP-25 | Rule fixed, work planned | later (phase 8) |
| GAP-26 | Rule fixed, work planned | later (phase 6) |
| GAP-27 | Rule fixed, work planned | later (phase 6) |
| GAP-28 | Rule fixed, work planned | KR-004, KR-082, KR-083, later (phase 6) |
| GAP-29 | Rule fixed, work planned | KR-066 |
| GAP-30 | Rule fixed, work planned | KR-023, KR-031, KR-032, KR-035, KR-037, KR-129 |
| GAP-31 | Rule fixed, work planned | KR-023, KR-032, KR-038, KR-039, KR-059, KR-102 |
| GAP-32 | Rule fixed, work planned | KR-060, KR-062, KR-080 |
| GAP-33 | Rule fixed, work planned | KR-033, KR-050, KR-052, KR-057 |
| GAP-34 | Rule fixed, work planned | KR-022, KR-025, KR-030 |
| GAP-35 | Rule fixed, work planned | KR-023, KR-034, KR-035, KR-047, KR-084, later (phase 6) |
| GAP-36 | Needs an owner action | KR-008, KR-044, KR-045, KR-115, KR-136, KR-142 |
| GAP-37 | Rule fixed, work planned | KR-024, KR-043 |
| GAP-38 | Rule fixed, work planned | KR-008, KR-026, KR-043, KR-064 |
| GAP-39 | Rule fixed, work planned | later (phase 7) |
| GAP-40 | Rule fixed, work planned | KR-024, KR-047 |
| GAP-41 | Rule fixed, work planned | KR-023, KR-025, KR-029, KR-041, KR-042, KR-121, KR-141 |
| GAP-42 | Rule fixed, work planned | KR-005, KR-069 |
| GAP-43 | Rule fixed, work planned | KR-094, later (phase 6) |
| GAP-44 | Accepted limit | KR-094 |
| GAP-45 | Rule fixed, work planned | KR-125 |
| GAP-46 | Rule fixed, work planned | KR-093 |
| GAP-47 | Rule fixed, work planned | KR-050, KR-053, KR-061, KR-070, KR-080, KR-105, KR-106, KR-130 |
| GAP-48 | Accepted limit | KR-109 |
| GAP-49 | Accepted limit | KR-115 |
| GAP-50 | Rule fixed, work planned | KR-111, KR-113, KR-114, KR-141 |
| GAP-51 | Accepted limit | KR-102, KR-103, KR-126 |
| GAP-52 | Needs an owner action | KR-065, KR-135, KR-142 |
| GAP-53 | Accepted limit | KR-076, KR-086, KR-105, KR-116, KR-117, KR-118 |
| GAP-54 | Rule fixed, work planned | KR-122, KR-141 |

Where accepted limits are told to the user: GAP-17 in KR-128, GAP-44 in KR-094, GAP-48 in KR-109, GAP-49 in KR-115, GAP-51 in KR-102, KR-103 and KR-126, GAP-53 in KR-076, KR-086, KR-105 and KR-118.

## 9. Coverage of the screens

The table has the 54 screens of the Checklist page of the [approved design](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea). Every screen is also checked on both systems by KR-131.

| Screen | Name | Mac | Windows |
|---|---|---|---|
| 1.1 | Welcome | KR-076 | KR-076 |
| 1.2 | Name your first group | KR-076 | KR-076 |
| 1.3 | Create master password | KR-076, KR-116 | KR-076, KR-117 |
| 1.4 | Print recovery kit | KR-111, KR-122 | KR-111, KR-122 |
| 1.5 | Check recovery kit | KR-113, KR-122 | KR-113, KR-122 |
| 1.6 | Join: scan or paste code | KR-081, KR-115 | KR-081, KR-115 |
| 1.7 | Join: compare numbers | KR-085 | KR-085 |
| 1.8 | Join: create master password | KR-086, KR-106 | KR-086, KR-106 |
| 1.9 | Join: receiving passwords | KR-086 | KR-086 |
| 1.10 | Join: stopped | KR-085 | KR-085 |
| 1.11 | Use the recovery kit | KR-121 | KR-121 |
| 1.12 | Locked | KR-078, KR-107, KR-116 | KR-078, KR-107, KR-117 |
| 2.1 | Password list | KR-077, KR-090, KR-095, KR-108, KR-127 | KR-077, KR-090, KR-095, KR-108 |
| 2.2 | Entry with one-time code | KR-087, KR-095, KR-127 | KR-087, KR-095 |
| 2.3 | After Copy Password: Copy Code | KR-095 | KR-095 |
| 2.4 | New password with code setup | KR-077, KR-088, KR-089, KR-094 | KR-077, KR-088, KR-089, KR-094 |
| 2.5 | Edit password | KR-088, KR-089, KR-094 | KR-088, KR-089, KR-094 |
| 2.6 | Two versions | KR-097 | KR-097 |
| 2.7 | No passwords yet | KR-077, KR-124 | KR-077, KR-124 |
| 2.8 | No search results | KR-090 | KR-090 |
| 2.9 | Delete password | KR-091 | KR-091 |
| 2.10 | Previous passwords | KR-092 | KR-092 |
| 2.11 | Recently deleted | KR-091 | KR-091 |
| 3.1 | People, devices and vaults | KR-098 | KR-098 |
| 3.2 | Add: who is it for | KR-084, KR-100 | KR-084, KR-100 |
| 3.3 | Add: joining code | KR-084, KR-100 | KR-084, KR-100 |
| 3.4 | Add: compare numbers | KR-085, KR-100 | KR-085, KR-100 |
| 3.5 | Add: done | KR-086, KR-100 | KR-086, KR-100 |
| 3.6 | Add: stopped | KR-085 | KR-085 |
| 3.7 | What a person can see | KR-101, KR-102 | KR-101, KR-102 |
| 3.8 | Remove device | KR-102 | KR-102 |
| 3.9 | Passwords to change | KR-103 | KR-103 |
| 3.10 | New shared vault | KR-099 | KR-099 |
| 3.11 | Who can use a vault | KR-101 | KR-101 |
| 4.1 | Settings | KR-110, KR-115, KR-128 | KR-110, KR-115, KR-128 |
| 4.2 | Change the master password of a group | KR-118 | KR-118 |
| 4.3 | Import passwords | KR-124 | KR-124 |
| 4.4 | Backup | KR-119, KR-122 | KR-119, KR-122 |
| 4.5 | Restore a backup | KR-120, KR-122 | KR-120, KR-122 |
| 4.6 | Move group management | KR-123 | KR-123 |
| 4.7 | Sync status and clock warning | KR-125 | KR-125 |
| 5.1 | Add a group: new or join | KR-105 | KR-105 |
| 5.2 | New group | KR-105 | KR-105 |
| 5.3 | New group: create its master password | KR-105 | KR-105 |
| 5.4 | Join another group | KR-106 | KR-106 |
| 5.5 | Passwords of one group | KR-108 | KR-108 |
| 5.6 | One group open, one locked | KR-107 | KR-107 |
| 5.7 | Unlock a locked group | KR-107, KR-116 | KR-107, KR-117 |
| 5.8 | Settings of a group you manage | KR-114, KR-115, KR-116 | KR-114, KR-115, KR-117 |
| 5.9 | Settings of a group someone else manages | KR-114, KR-115, KR-122 | KR-114, KR-115, KR-122 |
| 5.10 | People in a group someone else manages | KR-098 | KR-098 |
| 5.11 | Move or copy, with warning | KR-104, KR-109 | KR-104, KR-109 |
| 5.12 | Leave a group | KR-126 | KR-126 |
| 5.13 | Removed from a group | KR-126 | KR-126 |
