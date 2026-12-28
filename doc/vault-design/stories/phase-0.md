# Phase 0: Desktop trials

Stories KR-001 to KR-009. The form, the assumptions (Q numbers) and the owner actions (OA numbers) are explained in [README.md](README.md).

**Exit check** (README.md of the plan, section 6): Post-quantum session between a Mac and a PC on the same network, and through a relay from Tailscale's list from two different networks. The result records whether the relays accept the app and at what rate. The same Mac layout on macOS 13 and 26.

### KR-001 Run a small Wails app that calls Go on Mac and Windows

**As** a developer of the Krypton apps, **I want** to run a minimal Wails v3.2.0 app that calls a Go function on Mac and on Windows, **so that** the choice of Wails for the first release rests on runs on real machines.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: PLT-01, PLT-02. Screens: none. Gaps: none
- Depends on: none
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: Q-13

**Accepted when**
1. Given the repository, when the trial app (Wails v3.2.0, Svelte with TypeScript) is added in trials/desktop with its own go.mod, then the root go.mod is unchanged and `make ci` still passes.
2. Given the app on an Apple Silicon Mac (arm64) and on a Windows 11 amd64 PC, when a user types a text and presses the button, then the window shows the text that a Go function returned.
3. Given the running app, when the Go function returns an error, then the window shows that error and the app stays usable.
4. Given Windows arm64, when the app is built and started on a device, a virtual machine (VM) or the hosted windows-11-arm runner, then the record says which one was used and whether it worked.
5. Given the builds for macOS arm64, Windows amd64 and Windows arm64, when the trial ends, then the record states for each whether it builds with CGO_ENABLED=0 (without a C compiler) and whether it can be built from Linux (input for GAP-29).
6. Given a Windows system, when the trial ends, then the record says whether Windows 11 is confirmed as the minimum version and what the app does when the WebView2 component is missing.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the app on each system and records the commands and results.

**Not included:** Keys, clipboard, screen layout, installers and code signing.

### KR-002 Keep a key in the system key store

**As** a developer of the `peer` package, **I want** to store, read and delete a 32-byte secret in the macOS Keychain and in the Windows key store, **so that** the transport key can later be used while a group is locked.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: none
- Depends on: KR-001
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: none

**Accepted when**
1. Given a random 32-byte secret stored by the trial app, when the app and then the system are restarted on Mac and on Windows, then the secret is read back unchanged; when it is deleted, a later read does not find it.
2. Given the app running in the background and a locked screen, when it reads the secret, then no prompt appears; if this is not so, the record says what happens.
3. Given an absent item or a refused access, when the app reads, then it reports "not found" or "access refused" as two different results and does not crash.
4. Given a second user account on the same machine, when that account tries to read the item, then it cannot.
5. Given an item written by the previous build, when a rebuilt unsigned app (on the Mac: ad-hoc signed, without a developer certificate) reads it, then the record says whether a prompt or a refusal appears.
6. Given each system, when the trial ends, then the record names the system interface used, says whether it needs cgo (calls to C code) and gives the largest item size tested, at least 4 KiB.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the trial on each system and compares the SHA-256 of the secret; the secret is never printed.

**Not included:** Touch ID and Windows Hello; the key format of `peer`.

### KR-003 Unlock a stored key with Touch ID or Windows Hello

**As** a developer of the Krypton apps, **I want** to try a stored secret that is released only after Touch ID or Windows Hello, **so that** unlocking without the master password can be planned from facts.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: none
- Depends on: KR-002
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: none

**Accepted when**
1. Given a secret protected by Touch ID (Mac) or Windows Hello (Windows), when the user passes the check, then the app receives the secret unchanged.
2. Given the same secret, when the user cancels or fails the check, then the app receives no secret, reports a distinct result and stays usable.
3. Given a machine or VM without a sensor or without enrolment, when the app asks for the secret, then it reports "not available" and shows no prompt.
4. Given a stored secret, when a fingerprint or face is added in the system settings and the secret is requested again, then the record says whether it is still released.
5. Given each system, when the trial ends, then the record says whether the secret itself is bound to the check or the check only answers yes or no, and whether the app must be signed.
6. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the trial on each system.

**Not included:** The master password; unlocking each group separately.

### KR-004 Copy text that expires and stays off other devices

**As** a developer of the Krypton apps, **I want** to test the clipboard options of macOS and Windows, **so that** copied passwords can later be cleared and kept out of the clipboard history.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: GAP-28
- Depends on: KR-001
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: Q-08

**Accepted when**
1. Given Windows, when text is copied with ExcludeClipboardContentFromMonitorProcessing, CanIncludeInClipboardHistory=0 and CanUploadToCloudClipboard=0, then it does not appear in the clipboard history (Win+V), while a normal copy, made as a control, does.
2. Given a Mac and a second Apple device, when text is copied with the markers org.nspasteboard.ConcealedType and TransientType, then the record says whether Universal Clipboard (the shared clipboard of Apple devices) sends it and whether a local-only option exists and works; a normal copy is the control, and without a second device the record says "not tested".
3. Given copied test text, when 60 seconds (proposed) have passed and the clipboard still holds it, then the helper clears the clipboard.
4. Given that the user copied something else in the meantime, when the 60 seconds have passed, then the newer content is left unchanged.
5. Given copied text, when the app quits or is killed before the 60 seconds have passed, then the record says what remains on the clipboard.
6. Given a copy action, when the text is placed on the clipboard, then Go or native code does it and the text does not pass through the web view.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the trial on each system, with test text only.

**Not included:** The final clipboard helper (phase 4).

### KR-005 Show the same Mac layout on macOS 13 and 26

**As** a developer of the Krypton apps, **I want** to draw one screen of the chosen design in Svelte on macOS 13 and on macOS 26, **so that** the rule of one Mac layout is tested before all 54 screens are built.

- Kind: technical
- Phase: 0. Systems: Mac
- Covers: PLT-07. Screens: none. Gaps: GAP-42
- Depends on: KR-001
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC; macOS 13 on a machine or VM
- Assumes: Q-14

**Accepted when**
1. Given screen 2.1 of SCREENS.md (password list, made-up data) with sidebar, toolbar and cards, when it runs on macOS 13 and on macOS 26, then both show it in a window of 1200 by 760 points.
2. Given screenshots of the content area at the same scale, when they are compared, then position and size of sidebar, toolbar, list and details differ by at most 1 point; a larger difference is listed as a failure.
3. Given the build settings, when they are inspected, then neither the Wails option UseToolbar nor the build tag private_mac_apis is used and all surfaces are opaque.
4. Given light and dark appearance, when the screenshots are compared, then both appearances are included.
5. Given differences in window corners, window buttons, menus and system dialogs, when the trial ends, then they are listed and accepted as VD-32 allows.
6. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person compares the screenshots; macOS 13 runs on a machine or VM, because no hosted runner exists.

**Not included:** All other screens; the Windows layout.

### KR-006 Find the other computer on the local network

**As** a developer of the `peer` package, **I want** a Mac and a Windows PC to announce and find each other with Bonjour (mDNS, discovery on the local network), **so that** local discovery and its permission prompts are known before `peer` is specified.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: none
- Depends on: KR-001
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: none

**Accepted when**
1. Given both trial apps on one network, over Wi-Fi and also with one side on cable, when they run, then each lists the other with address and port within 10 seconds.
2. Given macOS 15 or later, when the app first uses the local network, then the local network prompt appears and the record says when it appears and which declarations (usage reason, service type) are needed.
3. Given that the permission is refused on the Mac, when the app searches or connects to a typed address, then it does not hang, and the record says what the Go code receives and whether the typed address is refused too.
4. Given a refused Windows Defender Firewall prompt and a network set to Public, when both apps run, then the record says whether announcing, finding and incoming connections still work.
5. Given two apps that found each other, when one is closed or changes its address, then the list of the other is correct within 2 minutes and the observed delay is recorded.
6. Given each system, when the trial ends, then the record names the Go library or system interface to use and says whether it needs cgo (calls to C code).
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the trial with one Mac and one Windows PC.

**Not included:** Sessions, group keys, iOS.

### KR-007 Open a post-quantum session between a Mac and a PC

**As** a developer of the `peer` package, **I want** to open a QUIC session with the planned post-quantum algorithms between two real computers, **so that** the session design is proven outside one Linux machine.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: none
- Depends on: none
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: Q-05

**Accepted when**
1. Given a command line trial with quic-go v0.67.0 in trials/session with its own go.mod, when a Mac (arm64) and a Windows PC on one network use a typed address, then a connection opens both when the Mac dials and when the PC dials.
2. Given an open session, when both sides report it, then each shows TLS 1.3, the key exchange X25519MLKEM768, the ML-DSA-65 key of the other side and the same 32-byte exporter value (a value derived from the TLS session).
3. Given an open session, when 262,144 random bytes are sent and echoed, then the SHA-256 values match.
4. Given a peer whose ML-DSA-65 key is not the pinned (expected) one, when it connects, then it is refused before any application data.
5. Given a peer that offers only X25519, when it connects, then it is refused.
6. Given a successful run, when it is recorded, then the record gives the negotiated cipher, the time to connect, and any need to split the handshake over several packets or problem with packet size.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person runs the trial; the output of both sides is attached to the pull request without secrets.

**Not included:** The group key proof, the pairing code and discovery.

### KR-008 Try the session through Tailscale's public relays

**As** the project owner, **I want** to know whether relays from Tailscale's list accept the app and at what rate, **so that** I can confirm or change the choice of relays before the network part is built.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: GAP-36, GAP-38
- Depends on: KR-007
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: Q-29

**Accepted when**
1. Given a Mac and a PC on two different networks (for example home and a phone hotspot) with direct packets blocked, when the session of KR-007 runs, then it goes over a relay named in <https://controlplane.tailscale.com/derpmap/default>.
2. Given the relayed session, when 262,144 random bytes are echoed and a device with a wrong key tries to connect, then the SHA-256 values match and the wrong device is refused.
3. Given the trial limits (proposed) of at most 3 regions, 1 connection for each device in a minute and 10 MiB in total, when a limit is reached, then the program stops.
4. Given each region tried, when the record is written, then it states accepted or refused, the response time, the bytes per second and any limit message; after a refusal it holds the exact error, and no retry follows within 5 minutes.
5. Given requirement NET-14, when the trial ends, then the record states how the client can name the app as Krypton to the relay, or that the protocol has no such field.
6. Given the build of the trial, when the record is written, then it lists the DERP packages used from tailscale.com v1.106.8 (DERP is the relay protocol of Tailscale), the Go version needed (1.27.4), the number of modules added and the binary size with and without them.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** A person starts the trial by hand; it never runs in CI.

**Not included:** Asking Tailscale for permission (DECISIONS.md, section 2, action 1); load tests; own relays.

### KR-009 Check SQLite after a crash on Mac and Windows

**As** a developer of the vault core, **I want** to know that the SQLite library modernc.org/sqlite keeps data intact on Mac and Windows, **so that** the choice of local storage is confirmed before the vault core is written.

- Kind: technical
- Phase: 0. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: none
- Depends on: none
- Owner action needed: none
- Assumes: Q-18

**Accepted when**
1. Given a trial in trials/sqlite with its own go.mod, modernc.org/sqlite v1.64.0 and CGO_ENABLED=0, when it is started, then it runs on the hosted macos-26, windows-2025 and windows-11-arm runners.
2. Given a process that writes numbered transactions, when it is killed 100 times at random moments, then after each restart PRAGMA integrity_check returns ok and every transaction reported as committed is present.
3. Given the same test, when the database is read after any restart, then no partly written transaction is visible.
4. Given a full disk (a small test volume, or the SQLite page limit if a volume is not possible), when the process writes, then the write fails with an error and earlier data stay readable.
5. Given an open database, when a second process opens the same file for writing, then it gets an error or waits, and the file stays intact.
6. Given the runs on each system, when the record is written, then it states the journal mode and sync setting used and the time to write and to read 50,000 rows of 4 KiB.
7. Given any result, also a negative one, when the trial ends, then DECISIONS.md holds the answer with system versions and date, and a negative answer names the working default or gap that it affects.

**Checked by:** An automated run on the three runners, started by hand.

**Not included:** The schema of the vault; iOS (phase 6). Killing a process does not test a loss of power.
