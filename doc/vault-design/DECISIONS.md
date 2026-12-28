# Decisions requested

Status: **VD-01 and the points in section 0 settled; all others open**, 2026-12-28. Reply with "accept all" or list the exceptions by number.
*Blocking* means that work in the named phase cannot start without an answer.

## 0. Settled by the owner

VD-16, VD-35 to VD-37 and VD-39 were settled on 2026-12-28, VD-31 to VD-34 on 2026-12-27, the others on 2026-12-23.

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

## 1. Blocking

| ID | Question | Recommendation | Alternative and its consequence | Blocks |
|---|---|---|---|---|
| VD-02 | Module path and licence | `github.com/thanosa75/esync`, Apache-2.0 (includes a patent grant) | MIT is shorter, without an explicit patent grant. No licence prevents reuse by others. | 1 |
| VD-03 | What if Wails fails the iPhone trial? | Keep Wails on macOS and Windows; write a SwiftUI shell over the same Go core | Wait for a later Wails release that fixes the fault, with no known date. Or build all shells natively and drop Wails. | 5 |
| VD-05 | What does "link entries" mean? | Move an entry into a shared vault | Share individual entries with chosen people. This needs a key and member list per entry and a more complex interface. | 3 |
| VD-06 | Is iOS AutoFill required for v1? | No, but it is the first item after v1, and storage is prepared for it | Yes: adds a Swift extension to v1. Better adoption, larger iOS work. | 5 |
| VD-07 | Who manages a shared vault? | One administering device adds people, removes people or devices, and changes the key. It is transferable and has a printed recovery kit. Members add their own further devices from a device they already have. All other edits and sync work without it. | Several administrators. Requires rules for conflicting offline membership changes. | 3 |
| VD-25 | Who runs the relay? | The owner, on one small public server. The address is configurable, so another group can run its own | No own server: every device installs Tailscale and the vault uses those addresses. This removes the relay work and adds a second app and an outside account. Whether Tailscale's public relays may serve other apps is NOT VERIFIED, so the plan does not rely on them. | 0 |

## 2. Recommended defaults, not blocking

| ID | Question | Recommendation | Reason |
|---|---|---|---|
| VD-08 | Session protocol | QUIC with standard TLS 1.3 and pinned ML-DSA-65 certificates | One protocol for local, direct and relayed paths, without custom handshake code. The session cipher may be AES-128-GCM, but entries inside use AES-256-GCM (GAP-16). |
| VD-09 | Signatures | ML-DSA-65 alone, with a version field | Hybrid Ed25519 + ML-DSA-65 protects against a flaw in the newer algorithm at the cost of 64 bytes and more code. A reviewer may prefer it. |
| VD-10 | Local storage | SQLite through `modernc.org/sqlite` in the vault module only | Tested crash recovery without a separate C library. Its behaviour on iOS is to be checked in phase 0. |
| VD-11 | Does `transfer` support Windows? | Not in this work | The vault does not use it. `DEF-05` stays deferred. |
| VD-12 | Upgrade the CLI handshake to post-quantum? | Later, as protocol version 3 | It breaks compatibility and does not affect the vault. The pairing secret already protects recorded traffic unless the code leaks. |
| VD-13 | Repository | One repository, with the vault as a nested module | `replica` and the vault will change together at first. |
| VD-14 | Interface technology | TypeScript with Svelte | Small output and an existing Wails template. React is equally possible if preferred. |
| VD-15 | Distribution | TestFlight during testing; decide on the App Store at phase 6 | Avoids store review during development. |
| VD-17 | May a device carry vaults its owner cannot open? | Not in v1; only devices of a vault's members carry it | Simpler, and hides activity in personal vaults. Consequence: a person with only a phone and tablet must open both to sync a personal vault. |
| VD-18 | When does an absent device stop holding back history cleanup? | After 90 days. On return it receives a fresh copy, and its unsent edits are merged | Among up to 20 devices, one forgotten in a drawer is likely. |
| VD-19 | How do devices get a new group key after a removal? | Automatically, with an optional new scan | Scanning up to 20 devices after each removal is laborious. A scan adds protection that does not depend on public-key algorithms. |
| VD-23 | Which code is used for joining? | The existing pairing code, 47 characters or more, as QR and text | Its 128-bit secret is sufficient for a single-use code, and it is implemented and tested. A longer word-based code would be easier to read aloud but adds a word list and no needed strength. |
| VD-24 | Which value is current after independent edits to one field? | The latest timestamp; the others are kept and flagged | Discarding older values is simpler, but a wrong clock could then lose a valid password. |
| VD-26 | When are direct connections built? | After the relay works on all platforms (phase 5b), not a condition for release | The relay is needed in every case, because hole punching does not always succeed. Records are small. |
| VD-27 | Should the relay store records for offline devices? | Not in v1 | One Mac or PC left on gives the same result. Storage adds quotas, deletion rules and more metadata on the server. |
| VD-29 | Relay technology | DERP, not TURN | One service provides both contact and forwarding, over HTTPS, with a Go implementation. TURN is a formal standard but needs a second service for contact. |
| VD-30 | Is there a group key pair as well as the shared group key? | Yes, for administration only, held by the administering device and the recovery kit | It proves who may change the group and makes replacement of a lost administering device possible. |
| VD-38 | What is a set of people called? | "Group", with a name chosen by the user | "Family" does not fit an office. "Vault" is already the name of a container inside it. |

## 3. Changes to existing project rules

Accepting this plan changes these statements in `doc/ARCHITECTURE.md`, `doc/INITIAL_REQS.md` and `AGENTS.md`:

- §17 "nothing imports `sender` or `receiver` except `main`" becomes "except `transfer`".
- `NG-01`, `NG-02`, `NG-04`, `CON-02`, `CON-03` and `CON-05` are marked as applying to the CLI only.
- `DEF-01` points to the `replica` specification.
- "Only dependency `golang.org/x/text`" continues to hold for the module containing `transfer`. `peer` with `replica`, the relay and `apps/vault` are separate modules.

## 4. After approval

1. Record the answers in this file with the date.
2. Run phase 0 and add its results here.
3. Write the detailed `peer` and `replica` specifications (message formats, key schedule, test vectors) for review before coding them.
