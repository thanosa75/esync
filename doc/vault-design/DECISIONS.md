# Decisions requested

Status: **VD-01 and the points in section 0 settled; all others open**, 2026-12-23. Reply with "accept all" or list the exceptions by number.
*Blocking* means that work in the named phase cannot start without an answer.

## 0. Settled by the owner on 2026-12-23

| ID | Decision |
|---|---|
| VD-01 | The transfer engine becomes a library and the `esync` command uses it. The vault gets its own, more granular sync (`peer`, `replica`). |
| VD-20 | Sync is multi-way among 6 to 20 devices, which are not all connected to each other at all times. |
| VD-21 | Each device uses its own key pairs and a shared key. |
| VD-22 | Records carry timestamps, and devices check their clocks against each other. |

## 1. Blocking

| ID | Question | Recommendation | Alternative and its consequence | Blocks |
|---|---|---|---|---|
| VD-02 | Module path and licence | `github.com/thanosa75/esync`, Apache-2.0 (includes a patent grant) | MIT is shorter, without an explicit patent grant. No licence prevents reuse by others. | 1 |
| VD-03 | What if Wails fails the iPhone trial? | Keep Wails on macOS and Windows; write a SwiftUI shell over the same Go core | Wait for Wails to stabilise iOS, with no known date. Or build all shells natively and drop Wails. | 5 |
| VD-04 | Must sync work away from home in v1? | No. Same network in v1; design records so that an always-on carrier can hold ciphertext later | Yes: a carrier becomes part of v1 and someone must run it. A home VPN with a manual address also works without new code. | 3 |
| VD-05 | What does "link entries" mean? | Move an entry into a shared vault | Share individual entries with chosen people. This needs a key and member list per entry and a more complex interface. | 3 |
| VD-06 | Is iOS AutoFill required for v1? | No, but it is the first item after v1, and storage is prepared for it | Yes: adds a Swift extension to v1. Better adoption, larger iOS work. | 5 |
| VD-07 | Who manages a shared vault? | One administering device adds people, removes people or devices, and changes the key. It is transferable and has a printed recovery kit. Members add their own further devices from a device they already have. All other edits and sync work without it. | Several administrators. Requires rules for conflicting offline membership changes. | 3 |

## 2. Recommended defaults, not blocking

| ID | Question | Recommendation | Reason |
|---|---|---|---|
| VD-08 | Session protocol | Standard TLS 1.3 with pinned ML-DSA-65 certificates | Avoids custom handshake code. The session cipher may be AES-128-GCM, but entries inside use AES-256-GCM (GAP-16). |
| VD-09 | Signatures | ML-DSA-65 alone, with a version field | Hybrid Ed25519 + ML-DSA-65 protects against a flaw in the newer algorithm at the cost of 64 bytes and more code. A reviewer may prefer it. |
| VD-10 | Local storage | SQLite through `modernc.org/sqlite` in the vault module only | Tested crash recovery without a separate C library. Its behaviour on iOS is to be checked in phase 0. |
| VD-11 | Does `transfer` support Windows? | Not in this work | The vault does not use it. `DEF-05` stays deferred. |
| VD-12 | Upgrade the CLI handshake to post-quantum? | Later, as protocol version 3 | It breaks compatibility and does not affect the vault. The pairing secret already protects recorded traffic unless the code leaks. |
| VD-13 | Repository | One repository, with the vault as a nested module | `replica` and the vault will change together at first. |
| VD-14 | Interface technology | TypeScript with Svelte | Small output and an existing Wails template. React is equally possible if preferred. |
| VD-15 | Distribution | TestFlight during testing; decide on the App Store at phase 6 | Avoids store review during development. |
| VD-16 | Product name | "esync vault" as a working name | Needed before app identifiers are registered. |
| VD-17 | May a family device carry vaults its owner cannot open? | Not in v1; only devices of a vault's members carry it | Simpler, and hides activity in personal vaults. Consequence: a person with only a phone and tablet must open both to sync a personal vault. |
| VD-18 | When does an absent device stop holding back history cleanup? | After 90 days. On return it receives a fresh copy, and its unsent edits are merged | Among up to 20 devices, one forgotten in a drawer is likely. |
| VD-19 | How do devices get a new family key after a removal? | Automatically, with an optional new scan | Scanning up to 20 devices after each removal is laborious. A scan adds protection that does not depend on public-key algorithms. |
| VD-23 | Which code is used for joining? | The existing pairing code, 47 characters or more, as QR and text | Its 128-bit secret is sufficient for a single-use code, and it is implemented and tested. A longer word-based code would be easier to read aloud but adds a word list and no needed strength. |
| VD-24 | Which value is current after independent edits to one field? | The latest timestamp; the others are kept and flagged | Discarding older values is simpler, but a wrong clock could then lose a valid password. |

## 3. Changes to existing project rules

Accepting this plan changes these statements in `doc/ARCHITECTURE.md`, `doc/INITIAL_REQS.md` and `AGENTS.md`:

- §17 "nothing imports `sender` or `receiver` except `main`" becomes "except `transfer`".
- `NG-01`, `NG-02`, `CON-02`, `CON-03` and `CON-05` are marked as applying to the CLI only.
- `DEF-01` points to the `replica` specification.
- "Only dependency `golang.org/x/text`" continues to hold for the library module, not for `apps/vault`.

## 4. After approval

1. Record the answers in this file with the date.
2. Run phase 0 and add its results here.
3. Write the detailed `peer` and `replica` specifications (message formats, key schedule, test vectors) for review before coding them.
