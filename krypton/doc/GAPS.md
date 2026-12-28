# Gaps between the current code and the goals

Status: **every gap has a rule; none is implemented**, 2026-12-28, against `main` at `d7d144c`.
Size compares scope only: **S** a contained change, **M** several files, **L** a new subsystem.

## 0. State of every gap

All 54 gaps have a rule and, where work is needed, a phase. 40 are planned work, 8 are limits that the design accepts,
5 also need an action by the owner ([DECISIONS.md](DECISIONS.md), section 2) and 1 is closed. The planned work is not done: the vault code does not exist yet.
The phases are those of [README.md](README.md), section 6. The stories for each gap are listed in [stories/README.md](stories/README.md), section 8.

| Gap | State | Phase |
|---|---|---|
| GAP-01 | Rule fixed, work planned | 1 |
| GAP-02 | Closed | Done |
| GAP-03 | Rule fixed, work planned | 1 |
| GAP-04 | Rule fixed, work planned | 1 |
| GAP-05 | Rule fixed, work planned | 1 |
| GAP-06 | Rule fixed, work planned | 1 |
| GAP-07 | Rule fixed, work planned | 1 |
| GAP-08 | Accepted limit | None. `transfer` does not support Windows (VD-11) |
| GAP-09 | Rule fixed, work planned | 3 |
| GAP-10 | Rule fixed, work planned | 2 |
| GAP-11 | Rule fixed, work planned | 2 |
| GAP-12 | Rule fixed, work planned | 2 relay, 7 direct |
| GAP-13 | Rule fixed, work planned | 3 measure, 6 decide on cleanup |
| GAP-14 | Rule fixed, work planned | 2 |
| GAP-15 | Rule fixed, work planned | 2 |
| GAP-16 | Accepted limit | None (VD-08) |
| GAP-17 | Accepted limit | 2 and 4 reduce it |
| GAP-18 | Rule fixed, work planned | 2 and 4 |
| GAP-19 | Needs an owner action | 5 |
| GAP-20 | Needs an owner action | 5 |
| GAP-21 | Rule fixed, work planned | 6 |
| GAP-22 | Needs an owner action | 6 |
| GAP-23 | Rule fixed, work planned | 6 |
| GAP-24 | Rule fixed, work planned | 6 |
| GAP-25 | Rule fixed, work planned | 8 |
| GAP-26 | Rule fixed, work planned | 6 |
| GAP-27 | Rule fixed, work planned | 6 |
| GAP-28 | Rule fixed, work planned | 0 trial, 4 desktop, 6 iOS |
| GAP-29 | Rule fixed, work planned | 4 |
| GAP-30 | Rule fixed, work planned | 2 |
| GAP-31 | Rule fixed, work planned | 2 rule, 4 display |
| GAP-32 | Rule fixed, work planned | 3 |
| GAP-33 | Rule fixed, work planned | 3 |
| GAP-34 | Rule fixed, work planned | 2 |
| GAP-35 | Rule fixed, work planned | 2 limits, 4 display, 6 scanning |
| GAP-36 | Needs an owner action | 0 trial, before 5 permission |
| GAP-37 | Rule fixed, work planned | 2 |
| GAP-38 | Rule fixed, work planned | 0 check, 2 |
| GAP-39 | Rule fixed, work planned | 7 |
| GAP-40 | Rule fixed, work planned | 2 |
| GAP-41 | Rule fixed, work planned | 2 |
| GAP-42 | Rule fixed, work planned | 0 trial, 4 |
| GAP-43 | Rule fixed, work planned | 4 pasted key, 6 camera |
| GAP-44 | Accepted limit | 4 states it |
| GAP-45 | Rule fixed, work planned | 4 |
| GAP-46 | Rule fixed, work planned | 4 |
| GAP-47 | Rule fixed, work planned | 3 and 4 |
| GAP-48 | Accepted limit | 4 states it |
| GAP-49 | Accepted limit | 4 states it and allows separate relay lists |
| GAP-50 | Rule fixed, work planned | 4 |
| GAP-51 | Accepted limit | 4 states it and lists passwords |
| GAP-52 | Needs an owner action | Before 5 |
| GAP-53 | Accepted limit | 4 states it |
| GAP-54 | Rule fixed, work planned | 4 |

## 1. Library gaps

| ID | Finding | Evidence | Needed | Size |
|---|---|---|---|---|
| GAP-01 | The module cannot be fetched by another program, and its packages are not importable. | `module esync` in `go.mod`; all packages are under `internal/` | Rename to `github.com/thanosa75/esync`; add public packages | M |
| GAP-02 | The repository was public without a licence, so others had no clear right to use the library. | No `LICENSE` file at `d7d144c` | Closed: BSD-3-Clause, `LICENSE` added (VD-02) | S |
| GAP-03 | Callers cannot cancel. `Run` builds its context from `context.Background()`. | `sender/run.go:151`, `receiver/run.go:355`, `channel/dial.go:36` | Derive from the caller's context | S |
| GAP-04 | `Run` installs signal handlers and prints directly, including the pairing code. | `sender/run.go:145,154`, `receiver/run.go:410,554`; progress output in `obs/progress.go:39` | Move them to the CLI; return the code through a callback | S |
| GAP-05 | `Run` returns an exit code and a summary; the cause is only logged. | `sender/run.go:31`, `receiver/run.go:350` | Return an error; map it to an exit code in the CLI | S |
| GAP-06 | Fatal-error handling and the root log context are process-wide, and the CLI's handler calls `os.Exit`. | `obs/goroutine.go`, `cli.go:205` | Scope them to one operation | M |
| GAP-07 | CI builds but runs no tests, and every push to `main` replaces the `latest` release. No versions exist. | `.github/workflows/build.yml`; R-01 in the ROI review | Run `make ci` in CI; tag versions | S |
| GAP-08 | `transfer` cannot receive on Windows: `fsx.FreeBytes` is undefined there. The vault is unaffected. | `GOOS=windows go build`: only `internal/receiver` and the root program fail | Decide whether `transfer` supports Windows (VD-11) | M |

## 2. Sync gaps

| ID | Finding | Needed | Size |
|---|---|---|---|
| GAP-09 | Sync is one-way, between one sender and one receiver. Two-way sync is an explicit non-goal (`NG-01`), and multi-way sync goes further. It was deferred for lack of a conflict model (`DEF-01`). | New `replica` package with its own specification | L |
| GAP-10 | Devices have no lasting identity. Each run needs a new code, and `CON-05` rules out key files. | New `peer` package. `CON-05` continues to apply to the CLI only | L |
| GAP-11 | A device cannot be found again after its address changes. mDNS was deferred (`DEF-06`). | Last known address, local discovery and manual address | M |
| GAP-12 | Devices on different networks cannot connect; the CLI excludes this (`NG-04`). | DERP relays from Tailscale's list in v1, then direct connections (README section 4) | L |
| GAP-13 | An immutable record history grows without limit, and ML-DSA-65 adds 3,309 bytes to each record. | Keep the full history in the first release and measure it at the capacity target. Decide on cleanup for iPhone in phase 6 (VD-18) | S |
| GAP-14 | Two administering devices could change membership at the same time while offline. | One administering device in v1, transferable and recoverable (VD-07). The stories assume one for each group (Q-34) | M |
| GAP-30 | Pairing is between two machines. Pairing every pair among 20 devices would take 190 codes. | Signed member list that spreads with the records; each device pairs once | M |
| GAP-31 | With many devices, a removal reaches some of them late. Until then they still accept the removed device. | Exchange the member list before records in every session; show which devices have not yet confirmed a removal | M |
| GAP-32 | Many phones and PCs could all connect to each other at once. | Limit concurrent sessions and prefer devices that are switched on; measure with 25 simulated devices | S |
| GAP-33 | Records need trustworthy times, but devices work offline and their clocks can be wrong. | Timestamps plus links to replaced versions; clock comparison at each sync | S |
| GAP-36 | The relays belong to Tailscale. Its documentation describes them for Tailscale clients and does not say whether other apps may use them. Its terms forbid commercial exploitation of the services; whether they bind a user without an account is NOT VERIFIED. For people without an account, Tailscale runs four separate, rate-limited relays for its tool `tailcat`, which it may withdraw at any time [T2]. | Trial in phase 0; written permission before the first release; list address configurable, so that the `tailcat` list or own relays can replace it | M |
| GAP-37 | A public relay cannot be told which devices to admit. With default settings a DERP server accepts any client [T1], so a stranger who learns a relay address can send packets to it. | Devices discard unknown senders (NET-06). Addresses are known only to the group and the relay operator, and change with the group key (NET-08) | S |
| GAP-38 | The DERP and QUIC packages bring many dependencies, and the current Tailscale release needs Go 1.27.4 (esync uses 1.27.1). API stability for outside users is NOT VERIFIED. | Separate module for `peer`; pinned version; DERP kept behind a small interface | M |
| GAP-39 | UPnP discovery uses multicast, which needs an Apple entitlement on iOS [A2]. It also has no use on mobile data. | Port mapping on Mac and PC only; one reachable side is sufficient for a direct connection | S |
| GAP-40 | The pairing code holds network addresses and no relay name, and the new device does not know the region of the group. | Region and temporary address both derived from the code secret (README section 4); the inviting device listens for a limited time (NET-10) | M |
| GAP-41 | A lost administering device still holds the private group signing key. A person who unlocks it could sign changes that compete with those of the replacement device. | A separate recovery key exists only in the kit, and a change signed with it always prevails (VD-41, SEC-V19). The external review examines the rule | M |
| GAP-47 | The design up to version 0.9 assumed one group for each app: one store, one member list and one set of keys. | Give every record, key, session and setting a group identifier, and run a separate `replica` for each group | M |
| GAP-48 | An entry copied to another group is not linked to the original. After a password change, the copy is out of date without notice. | Accept in v1, and say so when copying. A local reminder on devices that hold both groups can follow later | S |

## 3. Security gaps

| ID | Finding | Needed | Size |
|---|---|---|---|
| GAP-15 | The current handshake uses X25519 only. | `peer` uses hybrid TLS 1.3. CLI upgrade is VD-12 | M |
| GAP-16 | Go does not let a program choose the TLS 1.3 cipher. The trial negotiated AES-128-GCM. | Accept: entries inside are already encrypted with AES-256-GCM. If a 256-bit session cipher is mandatory, a separate record layer is required (VD-08) | S |
| GAP-17 | Derived keys are not fully wiped from memory after use (R-21 in the ROI review). Go and JavaScript strings cannot be wiped reliably. | Keep secrets in byte slices, shorten their lifetime, state the limit honestly | M |
| GAP-18 | There is no storage for long-lived secrets. | Transport key in the OS key store, usable while locked; vault and record-signing keys wrapped under Argon2id | M |
| GAP-19 | Releases are unsigned. For a password manager, a replaced binary defeats every other control. | Signing identities, protected release process, verified updates | M |
| GAP-44 | An entry that holds both the password and the one-time code setup gives access to the website by itself. Two-step sign-in then no longer protects against a compromised vault. | State this in the setup help; advise a separate authenticator for critical accounts such as banks and the main email account | S |
| GAP-45 | A one-time code depends on the device clock. RFC 6238 uses 30-second steps and recommends that websites allow at most one step for delay [R1], so the 2-minute clock warning is too coarse. | Warn from 30 seconds on devices that show codes (SYN-13) | S |
| GAP-46 | Some websites use SHA-256, SHA-512, 8 digits or another step length. RFC 6238 permits the longer hashes [R1]. | Read these values from the `otpauth://` link; use SHA-1, 6 digits and 30 seconds for a bare key. Test against the RFC vectors. Counter-based codes (HOTP) are outside v1 | S |
| GAP-49 | A relay used by two groups can link them by IP address and connection times, although the relay addresses differ (NET-11). | State the limit; allow a separate relay list for each group | S |
| GAP-50 | Several groups mean several recovery kits. If the administrator of a group loses both the device and the kit, nobody can add or remove people any more. | Print the group's name on each kit, check each kit at creation, and show in the settings when it was last checked | S |
| GAP-51 | Deletion on a removed device depends on an unmodified app and on that device connecting again. | Replace the keys at removal and list the passwords to change (VLT-06); do not present the deletion as certain | S |
| GAP-52 | A phone-based authenticator by krypt.co was also called Krypton. Its iOS code repository is archived and marked as deprecated [K1]. Who holds rights to the name is NOT VERIFIED. | Check trademarks, app stores and domains before identifiers are registered; keep the name in one place in the code | S |
| GAP-53 | With a master password for each group, users may forget one or use the same one everywhere. If the passwords are the same, knowing one opens every group on the device. | Say so when the password is chosen; offer unlock by face or fingerprint for each group. The app cannot compare the passwords without all groups being open, and does not try | S |
| GAP-54 | A member who forgets the master password on their only device loses their personal vault. The administrator can let them join again, but cannot open that vault and must not be able to. | Offer members a recovery kit of their own, which opens the backup of their personal vault (VLT-19). Replacing the key of a personal vault after a device is removed is an open point (Q-40) | S |
| GAP-20 | Nobody independent has reviewed the design. | External review before real use | L |
| GAP-34 | There is no shared group key. Go's TLS and HPKE packages expose no mode for adding an external shared key. | Mix it in above them with HMAC and HKDF from the standard library; include this in the external review | M |
| GAP-35 | The pairing code format is reusable, but it is printed as text only, and nothing limits its use to one join or a set time in a long-running app. | QR display and scanning; single use, expiry and approval in `peer` | M |

## 4. Platform gaps

| ID | Finding | Needed | Size |
|---|---|---|---|
| GAP-21 | Wails has supported iOS only since v3.2.0 [W1]. This project has not tested it on an iPhone. | Trial at the start of phase 6 and native fallback (VD-03) | M |
| GAP-22 | iOS builds need a Mac with full Xcode [W1]. The current development machine runs Linux, so the iOS build of the reusable packages is **NOT VERIFIED**. `go vet` for `ios/arm64` failed on Linux without cgo on 2026-12-28, so the compile check in CI (PLT-08) also needs a macOS machine. | A Mac, an iPhone and Apple Developer Program membership | S |
| GAP-23 | On iOS, sending or receiving UDP multicast needs an entitlement from Apple; ordinary Bonjour with a declared service type does not [A1]. The simulator does not reproduce the permission behaviour [A1]. | Use the system Bonjour interface instead of a Go multicast library; declare the usage reason and service type | M |
| GAP-24 | iOS suspends apps, so an iPhone cannot be relied on to accept connections. | iPhone connects outwards when opened | S |
| GAP-25 | AutoFill on iOS is a separate native extension and cannot be a Wails window. Its memory is limited; Bitwarden users reported failures with Argon2id near 64 MB [B1]. The often quoted 120 MB limit was not found in Apple documentation. | Swift extension that reads a shared container and unlocks through the Keychain without running Argon2id | L |
| GAP-26 | Wails stores iOS data in the app's own directory, which an AutoFill extension cannot read. | Use a shared app-group container from the first iOS build | S |
| GAP-27 | Save dialogs return an error on iOS [W1]. | Backup and recovery kit use the share sheet | S |
| GAP-28 | The Wails clipboard documentation does not mention expiry or local-only options. | Small native helper for each platform | S |
| GAP-29 | Wails documents that native web view libraries limit cross-compilation. | macOS and Windows build machines in CI | M |
| GAP-42 | On macOS, the Wails `UseToolbar` option creates an empty toolbar [W1]. Showing window glass behind the web view needs the `private_mac_apis` build tag [W1], which is a risk for App Store review. | Draw the toolbar and sidebar in Svelte with opaque surfaces; avoid the build tag. The layout is then the same from macOS 13 to 26 (VD-32); window corners, window buttons, menus and system dialogs still follow the installed version | M |
| GAP-43 | Setup by camera needs QR reading. On a Mac or PC the QR code is usually on the same screen as the app, so a camera does not help. | Camera on iPhone and iPad; pasted key or `otpauth://` link elsewhere. Reading a QR code from an image file can follow later | S |

`peer` can build on existing code: `paircode`, `channel`, `handshake`, `record`, `wire`, `obs` and `fault` compile for macOS arm64
and Windows amd64 and arm64 (checked 2026-12-23 with `go vet`; not executed on those systems).

References [W1], [A1], [A2], [B1], [T1], [R1] and [K1] are listed in [README.md](README.md), section 8.
