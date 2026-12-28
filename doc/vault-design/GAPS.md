# Gaps between the current code and the goals

Status: **draft for owner review**, 2026-12-28, against `main` at `d7d144c`.
Size compares scope only: **S** a contained change, **M** several files, **L** a new subsystem.

## 1. Library gaps

| ID | Finding | Evidence | Needed | Size |
|---|---|---|---|---|
| GAP-01 | The module cannot be fetched by another program, and its packages are not importable. | `module esync` in `go.mod`; all packages are under `internal/` | Rename to `github.com/thanosa75/esync`; add public packages | M |
| GAP-02 | The repository is public but has no licence, so others have no clear right to use the library. | No `LICENSE` file; GitHub reports none | Owner chooses a licence | S |
| GAP-03 | Callers cannot cancel. `Run` builds its context from `context.Background()`. | `sender/run.go:151`, `receiver/run.go:355` | Derive from the caller's context | S |
| GAP-04 | `Run` installs signal handlers and prints directly, including the pairing code. | `sender/run.go:145,154`, `receiver/run.go:410,554` | Move both to the CLI; return the code through a callback | S |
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
| GAP-12 | Devices on different networks cannot connect; the CLI excludes this (`NG-04`). | DERP relay in v1, then direct connections (README section 4) | L |
| GAP-13 | An immutable record history grows without limit, and ML-DSA-65 adds 3,309 bytes to each record. | Compaction once all active devices hold the records, with a rule for absent devices (VD-18), or one signature per batch | M |
| GAP-14 | Two administering devices could change membership at the same time while offline. | One administering device per shared vault in v1, transferable and recoverable (VD-07) | M |
| GAP-30 | Pairing is between two machines. Pairing every pair among 20 devices would take 190 codes. | Signed member list that spreads with the records; each device pairs once | M |
| GAP-31 | With many devices, a removal reaches some of them late. Until then they still accept the removed device. | Exchange the member list before records in every session; show which devices have not yet confirmed a removal | M |
| GAP-32 | Many phones and PCs could all connect to each other at once. | Limit concurrent sessions and prefer devices that are switched on; measure with 25 simulated devices | S |
| GAP-33 | Records need trustworthy times, but devices work offline and their clocks can be wrong. | Timestamps plus links to replaced versions; clock comparison at each sync | S |
| GAP-36 | A relay needs a server with a public address, a domain name and regular updates. DERP's own documentation warns that running it needs networking expertise [T1]. | Owner names a host (VD-25); simple installation and monitoring | M |
| GAP-37 | By default a DERP server accepts any client. Its built-in check depends on Tailscale, or on an admission URL whose failure setting admits clients by default [T1]. | Small relay program around the DERP server package that admits only registered devices | M |
| GAP-38 | The DERP and QUIC packages bring many dependencies, and the current Tailscale release needs Go 1.27.4 (esync uses 1.27.1). API stability for outside users is NOT VERIFIED. | Separate module for `peer`; pinned version; DERP kept behind a small interface | M |
| GAP-39 | UPnP discovery uses multicast, which needs an Apple entitlement on iOS [A2]. It also has no use on mobile data. | Port mapping on Mac and PC only; one reachable side is sufficient for a direct connection | S |
| GAP-40 | The pairing code holds network addresses and no relay name, and a joining device is not yet registered at the relay. | Built-in or entered relay address; temporary address derived from the code secret; time-limited admission | M |
| GAP-41 | A lost administering device still holds the private group signing key. A person who unlocks it could sign changes that compete with those of the replacement device. | The recovery kit appoints the replacement and a new signing key pair replaces the old one. The rule that makes the recovery kit prevail over the lost device is still to be designed | M |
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
| GAP-49 | A relay used by two groups can link them by IP address and connection times, although the relay addresses differ (NET-11). | State the limit; allow a separate relay for each group | S |
| GAP-50 | Several groups mean several recovery kits. If the administrator of a group loses both the device and the kit, nobody can add or remove people any more. | Print the group's name on each kit, check each kit at creation, and show in the settings when it was last checked | S |
| GAP-51 | Deletion on a removed device depends on an unmodified app and on that device connecting again. | Replace the keys at removal and list the passwords to change (VLT-06); do not present the deletion as certain | S |
| GAP-52 | A phone-based authenticator by krypt.co was also called Krypton. Its iOS code repository is archived and marked as deprecated [K1]. Who holds rights to the name is NOT VERIFIED. | Check trademarks, app stores and domains before identifiers are registered; keep the name in one place in the code | S |
| GAP-53 | With a master password for each group, users may forget one or use the same one everywhere. If the passwords are the same, knowing one opens every group on the device. | Say so when the password is chosen; offer unlock by face or fingerprint for each group. The app cannot compare the passwords without all groups being open, and does not try | S |
| GAP-20 | Nobody independent has reviewed the design. | External review before real use | L |
| GAP-34 | There is no shared group key. Go's TLS and HPKE packages expose no mode for adding an external shared key. | Mix it in above them with HMAC and HKDF from the standard library; include this in the external review | M |
| GAP-35 | The pairing code format is reusable, but it is printed as text only, and nothing limits its use to one join or a set time in a long-running app. | QR display and scanning; single use, expiry and approval in `peer` | M |

## 4. Platform gaps

| ID | Finding | Needed | Size |
|---|---|---|---|
| GAP-21 | Wails has supported iOS only since v3.2.0 [W1]. This project has not tested it on an iPhone. | Phase 0 trial and native fallback (VD-03) | M |
| GAP-22 | iOS builds need a Mac with full Xcode [W1]. The current development machine runs Linux, so the iOS build of the reusable packages is **NOT VERIFIED**. | A Mac, an iPhone and Apple Developer Program membership | S |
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
