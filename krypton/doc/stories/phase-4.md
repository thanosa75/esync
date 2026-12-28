# Phase 4: Vault core, Mac app and Windows app

Stories KR-065 to KR-131. The form, the assumptions (Q numbers) and the owner actions (OA numbers) are explained in [README.md](README.md).

**Exit check** (README.md of the plan, section 6): A shared vault with three people and at least five devices (Macs and PCs, some simulated) handles a three-way conflict, relayed edits and member removal. One-time codes match the RFC 6238 test vectors. With two groups on one device, tests confirm that no record or key of one group reaches a device that is only in the other.

### KR-065 Create the vault module with a core that does not import Wails

**As** the vault developer, **I want** a nested module apps/vault with a Wails shell and a separate core package, **so that** the vault logic can be built and tested without a desktop.

- Kind: technical
- Phase: 4. Systems: Mac, Windows, Linux CI
- Covers: PLT-02, PLT-04. Screens: none. Gaps: GAP-52
- Depends on: KR-001, KR-026
- Owner action needed: none
- Assumes: Q-01

**Accepted when**
1. Given Linux without a display or a web view library, when `go test` runs for the packages under apps/vault/core, then it passes.
2. A CI check lists the imports of the core and fails when any core package imports a Wails package, directly or indirectly.
3. Given a Mac and a Windows PC, when the app is started, then it shows its version, which it gets by a call to the core.
4. The root go.mod still lists only golang.org/x/text as a dependency. Wails and SQLite appear only in apps/vault/go.mod.
5. The product name is defined in one constant or build file (working default VD-16 is Krypton). Changing it changes the window title, menus and package name, and a search finds no second definition in the code.
6. The interface is written in TypeScript with Svelte (working default VD-14), and one make target builds it.

**Checked by:** CI on Linux, and the app started by hand on both systems.

**Not included:** Any vault function; signing.

### KR-066 Build and test the vault on macOS and Windows machines in CI

**As** the vault developer, **I want** every change built and tested on both desktop systems, **so that** a fault on one system is found before the change is merged.

- Kind: technical
- Phase: 4. Systems: Mac, Windows (CI)
- Covers: PLT-01. Screens: none. Gaps: GAP-29
- Depends on: KR-065
- Owner action needed: none
- Assumes: Q-13

**Accepted when**
1. Given a pull request that touches apps/vault or the packages `peer` or `replica`, when CI runs, then jobs run on macos-15 (arm64), windows-2025 (amd64) and windows-11-arm (arm64).
2. Each job runs the core tests, with the race detector where Go supports it on that system, and builds the app.
3. Given a core test that is made to fail on purpose, or a compile error on one system, when CI runs, then the check of the pull request fails.
4. The built apps are kept as workflow artefacts named unsigned-test. They are not added to a GitHub release.
5. The `make ci` job on Linux continues to run for the root module.

**Checked by:** One passing run on all three machines, and one run with a planted failure on each system.

**Not included:** Signing and installers. A CI run on macOS 13, for which no hosted machine exists; it is checked by hand in KR-131.

### KR-067 Compile the vault core for iOS in CI

**As** the vault developer, **I want** the core compiled for iOS on every change, **so that** work that would block the iPhone app is found now and not in phase 6.

- Kind: technical
- Phase: 4. Systems: macOS CI machine
- Covers: PLT-08. Screens: none. Gaps: none
- Depends on: KR-065
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a hosted macOS machine with the iOS SDK, when CI builds with GOOS=ios, GOARCH=arm64 and cgo enabled, then the core and all its dependencies compile.
2. Given a core file that uses a desktop-only call without a build constraint, when CI runs, then this check fails.
3. The Wails shell is not part of this build.
4. If a dependency such as modernc.org/sqlite does not compile for iOS, then the check stays red until the dependency is behind a core interface and left out of the iOS build, and the finding is written in DECISIONS.md.

**Checked by:** One passing run, and one run with a planted desktop-only call.

**Not included:** Running on a device or simulator; any other iOS work.

### KR-068 Allow no remote content in the app window

**As** a person who stores passwords, **I want** the app window to load only what is built into the app, **so that** a remote page or script cannot read my entries.

- Kind: technical
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V12. Screens: none. Gaps: none
- Depends on: KR-065
- Owner action needed: none
- Assumes: none

**Accepted when**
1. In a production build, the content security policy (the rules that limit what the web view may load and run) allows scripts, styles, fonts and images only from the app itself, with no inline script and no eval.
2. Given a test page that requests https://example.com as a script, image, style and frame, when it is loaded, then every request is blocked and none leaves the computer.
3. Given a production build, when the user tries the menu, the keyboard and the context menu, then the web view inspector does not open. It is available in development builds only.
4. Given a link in an entry, when the user clicks it, then it opens in the system browser. Only http and https addresses are accepted; other addresses are shown as text.
5. Given built interface files that hold a remote address in a script, style, font or image reference, when CI scans them, then CI fails.

**Checked by:** An automated scan of the built files, and a manual check of a production build on both systems with a network monitor.

**Not included:** A browser extension; automatic filling.

### KR-069 Draw the app frame with sidebar, toolbar and colours

**As** a member of a group, **I want** the same clear window on every supported system version, **so that** I find things in the same place on each of my computers.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: PLT-06, PLT-07. Screens: none. Gaps: GAP-42
- Depends on: KR-065, KR-005
- Owner action needed: none
- Assumes: Q-14, Q-19

**Accepted when**
1. Given a Mac with macOS 13 and one with macOS 26, when the window is 1200 by 760 points, then sidebar, toolbar and cards have the same positions and sizes in both screenshots. Window corners, window buttons and menus may differ (working default for "same layout": Q-14).
2. Given a Windows PC, when the app is open, then it has the Windows title bar and the same sidebar, list and details columns.
3. The app draws sidebar and toolbar itself with opaque surfaces. The build uses neither the Wails option UseToolbar nor the build tag private_mac_apis, and CI fails if the tag appears.
4. Buttons and links use teal (`#00797C`), the logo uses orange (`#FF3600`), and red is used only for actions that delete or remove (VD-39).
5. Given the system set to light or dark appearance, when the setting changes, then the app follows it.
6. Given no mouse, when the user moves through the frame with the keyboard, then every control is reached, shows its focus, and has a name that VoiceOver and Narrator read.
7. Given the window at its smallest size, when it is inspected, then no control is cut off or out of reach.

**Checked by:** A comparison of screenshots from macOS 13 and 26, and a manual check with VoiceOver and Narrator.

**Not included:** The phone layout and touch (phase 6).

### KR-070 Store the records of each group in a local database

**As** the vault developer, **I want** a store that implements the storage interface of `replica` with SQLite, **so that** records survive a restart and a crash.

- Kind: technical
- Phase: 4. Systems: Mac, Windows, Linux CI
- Covers: SEC-V03, SEC-V04, SEC-V18, SYN-02. Screens: none. Gaps: GAP-47
- Depends on: KR-065, KR-053, KR-009
- Owner action needed: none
- Assumes: Q-11, Q-18

**Accepted when**
1. Given stored records, when the app is closed and opened again, then they are read back unchanged. The store passes the test suite of KR-053 (SQLite is working default VD-10).
2. Given 1,000 repeated writes, when the process is ended by force during them, then after reopening every acknowledged record is present, no partial record exists and the database integrity check passes.
3. Every record, key and setting carries a group identifier. A query for one group returns nothing of another, and removing one group leaves the data of the others equal byte for byte.
4. Given records whose payload the test has encrypted and that contain a known entry title, URL, user name and password, when the database files are searched, then none of these texts is found.
5. Given a full disk, when a record is written, then the write returns an error and earlier data stays readable. Writing works again when space is free.
6. Given a database with an unknown newer format version, when it is opened, then it is refused with an error and is not changed.
7. On both systems, only the current user account can read the data folder.

**Checked by:** Core tests on all CI machines, including a forced process end and a small test volume.

**Not included:** Encryption of the record content itself (KR-074); deletion of old history (working default VD-18).

### KR-071 Protect the keys of a group with its master password

**As** the vault developer, **I want** the keys of a group wrapped (stored encrypted) under a key that Argon2id derives from its master password, with a locked and an open state, **so that** a stolen device does not give up entries without that password.

- Kind: technical
- Phase: 4. Systems: Mac, Windows, Linux CI
- Covers: SEC-V02, SEC-V05, SEC-V14, SEC-V15. Screens: none. Gaps: GAP-17, GAP-18
- Depends on: KR-065, KR-030
- Owner action needed: none
- Assumes: Q-03, Q-09, Q-10

**Accepted when**
1. Given the correct master password, when the group is opened, then the vault keys, the entry part of the group key (SEC-V15) and the record-signing key become available. With a wrong password, a typed error is returned and no key.
2. The stored data of each group holds its Argon2id parameters and a random salt of its own. Parameters below t=3, 64 MiB and p=4 (proposed minimum) are refused on reading.
3. Given two groups on one device with the same master password, when their stored data is compared, then salts and wrapped data differ. When the passwords differ, the password of one group does not open the other.
4. Given a locked group, when entry decryption or record signing is called, then it returns an error. The session part of the group key and the transport key (the device identity key for sessions) stay available through a key store interface owned by the core.
5. Given an open group, when it is locked, then the byte slices that held the unwrapped keys are filled with zeros. Secrets are held as byte slices, not as Go strings.
6. Given one changed byte in the wrapped data, when it is opened, then an error is returned and not a wrong key.
7. The time of one unlock on each test computer is recorded in DECISIONS.md.

**Checked by:** Core tests with a key store kept in memory.

**Not included:** The system key stores; Touch ID and Windows Hello; screens.

### KR-072 Keep the transport key in the macOS Keychain

**As** the vault developer, **I want** a Mac implementation of the key store interface, **so that** the device can sync while its groups are locked.

- Kind: technical
- Phase: 4. Systems: Mac
- Covers: SEC-V14, SEC-V15, SYN-08. Screens: none. Gaps: GAP-18
- Depends on: KR-071
- Owner action needed: OA-4: only if KR-002 shows that a Developer ID signature is needed
- Assumes: Q-03, Q-37

**Accepted when**
1. Given an app restart and no unlock, when the core reads the transport key (the device identity key for sessions) and the session part of the group key (SEC-V15) of a group, then both are returned and a session can be opened.
2. The entry part of the group key, the vault keys, the record-signing key and the group signing key are never written to the Keychain unprotected.
3. Item names contain the group identifier. Removing the items of one group leaves those of the other groups.
4. Given another user account, or another app without the access right, when it tries to read an item, then access is refused.
5. Given a locked or unavailable Keychain, or a missing item, when the core reads it, then it returns a named error and the app shows that sync has stopped for that group. No new identity is created silently.
6. Items are marked for this device only and are not included in a cloud copy where the system offers this setting.

**Checked by:** An automated test on the CI machine for Mac, and a manual restart test.

**Not included:** Unlocking by fingerprint or face.

### KR-073 Keep the transport key in the Windows key store selected in phase 0

**As** the vault developer, **I want** a Windows implementation of the key store interface, **so that** the device can sync while its groups are locked.

- Kind: technical
- Phase: 4. Systems: Windows
- Covers: SEC-V14, SEC-V15, SYN-08. Screens: none. Gaps: GAP-18
- Depends on: KR-071
- Owner action needed: none
- Assumes: Q-03, Q-13

**Accepted when**
1. Given an app restart and no unlock, when the core reads the transport key (the device identity key for sessions) and the session part of the group key (SEC-V15) from the key store that KR-002 selected, then both are returned and a session can be opened.
2. The entry part of the group key, the vault keys, the record-signing key and the group signing key are never written to the key store unprotected.
3. Item names contain the group identifier. Removing the items of one group leaves those of the other groups.
4. Given another user account, when it tries to read an item, then access is refused.
5. Given a locked or unavailable key store, or a missing item, when the core reads it, then it returns a named error and the app shows that sync has stopped for that group. No new identity is created silently.
6. Items are marked for this device only and are not included in a cloud copy where the system offers this setting.

**Checked by:** An automated test on the CI machine for Windows, and a manual restart test.

**Not included:** Unlocking by fingerprint or face.

### KR-074 Encrypt each entry with a key from the vault key and the group key

**As** the vault developer, **I want** one core function to seal (encrypt and authenticate) the content of an entry and one to open it, **so that** neither a vault key nor the group key alone opens an entry.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: SEC-V03, SEC-V04, SEC-V14, SEC-V15, SEC-V18. Screens: none. Gaps: none
- Depends on: KR-065, KR-051
- Owner action needed: none
- Assumes: Q-05

**Accepted when**
1. Given a test vector in the repository with vault key, entry part of the group key, identifiers, nonce (a value used only once with a key) and content, when the content is sealed, then the output matches byte for byte.
2. Given the correct vault key with a wrong group key, or the reverse, when opening is tried, then it fails with an error in both cases.
3. Given sealed content copied to another entry, vault or group, when it is opened, then it fails, because the identifiers are authenticated.
4. Given one changed bit in the content, an identifier or the version, when it is opened, then it fails and no content is returned.
5. The sealed format carries an algorithm version. An unknown version is refused with an error that names it.
6. The cipher is AES-256-GCM, and a test that seals 100,000 entries finds no nonce used twice with one key.

**Checked by:** Core tests with fixed test vectors and a fuzz test of the opening function.

**Not included:** Distribution of vault keys to devices.

### KR-075 Turn records into current entries

**As** the vault developer, **I want** a core interface to create, change, delete and list entries, **so that** screens work with entries and never with records.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: VLT-01, VLT-07, SYN-02, SYN-04. Screens: none. Gaps: none
- Depends on: KR-074, KR-070
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given an entry with title, user name, password, URL, notes, any number of named custom fields and an optional one-time code setup, when the store is opened again without a network, then all values are kept.
2. Given an existing entry, when it is changed, then a new record names the version it replaces, and the earlier record stays unchanged.
3. Given a device clock set back by one day, when an entry is changed, then the timestamp of the new record is still later than those of the records it replaces.
4. Deleting and restoring also write records. A deleted entry is absent from the list of entries and present in the list of deleted entries.
5. Given a locked group, when the caller lists, reads or changes an entry, then a "locked" error is returned.
6. Given a record that cannot be decrypted, when entries are listed, then it is reported with its identifier and the other entries are still listed.

**Checked by:** Core tests without a network.

**Not included:** Competing versions (KR-096); screens.

### KR-076 Create a first group with its master password

**As** a new user, **I want** to name a group and choose its master password, **so that** I can keep passwords in it on this computer.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-13, SEC-V05, SEC-V14, SEC-V16. Screens: 1.1, 1.2, 1.3. Gaps: GAP-53
- Design: 1.1 Welcome; 1.2 Name your first group; 1.3 Create master password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-069, KR-072, KR-073, KR-070, KR-042
- Owner action needed: none
- Assumes: Q-02, Q-31, Q-32

**Accepted when**
1. Given an app without a group, when it starts, then the welcome screen offers Start a New Group. A choice whose function does not exist yet is not shown.
2. Given the name Home and the same password of at least 12 characters (proposed) entered twice, when the user chooses Continue, then a group exists with one person, this device and a Personal vault. This device is the administering device (the only one that adds and removes people).
3. Given an empty name, a password under 12 characters or two different passwords, when the user looks at the screen, then Continue is not available and the screen says what is missing.
4. Screen 1.3 states that the password opens this group on this device only, that nobody can look it up, and that each group should have a different one.
5. Given that the app is closed or the disk becomes full before the last step, when the app starts again, then no partial group remains and the welcome screen appears.
6. The recovery key is created with the group and kept wrapped under the master password until the recovery kit has been checked (working default VD-41 and Q-32). Every record and member list names only its public half.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Printing the recovery kit (KR-111); Touch ID and Windows Hello. Only made-up data is used until phase 5 is complete.

### KR-077 Add a password and see it in the list

**As** a member of a group, **I want** to save a password and look at it again, **so that** I do not have to remember it.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-01, SEC-V10. Screens: 2.1, 2.4, 2.7. Gaps: none
- Design: 2.1 Password list; 2.4 New password with code setup; 2.7 No passwords yet. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-076, KR-075
- Owner action needed: none
- Assumes: Q-11

**Accepted when**
1. Given a group without entries, when it is open, then the list says No Passwords Yet and offers New Password.
2. Given a name, user name and password in the form, when the user chooses Add, then the entry appears in the list and is selected.
3. Given an entry, when it is opened, then the password is shown as dots and the interface has received no password. A recording of the calls between core and interface shows this.
4. Given an opened entry, when the user chooses Show, then the password appears. Choosing Hide or selecting another entry removes it from the interface.
5. Given an empty name, when the form is shown, then Add is not available.
6. Given a full disk, when the user saves, then a message says that the entry was not saved, the form keeps its content and the list is unchanged.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Code setup, notes and other fields; copying; search; import.

### KR-078 Lock the group and open it again

**As** a member of a group, **I want** to lock the app and open it with the master password, **so that** nobody else can read my entries when I leave the computer.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V05, SEC-V08, SEC-V15. Screens: 1.12. Gaps: none
- Design: 1.12 Locked. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-077
- Owner action needed: none
- Assumes: Q-10

**Accepted when**
1. Given an open group with one entry, when the user chooses Lock, then screen 1.12 (Locked) replaces the list, and no title, user name or password remains in the interface.
2. Given the locked screen, when the correct master password is entered, then the same entry appears with the same password.
3. Given a closed app, when it is started again on each system, then it starts locked, and the correct password shows the entry.
4. Given a wrong password, when it is entered, then a message says so, the group stays locked, no data is changed and another attempt is possible at once.
5. Given a locked app, when the user chooses a menu command or shortcut for entries, then nothing happens.
6. Given a damaged local database, when the app starts, then it says that the database cannot be read and does not offer to create an empty group over it.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC. This story completes the narrow working path (create a group, add a password, lock, unlock) on both systems.

**Not included:** Automatic lock; several groups; Touch ID and Windows Hello.

### KR-079 Give each vault key to the devices of its members

**As** the vault developer, **I want** vault keys wrapped for each device and replaceable, **so that** only the members of a vault can read it.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: SEC-V01, SEC-V07, SEC-V14, SEC-V18, SYN-10. Screens: none. Gaps: none
- Depends on: KR-074, KR-031
- Owner action needed: none
- Assumes: Q-04, Q-34, Q-40

**Accepted when**
1. Given a vault shared by two people with two devices each, when its key is distributed, then four wrapped copies exist, each made with HPKE MLKEM768-X25519, and each opens on one device only.
2. Given a personal vault, when its key is distributed, then copies are made only for devices of that person. A device of another member receives neither the key nor the records (working default VD-17).
3. Given a replaced vault key, when the remaining devices receive the new one, then new records use it and older records stay readable to them.
4. Given a device that has learned of a replacement, when it writes under the old key, then an error is returned. A record under the old key from a device that had not yet learned of the replacement is still accepted.
5. Given a replacement of a shared vault's key that is not signed by the administering device, a replacement of a personal vault's key that is not signed by a device of that person (Q-40), or one signed with a group signing key that a recovery has already replaced, when a device receives it, then it is refused.
6. Given a vault with 25 devices, when its key is distributed, then the wrapped copies take 29,200 bytes in total.

**Checked by:** Core tests with simulated devices.

**Not included:** Replacing the group key itself (KR-039); screens.

### KR-080 Sync every group in the background

**As** a member of a group, **I want** my changes exchanged with my group whenever another device can be reached, **so that** all devices show the same entries.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: SYN-01, SYN-02, SYN-05, SYN-08, SYN-09, SYN-11, NET-01, NET-02, NET-05, SEC-V18. Screens: none. Gaps: GAP-32, GAP-47
- Depends on: KR-070, KR-071, KR-058, KR-060, KR-049, KR-044
- Owner action needed: none
- Assumes: Q-03, Q-20

**Accepted when**
1. Given two devices on one network with the app running, when an entry is edited on one, then the edit is stored on the other without user action. The time this takes is recorded.
2. Given a group that is locked on the receiving device, when another device sends records, then they arrive and are shown after unlocking.
3. Given devices A and C that are never online together and device B that is online with each in turn, when A makes an edit, then C receives it from B. The administering device is off during the test.
4. Given a sync of 1,000 records over the local network, when that path is cut, then sync resumes through the relay and every record is present once.
5. Given no network, when the user adds, edits, searches and deletes entries, then all of this works, and the changes are sent after the network returns.
6. Given two groups on one device, when both sync, then each has its own `replica` instance, session and identity, and no session carries records of both.
7. Automated tests use a relay that the test starts itself, never a public one (NET-14).

**Checked by:** Core tests with several devices in one process, and a manual test between a Mac and a PC on one network and through the relay.

**Not included:** Sync while the app is not running; direct connections (phase 7).

### KR-081 Enter a joining code on the new device

**As** a person with a new device, **I want** to paste the code I was given, **so that** my device connects to the group from any network.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V06, NET-09. Screens: 1.6. Gaps: none
- Design: 1.6 Join: scan or paste code. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-076, KR-047
- Owner action needed: none
- Assumes: Q-07, Q-08

**Accepted when**
1. Given the welcome screen and both devices on one network, when the user chooses Join a Group and pastes a valid code, then the step for comparing numbers follows (screen 1.7, completed in KR-085).
2. Given two devices on two networks without a local path, when a valid code is pasted, then the same step follows through the relay.
3. Given a code with spaces, line breaks or lower-case letters, when it is pasted, then it is accepted. Text with a wrong check part is refused with a message before any connection is made.
4. Given an expired or used code, when it is tried, then the screen says Not Joined and advises the user to ask for a new code.
5. Given no connection to the other device, when the user tries to join, then a message names both possible causes, the network and the other device being offline, and offers another attempt.
6. Given an app that is closed before approval, when it starts again, then no group, key or entry of the join remains.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Reading a QR code by camera (phase 6); a second group on this device (KR-106).

### KR-082 Put secrets on the Mac clipboard with an expiry

**As** a member of a group, **I want** copied secrets kept out of clipboard history, **so that** they do not remain on my computer.

- Kind: technical
- Phase: 4. Systems: Mac
- Covers: SEC-V11. Screens: none. Gaps: GAP-28
- Depends on: KR-065, KR-004
- Owner action needed: none
- Assumes: Q-08

**Accepted when**
1. Given a secret, when it is copied, then the clipboard item has the types org.nspasteboard.ConcealedType and org.nspasteboard.TransientType beside the text.
2. The item is limited to this computer with the setting that phase 0 (KR-004) confirmed. If no setting works, then Settings states this limit beside the clearing time.
3. Given that the set time has passed and the clipboard still holds this item, when the timer ends, then the clipboard is emptied.
4. Given that the user has copied something else meanwhile, when the set time passes, then the clipboard is not changed.
5. Given that the item is still on the clipboard, when the app is closed before the set time, then the item is cleared.
6. Given a clipboard that cannot be written, when a secret is copied, then an error is returned and no success message appears.

**Checked by:** An automated test on a CI Mac, and a manual test with a second Apple device and a clipboard manager.

**Not included:** Screens.

### KR-083 Put secrets on the Windows clipboard with an expiry

**As** a member of a group, **I want** copied secrets kept out of clipboard history, **so that** they do not remain on my computer.

- Kind: technical
- Phase: 4. Systems: Windows
- Covers: SEC-V11. Screens: none. Gaps: GAP-28
- Depends on: KR-065, KR-004
- Owner action needed: none
- Assumes: Q-08, Q-13

**Accepted when**
1. Given a secret, when it is copied, then ExcludeClipboardContentFromMonitorProcessing is set, CanIncludeInClipboardHistory is 0 and CanUploadToCloudClipboard is 0.
2. Given that Windows clipboard history is on, when a secret is copied, then the Win+V list does not show it.
3. Given that the set time has passed and the clipboard still holds this item, when the timer ends, then the clipboard is emptied.
4. Given that the user has copied something else meanwhile, when the set time passes, then the clipboard is not changed.
5. Given that the item is still on the clipboard, when the app is closed before the set time, then the item is cleared.
6. Given that another program holds the clipboard open, when a secret is copied, then the app tries again for 1 second, then returns an error, and no success message appears.

**Checked by:** An automated test in CI for amd64 and arm64, and a manual check with clipboard history on.

**Not included:** Screens.

### KR-084 Show a joining code for another device of mine

**As** a member of a group, **I want** a joining code for my second computer, **so that** I can use my passwords there too.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V06, NET-10. Screens: 3.2, 3.3. Gaps: GAP-35
- Design: 3.2 Add: who is it for; 3.3 Add: joining code. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-078, KR-082, KR-083, KR-037
- Owner action needed: none
- Assumes: Q-07, Q-08

**Accepted when**
1. Given screen 3.2 (who the device is for), when the user chooses Me, then screen 3.3 shows a QR code and the same code as text. It says that the code works once and for the next 10 minutes (proposed).
2. Given the shown QR code, when an independent reader reads it, then it gives exactly the text shown, and that text is a valid esync pairing code (working default VD-23).
3. Given screen 3.3, when the user chooses Copy Code, then the text is put on the clipboard with the protection of a secret (KR-082, KR-083) and is cleared after 1 minute.
4. Given a shown code, when 10 minutes pass or the user chooses Cancel, then the code no longer works and the device stops listening at the temporary relay address (the address both devices derive from the code).
5. Given a code that was already used, when a second device uses it, then it is refused.
6. Neither the QR code nor the text contains the group key, and the code is not written to a log.
7. Given no network at all, when screen 3.3 opens, then it says that no device can connect now, and Cancel is available.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Inviting another person (KR-100); the numbers to compare (KR-085).

### KR-085 Compare the numbers on both screens before joining

**As** a member who adds a device or a person, **I want** to see the same number on both devices before I approve, **so that** an intercepted code does not let a stranger in.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V06, SEC-V16, SEC-V17. Screens: 1.7, 1.10, 3.4, 3.6. Gaps: none
- Design: 1.7 Join: compare numbers; 1.10 Join: stopped; 3.4 Add: compare numbers; 3.6 Add: stopped. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-084, KR-081
- Owner action needed: none
- Assumes: Q-07, Q-41

**Accepted when**
1. Given a new device that has connected with the code, when both screens are compared, then they show the same six digits. The inviting screen names the device and says whether it joins over the local network or through the relay.
2. Given matching numbers, when the user of the inviting device chooses Yes, Add, then the join continues. Without this choice, nothing of the group is sent to the new device.
3. Given the number on screen, when the user of the inviting device chooses No, Stop, then screen 3.6 appears there and screen 1.10 on the new device. The code is void, and the member list and keys are unchanged.
4. Given the number on the new device, when its user chooses The Numbers Differ, then the same two screens appear and the same things stay unchanged.
5. Given a test device placed between the two devices, when the join is tried, then the numbers differ or no number appears, and nothing of the group is sent.
6. Given a connection that is lost while the screens wait, when this is noticed, then both say so, nothing has been shared, and a new code is needed.
7. Given screen 3.6, when the user chooses Make New Code, then a different code is shown.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Sending the entries.

### KR-086 Choose a master password and receive the entries on the new device

**As** a person with a new device, **I want** to finish joining and see my passwords, **so that** I can work on this computer too.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SYN-01, SYN-10, SEC-V05, SEC-V07, VLT-13. Screens: 1.8, 1.9, 3.5. Gaps: GAP-53
- Design: 1.8 Join: create master password; 1.9 Join: receiving passwords; 3.5 Add: done. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-085, KR-079, KR-080
- Owner action needed: none
- Assumes: Q-03, Q-31

**Accepted when**
1. Given an approved join, when screen 1.8 appears, then it asks for a master password for this group, with the rules and advice of screen 1.3 (KR-076). The password may differ from that of the first device and is never sent.
2. Given a chosen password, when entries arrive, then screen 1.9 shows for each vault how many of its entries have arrived, and Open Vault works before all have arrived.
3. Given a finished join, when the user looks at the entries, then the entry created on the first device appears. An edit on either device appears on the other.
4. Given a finished join, when the inviting device shows screen 3.5, then it says that the device has joined. A third device accepts the new device without a code after its next sync.
5. Given a connection lost when half of the entries have arrived, when it returns, then the rest arrive and none is duplicated.
6. Given an app closed on screen 1.8 before a password is set, when it starts again, then no group keys are kept and joining starts again. The inviting device lists the device as not finished; the administering device offers its removal.
7. Given a full disk while entries arrive, when it happens, then a message appears, received entries stay usable, and receiving continues when space is free.

**Checked by:** An automated test of the vault core, and a manual check with one Mac and one PC, in both directions.

**Not included:** Showing people and devices (KR-098).

### KR-087 Copy a password or user name

**As** a member of a group, **I want** to copy a password without showing it, **so that** I can sign in on a website.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V10, SEC-V11, VLT-01. Screens: 2.2. Gaps: none
- Design: 2.2 Entry with one-time code. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-077, KR-082, KR-083
- Owner action needed: none
- Assumes: Q-08, Q-31

**Accepted when**
1. Given an entry, when the user chooses Copy Password, then the clipboard holds the password and the message names the entry and the clearing time. The interface never receives the password.
2. Given a copied password, when the default time of 1 minute (proposed) has passed, then the clipboard no longer holds it.
3. Given an entry with a user name, when the user chooses Copy beside it, then the clipboard holds the user name, which is not treated as a secret.
4. Given an entry without a password, when it is shown, then Copy Password is not available.
5. Given a clipboard that is not available, when the user chooses Copy Password, then a message says that nothing was copied.
6. Given a copied password, when the app is locked, then the clipboard is still cleared at the set time.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** The offer of the one-time code (KR-095); typing or pasting for the user.

### KR-088 Edit an entry with all its fields

**As** a member of a group, **I want** to change an entry and add notes, a website and my own fields, **so that** it stays correct.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-01, SEC-V10. Screens: 2.4, 2.5. Gaps: none
- Design: 2.4 New password with code setup; 2.5 Edit password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-077
- Owner action needed: none
- Assumes: Q-06

**Accepted when**
1. Given the new or edit form, when the user fills in name, user name, password, website, notes, vault and any number of named fields added with Add Field, then all values are shown again after saving.
2. Given the edit form, when it opens, then the password is hidden and the interface receives its value only when Show is chosen. Saving without Show keeps the password.
3. Given a change of one field, when the user saves, then only that field changes, also on a second simulated device that is given the new records.
4. Given changed values in the form, when the user chooses Cancel, then nothing changes.
5. Given that another device's change to the entry arrived while the form was open, when the user saves, then both edits are kept. The new record replaces only the version the form started from, and KR-096 defines which competing value is current.
6. Given an open form, when the group locks, then the form closes and unsaved values are discarded, and a message after unlocking says so.
7. Given a member who may only view the vault (a reader), when an entry of that vault is shown, then Edit and Delete are not available.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Changing the vault of an entry (KR-104); code setup (KR-094).

### KR-089 Suggest a strong password

**As** a member of a group, **I want** the app to suggest a password, **so that** I do not reuse one.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-02. Screens: 2.4, 2.5. Gaps: none
- Design: 2.4 New password with code setup; 2.5 Edit password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-077
- Owner action needed: none
- Assumes: Q-08, Q-31

**Accepted when**
1. Given the form of an entry, when the user chooses Suggest, then a password of 20 characters (proposed) appears, with lower-case letters, upper-case letters, digits and signs.
2. Given a suggested password, when the user chooses Suggest again, then a different one appears. A test with 10,000 generated passwords finds no duplicate.
3. The core generates the password with the random source of the operating system.
4. Given a password field that was already filled, when a suggestion replaced its value, then Undo brings the earlier value back, and nothing is stored before Save.
5. Given a test that replaces the random source with one that fails, when the user chooses Suggest, then a message appears and the field stays unchanged.

**Checked by:** An automated test of the core with a failing random source, and a manual check on both systems.

**Not included:** Settings for length or characters.

### KR-090 Search the entries

**As** a member of a group, **I want** to find an entry by part of its name, **so that** I do not have to scroll.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-01. Screens: 2.1, 2.8. Gaps: none
- Design: 2.1 Password list; 2.8 No search results. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-077
- Owner action needed: none
- Assumes: Q-31

**Accepted when**
1. Given a selected vault or list, when the user types in the search field, then the list shows every entry of it whose name, user name, website or vault name contains the text, without regard to upper or lower case.
2. Given entries with Greek or accented names, when the text is typed with or without the accent, then they are found.
3. Given text that matches nothing, when it is typed, then screen 2.8 (No search results) appears. Clearing the field shows the whole list again.
4. Given text that occurs only in a password, notes, an own field or a setup key, when it is searched, then no entry is found.
5. Given a store with 5,000 entries, when a search runs, then the result equals that of a direct comparison of all entries. The time it takes is recorded.
6. The search text is neither stored nor logged, and it is cleared when the app locks.
7. Given search results, when the user presses the Up and Down keys, then the selection moves through them.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Ranking of results; saved searches.

### KR-091 Delete an entry and restore it

**As** a member of a group, **I want** to delete an entry and bring it back, **so that** a mistake does not lose a password.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-01, SYN-03. Screens: 2.9, 2.11. Gaps: none
- Design: 2.9 Delete password; 2.11 Recently deleted. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-088
- Owner action needed: none
- Assumes: Q-08, Q-31

**Accepted when**
1. Given an entry, when the user chooses Delete, then screen 2.9 names the entry and vault and says that it is deleted for everyone who shares the vault. Cancel changes nothing.
2. Given a confirmed deletion, when the devices have synced, then the entry has left the list on all of them and appears in Recently Deleted with the time and the person.
3. Given a deleted entry, when the user chooses Restore, then it returns to its vault with its password, earlier passwords and code setup, if it has one.
4. Given another device that edited the entry without having seen the deletion, when both have synced, then the entry is present with that edit.
5. Recently Deleted states that entries are kept until they are restored. Nothing is removed automatically (working default VD-18).
6. Given a vault that is no longer available to the user, when Recently Deleted is shown, then entries of that vault are not listed.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Final deletion; automatic removal after a time (working default VD-18).

### KR-092 Look up and reuse an earlier password

**As** a member of a group, **I want** to see the earlier passwords of an entry, **so that** I can go back when a website refused the change.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-07, SEC-V10. Screens: 2.10. Gaps: none
- Design: 2.10 Previous passwords. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-088
- Owner action needed: none
- Assumes: Q-06

**Accepted when**
1. Given a password that was changed twice, when the user opens Previous Passwords, then both earlier values are listed, hidden, each with its last day of use and the person who replaced it.
2. Given the list, when the user chooses Show on one row, then only that value is sent to the interface.
3. Given an earlier password, when the user chooses Use Again, then it becomes the current password by a new record, and the replaced one joins the list.
4. Given an entry, when only another field is changed, then no row is added.
5. Given an entry without an earlier password, when the list is opened, then it says so.
6. Given a member who may only view the vault (a reader), when the list is opened, then the rows can be shown and Use Again is not available.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Deleting earlier values.

### KR-093 Compute one-time codes in the core

**As** the developer of the vault app, **I want** a core function that reads a setup key and returns the current one-time code, **so that** the codes match the codes that the website expects.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: VLT-10, VLT-12, SEC-V10. Screens: none. Gaps: GAP-46
- Depends on: KR-065
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the test vectors of RFC 6238 Appendix B (TOTP, the time-based one-time code standard), when the core computes them with SHA-1, SHA-256 and SHA-512, then every result equals the published 8-digit code.
2. Given a bare Base32 setup key written with spaces, with hyphens, in lower case or without padding, when the core reads it, then it accepts the key and uses SHA-1, 6 digits and a period of 30 seconds.
3. Given an `otpauth://totp` link, when the core reads it, then it takes the algorithm, the number of digits (6 or 8) and the period from the link.
4. Given invalid Base32, an empty key, an `otpauth://hotp` link, an unknown algorithm, a period of 0 or any other number of digits, when the core reads the input, then it refuses the input with a specific error.
5. Given an accepted key and a time supplied by the caller, when the caller asks for the code, then the result holds the code and the seconds that remain in its period at that time.
6. Given random and damaged links from a fuzz test, when the core reads them, then it does not crash and no error text contains the key.

**Checked by:** Tests of the vault core with the RFC 6238 vectors and a fuzz test.

**Not included:** Counter-based codes (HOTP); the camera; screens.

### KR-094 Set up a one-time code for an entry

**As** a member of a group, **I want** to paste the setup key of a website into its entry, **so that** I can sign in without my phone.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-10, VLT-12, SEC-V10. Screens: 2.4, 2.5. Gaps: GAP-43, GAP-44
- Design: 2.4 New password with code setup; 2.5 Edit password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-093, KR-088
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the entry form, when the user pastes a valid setup key or `otpauth://` link, then the current code and its remaining seconds appear before the entry is saved.
2. Given text that is not a complete key, when the user pastes it, then the form says so, shows no code, and does not allow saving until the text is corrected or removed.
3. Given the field for the setup key, when the user reads the help beside it, then it says to choose the website's option for a text key. It also advises a separate authenticator for banks and the main email account, because one opened vault would give both the password and the code.
4. Given an entry in a vault, when the user adds a code setup, then the form names who will see the code: only the user, or everyone with access to the chosen vault.
5. Given a saved entry with a code setup, when the user opens it for editing, then the form says that a code is set and offers Remove Code, and the saved key is never sent to the interface.
6. Given a saved entry with a code setup, when the user chooses Remove Code and saves, then the entry shows no code, and the other devices show no code after they sync.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** The camera (phase 6); reading a QR code from an image file.

### KR-095 See a one-time code and copy it after the password

**As** a member of a group, **I want** the app to offer the one-time code right after I copy the password, **so that** I can sign in without searching again.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-10, VLT-11, SEC-V10, SEC-V11. Screens: 2.1, 2.2, 2.3. Gaps: none
- Design: 2.1 Password list; 2.2 Entry with one-time code; 2.3 After Copy Password: Copy Code. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-094, KR-087
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given an entry with a code setup, when the user views it, then the current code and its remaining seconds are shown, and the code changes at the end of its period without any user action.
2. Given an entry with a code setup, when the user chooses Copy Password, then the confirmation message offers Copy Code for 30 seconds, and Copy Code puts the code that is valid at that moment on the clipboard.
3. Given an entry without a code setup, when the user views it or copies its password, then no code is shown and Copy Code is not offered.
4. Given an entry with a code setup, when the user chooses the copy action for the code on the entry or on its row in the list, then one action puts the code on the clipboard.
5. Given a copied code, when the clearing time of KR-087 has passed, then the clipboard no longer holds it, and it was excluded from clipboard history and the cross-device clipboard as KR-087 states for a password.
6. Given the Copy Code offer on screen, when the group locks, then the offer disappears.
7. Given two members of a shared vault whose device clocks are correct, when both view the same entry at the same moment, then both see the same code.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Typing the code for the user; the clock warning (KR-125).

### KR-096 Combine edits made on different devices

**As** a member of a group, **I want** no edit to be lost when two people change an entry while offline, **so that** both of us keep our work.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: SYN-03, SYN-04, SYN-12, SYN-14. Screens: none. Gaps: none
- Depends on: KR-075, KR-057
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given two devices that have not synced, when one changes the user name of an entry and the other changes its password, then both changes are current after sync and nothing is flagged.
2. Given independent edits to the same field, when the devices sync, then all show the value with the later timestamp as current (working default VD-24), the device identifier decides between equal timestamps, and the other value is kept and flagged.
3. Given three devices that edited one field independently, when they sync in any order, then all devices show one current value and keep the other two.
4. Given an edit made with knowledge of another edit, when the clock of the editing device is one day behind, then the newer edit is still current.
5. Given an entry that one device deletes and another edits at the same time, when they sync, then the entry remains with the edit.
6. Given a device with an unsent edit that was away for 100 days, when it returns and syncs, then the edit is present on all devices.
7. Given a randomised test with 1,000 orders of exchange, when each run finishes, then every device holds the same entries.

**Checked by:** Tests of the vault core with simulated devices and fixed random seeds; a failed test prints its seed.

**Not included:** The screen for choosing a value (KR-097).

### KR-097 Choose between two versions of an entry

**As** a member of a group, **I want** to see that somebody else changed the same password and to choose one value, **so that** all of us use the right one.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SYN-03, SYN-14. Screens: 2.6. Gaps: none
- Design: 2.6 Two versions. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-096, KR-077
- Owner action needed: none
- Assumes: Q-06

**Accepted when**
1. Given an entry with a competing value (two independent edits of one field), when the user looks at the list and opens the entry, then the list marks it, and the entry names the other person, the time between the two edits and which value is in use.
2. Given such an entry, when the user has not chosen yet, then each value can be shown and copied separately, and the interface has received no value that the user did not reveal.
3. Given such an entry, when the user chooses Keep Mine or the other value, then the choice becomes current on all devices, the mark disappears, and the value not chosen is in Previous Passwords.
4. Given three competing versions, when the user opens the entry, then all three are offered.
5. Given two people who choose without having seen each other's choice, when their devices sync, then the entry is marked again with the two choices and no value is lost.
6. Given a member with view access to the vault, when they open the entry, then they see the versions and cannot choose.
7. Given competing values in a field other than the password, when the user opens the entry, then they are shown and chosen in the same way, field by field.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** The rules that combine edits (KR-096).

### KR-098 See the people, devices and vaults of a group

**As** a member of a group, **I want** to see who belongs to the group and when each device last synced, **so that** I know who can read the vaults and which device is out of date.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-03, VLT-05, SYN-07. Screens: 3.1, 5.10. Gaps: none
- Design: 3.1 People, devices and vaults; 5.10 People in a group someone else manages. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-086
- Owner action needed: none
- Assumes: Q-04, Q-06, Q-34

**Accepted when**
1. Given a group, when the user opens screen 3.1, then it lists each person with their devices, the last sync time of each device, the shared vaults and the number of people in each, and it marks the current device.
2. Given the administering device (the one device that adds and removes people), when the user opens screen 3.1, then Add Device or Person, Remove and New vault are available.
3. Given any other device, when the user opens screen 5.10, then it names the administrator, offers only Add My Device, and shows no Remove or New vault.
4. Given a device that has not synced since it joined, when the list is shown, then the device is marked as never synced and no time is invented.
5. Given the screen is open, when a newer last sync time of another device arrives with normal sync, then the time is updated without a restart of the app.
6. Given other members with Personal vaults, when the user views the vaults of the group, then those Personal vaults are not listed.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Removing and inviting people; the access of each person.

### KR-099 Create a shared vault

**As** the administrator of a group, **I want** to create a vault for some of the people in my group, **so that** they can use its passwords and the others cannot.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-03, VLT-05, SEC-V16, SEC-V18. Screens: 3.10. Gaps: none
- Design: 3.10 New shared vault. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-098
- Owner action needed: none
- Assumes: Q-06, Q-34

**Accepted when**
1. Given screen 3.10 with a name and an access level for each person, when the administrator chooses Create, then the vault and its entries appear on the devices of the people with access after their next sync.
2. Given a person set to No access, when their devices sync, then they receive neither the key of the vault nor its records nor its name.
3. Given an empty name or a name that another vault of the group has, when the administrator tries to create the vault, then Create is not available and the reason is shown.
4. Given a new shared vault, when its access is shown, then the administrator has edit access to it.
5. Given a device that does not administer the group, when its user opens screen 3.1, then New vault is not offered, and other devices refuse a vault record signed by that device.
6. Given that the other devices are offline, when the administrator creates a vault, then it is created and sent at the next connection.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Renaming or deleting a vault; changing access later (KR-101).

### KR-100 Add another person to the group

**As** the administrator of a group, **I want** to invite a person and choose what they may use, **so that** we can share passwords without sending them to each other.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-03, VLT-05, SEC-V16, NET-09. Screens: 3.2, 3.3, 3.4, 3.5. Gaps: none
- Design: 3.2 Add: who is it for; 3.3 Add: joining code; 3.4 Add: compare numbers; 3.5 Add: done. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-099
- Owner action needed: none
- Assumes: Q-06, Q-07, Q-34

**Accepted when**
1. Given screen 3.2, when the administrator chooses Someone else and enters a name and the access for each shared vault, then the joining code, the number comparison and the approval follow in the same way as for a further device of their own (WALKTHROUGH.md, section 3).
2. Given an approved invitation, when the new device has received its data, then the person has one device, their own empty Personal vault and only the shared vaults that were chosen.
3. Given the new person's Personal vault, when the administrator looks at any screen or at the local store of the administering device, then that vault never appears.
4. Given an invited device on another network, when it joins with the code, then it joins through the relay.
5. Given an empty name or a name that a person in the group already has, when the administrator fills in screen 3.2, then Continue is not available.
6. Given an invitation that was stopped or has expired, when the administrator looks at the group, then the person is not in it and the chosen access was not kept.
7. Given a device that does not administer the group, when its user adds a device or person, then only Me is offered.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC, with one join between two networks.

**Not included:** Changing access later.

### KR-101 Change what a person can see and edit

**As** the administrator of a group, **I want** to change the access of a person to each shared vault, **so that** their access matches what they need.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-05, SEC-V07, SEC-V16. Screens: 3.7, 3.11. Gaps: none
- Design: 3.7 What a person can see; 3.11 Who can use a vault. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-100
- Owner action needed: none
- Assumes: Q-04, Q-06, Q-34

**Accepted when**
1. Given screen 3.7 (one person's access to each shared vault) and screen 3.11 (all people of one vault), when the administrator changes access on one, then the other shows the same change.
2. Given a person with Can edit, when the administrator sets Can view, then after sync their devices offer no editing, and other devices refuse a record that they sign later.
3. Given a person with Can view, when the administrator sets No access, then the vault key is replaced and the app offers the list of passwords that the person could read.
4. Given screen 3.11, when the administrator reads it, then it says that a person with view access can still copy passwords.
5. Given the administrator's own access, when they try to reduce it, then the app does not allow it.
6. Given an edit made offline before the person learned of the change, when it reaches devices that know the change, then they refuse it, and the person's own device shows it as not accepted.
7. Given a member who does not administer the group, when they open screen 3.11, then it shows no controls.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Access to single entries (working default VD-05).

### KR-102 Remove a device or a person

**As** the administrator of a group, **I want** to remove a lost device or a person, **so that** they receive no further passwords.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-03, VLT-05, SEC-V07, SEC-V16. Screens: 3.8, 3.7. Gaps: GAP-31, GAP-51
- Design: 3.8 Remove device; 3.7 What a person can see. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-100, KR-059
- Owner action needed: none
- Assumes: Q-04, Q-40

**Accepted when**
1. Given a device in the group, when the administrator chooses Remove, then screen 3.8 names the device and the group and says that the copy on that device is deleted when it next connects, but that a copy could survive.
2. Given the confirmation, when the removal of a device is made, then the group key and the keys of all vaults that the device held are replaced automatically (working default VD-19), and other devices that know of the removal refuse its sessions.
3. Given a person in the group, when the administrator removes the person, then the same happens for all devices of that person.
4. Given remaining devices that have not confirmed the removal, when the administrator opens screen 3.1, then it shows which ones they are and says that they may still accept the removed device.
5. Given an administering device without a connection, when the administrator removes a device, then the removal is stored, shown as not yet sent, and sent at the next connection.
6. Given the administering device itself, when the administrator tries to remove it, then the app refuses and says to move the management of the group first.
7. Given screen 3.8, when the administrator chooses Cancel, then nothing changes.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** The list of passwords to change (KR-103); deletion on the removed device (KR-126); a new scan of a code on each remaining device (optional in VD-19).

### KR-103 List the passwords to change after a removal

**As** the administrator of a group, **I want** a list of what the removed person or device could read, **so that** I can change those passwords on the websites.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-06. Screens: 3.9. Gaps: GAP-51
- Design: 3.9 Passwords to change. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-102, KR-093
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a removed person who had access to two shared vaults, when screen 3.9 is shown, then it lists every entry of these two vaults and no other entry, including entries deleted before the removal, which are marked.
2. Given a removed device of the administrator's own, when screen 3.9 is shown, then the list also includes the entries of the administrator's Personal vault.
3. Given a listed entry with a one-time code setup, when the list is shown, then its row says that the entry also needs a new code setup.
4. Given screen 3.9, when the administrator reads its text, then it says that the app deletes the copy when that device next connects, and that a copy could survive.
5. Given a listed entry, when its password is changed after the removal, then its row is marked as changed; the administrator can also mark a row by hand.
6. Given rows that are not yet done, when the app is closed and the group is unlocked again, then the rows are still there and screen 3.1 shows how many remain.
7. Given a removed person who had access to no shared vault, when the removal is done, then the app says that no password needs to be changed.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Changing passwords on websites automatically.

### KR-104 Move an entry to another vault of the group

**As** a member of a group, **I want** to move an entry from my personal vault to a shared vault, **so that** other people in the group can use it.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-04. Screens: 5.11. Gaps: none
- Design: 5.11 Move or copy, with warning. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-099, KR-088
- Owner action needed: none
- Assumes: Q-31

**Accepted when**
1. Given an entry in the Personal vault, when the user moves it to a shared vault, then it exists only in the shared vault, with its values, its earlier passwords and its code setup.
2. Given a chosen destination vault, when the confirmation is shown, then it says that everyone with access to that vault will see the entry and its earlier passwords.
3. Given a second member of that vault, when their device syncs, then the entry appears on it.
4. Given vaults where the user has only view access, when the user moves entries, then those vaults are not offered as destination and their entries cannot be moved.
5. Given another device that edits the entry in the old vault without knowing of the move, when the devices sync, then that edit is kept as an entry in the old vault and no value is lost.
6. Given a move in progress, when the app is closed by force, then after the next start the entry is in one vault or in both, and never in none.
7. Given an entry in a shared vault, when the user moves it to the Personal vault, then the screen says that members who already received it may keep a copy.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Copying to another group (KR-109).

### KR-105 Add a second, separate group

**As** a person with a home and an office, **I want** to create another group with its own master password, **so that** the two stay separate.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-13, SEC-V05, SEC-V18, NET-11. Screens: 5.1, 5.2, 5.3. Gaps: GAP-47, GAP-53
- Design: 5.1 Add a group: new or join; 5.2 New group; 5.3 New group: create its master password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-078
- Owner action needed: none
- Assumes: Q-31

**Accepted when**
1. Given a device with the group Home, when the user chooses Add Group, New group, the name Office and a master password of at least 12 characters (proposed), then a group with this person, this device and a Personal vault exists beside Home.
2. Given the two groups, when their data is compared, then the identifiers, device key pairs, group keys, group signing keys, recovery keys, vault keys and relay addresses all differ.
3. Given screen 5.3, when the user reads it, then it says that the password opens only this group on this device, that it should differ from the others, and that the same password for all lets one password open every group; the app does not compare the passwords.
4. Given a name that another group on this device has, when the user enters it, then Continue is not available.
5. Given the steps for a new group, when the user cancels or the app is closed before the last step, then Home is unchanged and no partial group remains.
6. Given entries created in Office, when the data of Home is searched, then none of them is found.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Joining a second group (KR-106); lists for each group (KR-108).

### KR-106 Join another group on the same device

**As** a person who already uses one group, **I want** to join a group that somebody else manages, **so that** I have both groups in one app.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-13, SEC-V06, SEC-V18, NET-11. Screens: 5.4, 1.8. Gaps: GAP-47
- Design: 5.4 Join another group; 1.8 Join: create master password. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-105, KR-086
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a device with one group, when the user pastes a joining code on screen 5.4, then the number comparison, the new master password and the receiving of entries follow, and both groups are listed afterwards.
2. Given the joined group, when its keys and addresses are compared with those of the first group, then the device uses new key pairs, a different device identifier and a different relay address.
3. Given the join, when all data sent to the new group is compared with the data of the first group, then it contains no name, identifier or number of the first group.
4. Given a code of a group that this device already belongs to, when the user pastes it, then the app refuses it with a message and nothing changes.
5. Given a join that is stopped or fails, when the user returns to the app, then the first group is unchanged and still open.
6. Given a device that administers Home and is an ordinary member of Office, when the user works in each group, then each group shows only the actions allowed there.

**Checked by:** An automated test of the vault core that compares all sent data, and a manual check on a Mac and a Windows PC.

**Not included:** The limits of keeping relay traffic of two groups apart (KR-115).

### KR-107 Open and lock each group on its own

**As** a member of several groups, **I want** to open one group and leave another one locked, **so that** colleagues cannot see my home passwords.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-18, SEC-V05, SEC-V08, SYN-08. Screens: 1.12, 5.6, 5.7. Gaps: none
- Design: 1.12 Locked; 5.6 One group open, one locked; 5.7 Unlock a locked group. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-105
- Owner action needed: none
- Assumes: Q-03

**Accepted when**
1. Given two locked groups on screen 1.12, when the user chooses one and enters its master password, then that group opens and the other stays locked.
2. Given a locked group, when the user looks at the app, then the sidebar shows only its name with Unlock, the list says that the group is locked, and its entries are in no list, count or search.
3. Given one open and one locked group, when the user enters the right password on screen 5.7, then the entries of the second group appear and the first stays open; with a wrong password both groups keep their state.
4. Given open groups, when the user chooses Lock All Groups, then all close in one action and screen 1.12 appears.
5. Given two open groups, when the user locks one, then the other stays open; if it was the last open group, screen 1.12 appears.
6. Given a locked group, when a record for it arrives, then the record is stored and is visible after unlocking.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Touch ID and Windows Hello; the automatic lock.

### KR-108 List entries of all groups, one group or one vault

**As** a member of several groups, **I want** to see all entries together or those of one group only, **so that** I can find an entry and know where it belongs.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-14. Screens: 2.1, 5.5. Gaps: none
- Design: 2.1 Password list; 5.5 Passwords of one group. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-105
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given two open groups, when the user chooses All Passwords, then the list shows the entries of both and names the group of each entry.
2. Given the sidebar, when the user chooses a group or a vault, then the list shows only its entries and the count matches the list.
3. Given only one group on the device, when the list is shown, then no row shows a group name.
4. Given a selected list, when the user creates an entry, then the form shows its vault, its group and who can see it, and the preset choice follows the selected list.
5. Given a selected group, when that group locks, then the view changes to All Passwords and nothing of the group stays visible.
6. Given two groups that each have a vault with the same name, when the sidebar is shown, then both vaults are listed separately and can be told apart.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Sorting chosen by the user, or folders.

### KR-109 Copy an entry to another group after a warning

**As** a member of several groups, **I want** a warning before I copy an entry to my other group, **so that** I know who will be able to read it.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-15. Screens: 5.11. Gaps: GAP-48
- Design: 5.11 Move or copy, with warning. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-104, KR-108
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given an entry, when the user chooses a vault of another group as destination, then only Copy is offered, not Move.
2. Given that choice, when the warning is shown, then it names the receiving group and the people who can read the copy, and says that later changes to one entry do not reach the other.
3. Given a confirmed copy, when both groups are inspected, then the original is unchanged, and the other group has a new entry with a new identifier and the current values, without the earlier passwords.
4. Given a copied entry, when the password of the original is changed, then the copy keeps the old value.
5. Given a locked receiving group, when the user chooses a destination, then its vaults are not offered and the screen says that the group must be opened first.
6. Given vaults of the other group where the user has only view access, when the user chooses a destination, then those vaults are not offered.
7. Given the warning, when the user cancels, then neither group has a new record.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Links or reminders between copies (GAP-48).

### KR-110 Set the automatic lock and the clearing time

**As** a member of a group, **I want** the app to lock itself when I am away, **so that** an app that I left open does not show my passwords.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V08, SEC-V11. Screens: 4.1. Gaps: none
- Design: 4.1 Settings. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-078, KR-087
- Owner action needed: none
- Assumes: Q-08, Q-31

**Accepted when**
1. Given Settings, when the user chooses the lock time (2, 5, 15 or 60 minutes, first value 5) and the clearing time (30 seconds, 1 or 2 minutes, first value 1 minute), all values proposed, then both are kept after a restart and apply to all groups on this device.
2. Given open groups, when Krypton receives no keyboard or pointer input for the set lock time, then all groups lock.
3. Given open groups, when the computer goes to sleep or its screen is locked, then all groups are locked before their content can be seen again.
4. Given a running wait, when the system clock is set forward or back, then the lock still follows the time that has really passed.
5. Given a computer that was asleep for longer than the lock time, when it wakes, then the groups are locked.
6. Given a secret on the clipboard, when the user changes the clearing time, then the earlier time still applies to that secret.
7. Given a damaged settings file, when the app starts, then it starts and uses the first values.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC, with sleep and screen lock tried on each system.

**Not included:** Different times for each group.

### KR-111 Print the recovery kit of a group

**As** the administrator of a group, **I want** to print a recovery kit for my group, **so that** I can manage the group again if this computer is lost.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-09, VLT-17, SEC-V19. Screens: 1.4. Gaps: GAP-50
- Design: 1.4 Print recovery kit. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-076
- Owner action needed: none
- Assumes: Q-02, Q-11, Q-32

**Accepted when**
1. Given a new group with its master password set, when screen 1.4 appears, then it offers Print and Save as PDF, and the page holds the group's name, the creation date, the secret code of the kit as text and as a QR code, and short instructions.
2. Given the printed page, when a person reads it, then it says that whoever holds the kit can manage the group and open its backups.
3. Given the text code, when one character is typed wrongly, then the check part of the code detects the mistake.
4. Given two groups on one device, when both kits are printed, then they carry different group names and different codes.
5. Given that printing is cancelled or no printer is present, when the user returns, then the screen is still there and both choices are still available.
6. Given that a kit was printed or saved, when the app folder, the temporary folder and the log are searched, then none contains the code; after Save as PDF, the app says to print the file and then delete it.
7. Given a group whose kit has already been checked, when the user looks for a way to print it again, then there is none, and the app explains that the recovery key is no longer on the device.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC, with one kit printed on paper from each system.

**Not included:** Checking the kit (KR-113); a member's own kit (KR-122).

### KR-112 Write and read the encrypted backup of a group

**As** the developer of the vault app, **I want** a backup file that only the recovery kit of its group opens, **so that** a lost computer does not mean a lost group.

- Kind: technical
- Phase: 4. Systems: Linux CI, Mac, Windows
- Covers: VLT-08, VLT-17, VLT-19, SEC-V01, SEC-V18. Screens: none. Gaps: none
- Depends on: KR-075, KR-079, KR-042
- Owner action needed: none
- Assumes: Q-02, Q-11, Q-33

**Accepted when**
1. Given a device that holds only the public half of the recovery key, when it writes a backup and the backup is opened with the kit, then it gives the same member list, vaults, entries, earlier passwords and code setups.
2. Given the kit of another group, a code with one wrong character or a file with one changed byte, when the file is opened, then it is refused with an error and no content is returned.
3. Given a group with a member other than the administrator, when the group backup is written, then it contains neither the records nor the key of that member's Personal vault.
4. Given a backup file, when it is read, then it states a format version and an algorithm version, and an unknown version is refused.
5. Given a backup file, when its bytes are searched, then the group name, entry titles and URLs do not appear in clear text.
6. Given a disk that becomes full while the file is written, when the write stops, then no file with the final name remains and an earlier backup is unchanged.
7. Given a file written on a Mac, when it is opened on Windows, then it gives the same content, and the reverse also works.

**Checked by:** Tests of the vault core, with a fixed example file kept in the repository.

**Not included:** Screens; automatic backups.

### KR-113 Prove that the printed kit works

**As** the administrator of a group, **I want** to type the recovery kit back and have it tested, **so that** I do not find a mistake only when I need the kit.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-09, SEC-V19. Screens: 1.5. Gaps: GAP-50
- Design: 1.5 Check recovery kit. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-111, KR-112
- Owner action needed: none
- Assumes: Q-11, Q-32, Q-35

**Accepted when**
1. Given a printed kit, when the user types its code on screen 1.5, then the app writes a small test backup, opens it with the typed code and says that the kit works.
2. Given a successful check, when a test searches the data folder and the key store and inspects the state of the app, then the recovery key is in none of them.
3. Given a mistyped code or the kit of another group, when the user enters it, then a message appears, the key is kept and the user can try again.
4. Given screen 1.5, when the user chooses Do This Later, then the group can be used, is stored as Not tested yet, keeps the recovery key wrapped under the master password, and offers the check again after the next unlock.
5. Given an app that was closed between printing and checking, when the group is unlocked next, then printing and checking are both offered again.
6. Given screen 1.5, when the user reads it, then it says that a kit lost after the check cannot be replaced without the old one, and that a new group is then the way out.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Replacing the kit after the management has moved (KR-123).

### KR-114 See and change the settings of a group

**As** a member of a group, **I want** one place for the settings of each group, **so that** I know who manages it and what I can change.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-13, VLT-09. Screens: 5.8, 5.9. Gaps: GAP-50
- Design: 5.8 Settings of a group you manage; 5.9 Settings of a group someone else manages. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-098, KR-105, KR-113
- Owner action needed: none
- Assumes: Q-32, Q-35

**Accepted when**
1. Given a group that I manage, when I open screen 5.8, then it shows the name with Rename, people and devices, the recovery kit with the date of its last test or Not tested yet, the relay, the sync status and the settings of this device.
2. Given a group that somebody else manages, when I open screen 5.9, then it names that person and has no Rename, group recovery kit or move of management.
3. Given screen 5.8, when the administrator renames the group, then the new name appears on all devices of the group after sync.
4. Given an empty name or the name of another group on this device, when the administrator enters it, then Rename is not available.
5. Given a rename record signed by a device that does not administer the group, when another device receives it, then it refuses the record.
6. Given Test Kit on screen 5.8, when a correct kit is typed, then the date of the last test changes and the recovery key does not stay on the device; a wrong kit gives a message and the date does not change.
7. Given a locked group, when the user opens its settings, then they open only after unlocking; a row whose function is not yet built does not appear.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** The functions behind the rows, which have their own stories.

### KR-115 Choose the relays of a group

**As** the administrator of a group, **I want** to use another relay list for a group, or no relay, **so that** my group does not depend on one operator.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: NET-07, NET-11, NET-12, NET-13, NET-14. Screens: 5.8, 5.9, 1.6, 4.1. Gaps: GAP-49, GAP-36
- Design: 5.8 Settings of a group you manage; 5.9 Settings of a group someone else manages; 1.6 Join: scan or paste code; 4.1 Settings. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-114
- Owner action needed: none
- Assumes: Q-20, Q-36

**Accepted when**
1. Given a new group, when it uses a relay, then it uses Tailscale's public list from the copy in the app (VD-25), refreshes it at most once a day, and keeps the last valid copy when a refresh fails.
2. Given screen 5.8, when the administrator enters the https address of another list that is valid, then the address becomes part of the group's signed settings, the group's devices use it after sync, and other groups do not change.
3. Given an address that does not answer or returns an invalid list, when the administrator enters it, then a message appears and the earlier list stays in use.
4. Given the setting Off (local network only), when the group syncs, then it opens no relay connection and still syncs on the local network.
5. Given screen 5.8, when the user reads it, then it says that the relay operator sees IP addresses and times and could link two groups on this device, and that a separate list for each group reduces this.
6. Given a group with its own list, when a new device joins it, then the address is entered on screen 1.6 or 5.4; without it, a message says that the other device was not found.
7. Given a test relay that refuses the app, when the traffic is captured, then the app gives its own name, waits 1 second after the first refusal and doubles the wait to at most 5 minutes (proposed), with the random variation that KR-044 defines.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC, with a test relay only.

**Not included:** A relay run by the project.

### KR-116 Open a group with Touch ID

**As** a member of a group, **I want** to open a group with Touch ID, **so that** I do not have to type its master password each time.

- Kind: user
- Phase: 4. Systems: Mac
- Covers: SEC-V05, VLT-18. Screens: 1.3, 1.12, 5.7, 5.8. Gaps: GAP-53
- Design: 1.3 Create master password; 1.12 Locked; 5.7 Unlock a locked group; 5.8 Settings of a group you manage. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-107, KR-114, KR-003
- Owner action needed: OA-4: only if KR-003 shows that a Developer ID signature is needed
- Assumes: Q-37

**Accepted when**
1. Given Touch ID switched on for Home and not for Office, when the user uses Touch ID, then only Home opens and Office stays locked and asks for its password.
2. Given Touch ID switched on for a group, when the group is opened with it, then the key that unlocks the group comes from the system key store, which releases it only after a successful check.
3. Given a Mac without a Touch ID sensor or without an enrolled finger, when the user looks at the switch, then it is not available, and the master password still opens the group.
4. Given a Touch ID check that is cancelled or fails, when it ends, then the group stays locked and the user can enter the password.
5. Given Touch ID switched on for a group, when the user switches it off, then the stored unlocking key is deleted and Touch ID no longer opens the group.
6. Given a finger enrolled in macOS after the switch was turned on, when it is used, then the result is the one recorded by KR-003, and the text at the switch says that everyone enrolled on this computer can open the group.
7. Given Touch ID switched on, when the computer is restarted and the user enters the master password, then the password still opens the group.

**Checked by:** A manual check on a Mac with the sensor, and a test of the vault core with a replacement for the system check.

**Not included:** Windows Hello (KR-117).

### KR-117 Open a group with Windows Hello

**As** a member of a group, **I want** to open a group with Windows Hello, **so that** I do not have to type its master password each time.

- Kind: user
- Phase: 4. Systems: Windows
- Covers: SEC-V05, VLT-18. Screens: 1.3, 1.12, 5.7, 5.8. Gaps: GAP-53
- Design: 1.3 Create master password; 1.12 Locked; 5.7 Unlock a locked group; 5.8 Settings of a group you manage. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-107, KR-114, KR-003
- Owner action needed: none
- Assumes: Q-13

**Accepted when**
1. Given Windows Hello switched on for Home and not for Office, when the user uses Windows Hello, then only Home opens and Office stays locked and asks for its password.
2. Given Windows Hello switched on for a group, when the group is opened with it, then the key that unlocks the group comes from the system key store, which releases it only after a successful check.
3. Given a PC where Windows Hello is not set up, when the user looks at the switch, then it is not available, and the master password still opens the group.
4. Given a Windows Hello check that is cancelled or fails, when it ends, then the group stays locked and the user can enter the password.
5. Given Windows Hello switched on for a group, when the user switches it off, then the stored unlocking key is deleted and Windows Hello no longer opens the group.
6. Given a face or finger enrolled in Windows after the switch was turned on, when it is used, then the result is the one recorded by KR-003, and the text at the switch says that everyone enrolled on this computer can open the group.
7. Given Windows Hello switched on, when the computer is restarted and the user enters the master password, then the password still opens the group.

**Checked by:** A manual check on a Windows PC with the sensor, and a test of the vault core with a replacement for the system check.

**Not included:** Touch ID (KR-116).

### KR-118 Change the master password of a group

**As** a member of a group, **I want** to change the master password of one group, **so that** an exposed password no longer opens it on this device.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V05. Screens: 4.2. Gaps: GAP-53
- Design: 4.2 Change the master password of a group. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-116, KR-117
- Owner action needed: none
- Assumes: Q-09, Q-10, Q-31

**Accepted when**
1. Given screen 4.2, when the user enters the right current password and twice a new one of at least 12 characters (proposed), then after locking only the new password opens the group.
2. Given a wrong current password, when the user tries to change it, then a message appears and nothing changes.
3. Given a new password that is too short or differs between the two fields, when the user fills in the screen, then Change is not available.
4. Given other groups on this device and the same group on other devices, when the password is changed, then they keep their passwords, and the screen says so.
5. Given a changed password, when the store and the sync traffic are inspected, then no entry was encrypted again and no record was sent to other devices.
6. Given a power loss or a full disk during the change, when the app starts again, then either the old or the new password opens the group.
7. Given Touch ID or Windows Hello switched on for the group, when the password has been changed, then it still opens the group.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Recovering a forgotten password.

### KR-119 Back up a group to a file

**As** the administrator of a group, **I want** to save an encrypted copy of the group, **so that** I can bring it back if all devices fail.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-08, VLT-17. Screens: 4.4. Gaps: none
- Design: 4.4 Backup. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-113, KR-110
- Owner action needed: none
- Assumes: Q-11, Q-33

**Accepted when**
1. Given screen 4.4, when the administrator chooses a group, Back Up Now and a place, then one file for this group is written, read back and compared before the app reports success.
2. Given several groups, when the dialog is shown, then it lists each open group with the date of its last backup; a locked group is not offered and the reason is shown.
3. Given a recovery kit that has not been tested, when the administrator starts the first backup, then the app asks for the kit check first.
4. Given the backup dialog, when the administrator reads it, then it says that only the kit of this group opens the file and that the file should be kept away from this device.
5. Given a full disk, or a USB drive that is removed during writing, when the backup fails, then a message appears, no incomplete file remains and the date of the last backup does not change.
6. Given a device that does not administer the group, when its user opens screen 4.4, then the group backup is not offered.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Scheduled backups; a member's personal backup (KR-122).

### KR-120 Restore a group from a backup

**As** the administrator of a group, **I want** to open a backup with its recovery kit, **so that** lost entries come back.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-08, VLT-09, VLT-17. Screens: 4.5. Gaps: none
- Design: 4.5 Restore a backup. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-119
- Owner action needed: none
- Assumes: Q-11, Q-33

**Accepted when**
1. Given a chosen file and the entered kit, when screen 4.5 opens the file, then it names the group, the date and the number of entries before anything changes, and Cancel changes nothing.
2. Given a restore into the same group, when it finishes, then missing and deleted entries are back, and entries changed since the backup keep their newer values.
3. Given restored entries, when the other devices sync, then they receive them.
4. Given the kit of another group, a wrong code or a damaged file, when the user tries to restore, then the app refuses with a message and nothing changes.
5. Given a backup of a group that this device does not hold, when the user tries to restore it, then a message says so and nothing changes (KR-121 adds this case).
6. Given a full disk, or an app that is closed during the restore, when the app is used again, then the earlier state remains, and repeating the restore creates no duplicates.
7. Given a backup taken on a Mac, when it is restored on Windows, then the restore works, and the reverse also works.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Restoring single entries.

### KR-121 Take over a group with the recovery kit

**As** the holder of a recovery kit, **I want** to manage the group from another computer after the first one is lost, **so that** the group continues without the lost device.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-09, SEC-V07, SEC-V16, SEC-V19. Screens: 1.11. Gaps: GAP-41
- Design: 1.11 Use the recovery kit. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-120, KR-102
- Owner action needed: none
- Assumes: Q-02, Q-11, Q-33, Q-34

**Accepted when**
1. Given another device that is already in the group and can reach a group device, when the user enters the kit on screen 1.11, then the app asks for a master password for this group and fetches the latest member list.
2. Given a new device, or no group device in reach, when the user enters the kit, then the app asks for the backup file and restores the group from it (WALKTHROUGH.md, section 9).
3. Given the fetched or restored member list, when it is shown, then the user removes the lost device and any device they do not know before the takeover is finished.
4. Given a finished takeover, when the remaining devices sync, then the group signing key, recovery key, group key and vault keys are new, and they accept the change and refuse the lost device.
5. Given the finished takeover, when the new kit has been printed and checked, then devices that know the change refuse the old kit.
6. Given a later change signed with the old group signing key, when a device that knows the recovery receives it, then it ignores the change.
7. Given a wrong kit, or neither a reachable device nor a backup, when the user tries to take over, then a message appears and nothing changes. A vault whose key has not arrived is shown as waiting until a device that holds the key syncs.

**Checked by:** An automated test of the vault core with a simulated lost device that signs a competing change, and a manual check on a Mac and a Windows PC.

**Not included:** Help when both the kit and the administering device are lost: the app says that this cannot be repaired.

### KR-122 Back up my personal vault with a kit of my own

**As** a member who does not administer the group, **I want** a recovery kit and a backup for my Personal vault, **so that** I do not lose the vault if I forget my master password.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-19, VLT-17, SEC-V18. Screens: 1.4, 1.5, 4.4, 4.5, 5.9. Gaps: GAP-54
- Design: 1.4 Print recovery kit; 1.5 Check recovery kit; 4.4 Backup; 4.5 Restore a backup; 5.9 Settings of a group someone else manages. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-120, KR-114
- Owner action needed: none
- Assumes: Q-11, Q-16, Q-32

**Accepted when**
1. Given a member who has joined, when the app offers an own kit after joining and on screen 5.9, then the member can skip it, and the text says that the administrator can let them join again but cannot open their Personal vault.
2. Given an own kit, when it is printed and checked in the same way as a group kit, then its page says that it opens only the personal backup of this member in this group.
3. Given a backup of the Personal vault, when the own kit is used, then it opens; the group kit does not open it, and the own kit does not open the group backup.
4. Given screen 1.11, when the member's own kit is entered, then it is refused, because it cannot appoint an administering device.
5. Given a member who was removed and joined again on the same computer, when they restore the personal backup, then its entries are added to the new Personal vault.
6. Given a wrong kit or a damaged file, when the member tries to restore, then the app refuses with a message and nothing changes.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Backups of shared vaults by members.

### KR-123 Move the management of a group to another device

**As** the administrator of a group, **I want** to hand the management to another device, **so that** I can replace this computer or leave the group.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V16, SEC-V19, VLT-13. Screens: 4.6. Gaps: none
- Design: 4.6 Move group management. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-113, KR-040
- Owner action needed: none
- Assumes: Q-06, Q-33, Q-34, Q-39

**Accepted when**
1. Given screen 4.6, when the administrator chooses an enrolled device and confirms Move, then after its next sync the target shows You manage it, and this device no longer offers adding or removing people (one administering device, working default VD-07).
2. Given screen 4.6, when the administrator reads it before confirming, then it says that the recovery kit must be handed over, and that the kit opens earlier group backups, which contain the current administrator's Personal vault.
3. Given a finished move, when a device that knows of it receives a membership change signed with the old group signing key, then it refuses the change.
4. Given a target that is offline, when the administrator confirms, then the move is shown as waiting, this device keeps the management until the target accepts, and at no time do two devices hold it.
5. Given the new administrator, when they enter the old kit on screen 5.8, then a new kit is made, printed and checked, and the old one is refused.
6. Given a target whose owner lacks a shared vault, when the administrator moves the management, then the screen says before confirming that this person receives access to all shared vaults.
7. Given a group with only one device, when the administrator opens screen 4.6, then Move is not available and the reason is shown.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Several administering devices (working default VD-07).

### KR-124 Import passwords from a CSV file

**As** a person who changes from another password app, **I want** to import my passwords from a file, **so that** I do not have to type them again.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-08, VLT-10. Screens: 4.3, 2.7. Gaps: none
- Design: 4.3 Import passwords; 2.7 No passwords yet. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-094, KR-110
- Owner action needed: none
- Assumes: Q-11, Q-12

**Accepted when**
1. Given a CSV file with a header row, when the user chooses it, then the app assigns the columns it knows, and the user can correct the columns for name, user name, password, website, notes and code setup before importing.
2. Given the assigned columns, when the app shows the preview, then it gives the number of new entries, of identical entries to be skipped and of entries with a code, and asks for the vault.
3. Given the preview, when the user imports, then the shown number of entries is added, and importing the same file again adds none.
4. Given a line with a wrong number of fields or an invalid setup key, when the file is imported, then the app lists it with its line number and reason without showing any password, and imports the other lines.
5. Given fields with commas, quotes or line breaks, Greek text or a byte order mark at the start of the file, when the file is imported, then the values are read correctly.
6. Given a file without a header row, not in UTF-8 or without entries, when the user chooses it, then the app refuses it with a message and adds nothing.
7. Given a disk that becomes full during the import, when the import fails, then no entry of the file is added. After a successful import the app advises the user to delete the CSV file.

**Checked by:** Tests of the vault core with sample files, and a manual check on a Mac and a Windows PC.

**Not included:** Formats other than CSV; export to clear text.

### KR-125 See the sync status and a wrong clock

**As** a member of a group, **I want** to see when each device last synced and whether my clock is wrong, **so that** I know whether my passwords and codes are current.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: SYN-02, SYN-06, SYN-07, SYN-13, NET-05. Screens: 4.7. Gaps: GAP-45
- Design: 4.7 Sync status and clock warning. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-093, KR-098, KR-033, KR-056
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given screen 4.7, when the user opens it, then it shows for each group whether the relay and the local network are reached, and the last sync time of this device and of every other device.
2. Given no network, when the user opens screen 4.7, then it says that work can continue and that changes will be sent later, and Try Again starts an attempt at once.
3. Given a device with no code setup whose clock differs from the other devices by more than 2 minutes, when they sync, then a warning gives the difference and says to switch on automatic time; at 119 seconds there is no warning.
4. Given a device with at least one entry with a one-time code, when its clock differs by more than 30 seconds (proposed), then the warning appears and says that codes will be wrong; at 29 seconds there is no warning.
5. Given a clock warning, when the clock has been corrected and the next sync is done, then the warning disappears.
6. Given another device whose clock differs while the others agree with this one, when the user opens screen 4.7, then it names that device and its difference.
7. Given an altered record or a gap in the records of one author, when the app detects it, then the screen names the device and says that entries may be missing.

**Checked by:** Tests of the vault core with set clocks, and a manual check with a changed system clock on a Mac and a Windows PC.

**Not included:** Setting the system clock for the user.

### KR-126 Delete a group from the device after leaving or being removed

**As** a member of a group, **I want** the data of one group to be deleted without touching the other groups, **so that** nothing of it remains on a device where it no longer belongs.

- Kind: user
- Phase: 4. Systems: Mac, Windows
- Covers: VLT-16, VLT-03, SEC-V16. Screens: 5.12, 5.13. Gaps: GAP-51
- Design: 5.12 Leave a group; 5.13 Removed from a group. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-114, KR-106, KR-102
- Owner action needed: none
- Assumes: Q-38

**Accepted when**
1. Given a confirmed Leave, when the deletion is done, then records, keys, key store items and settings of this group are gone at once, a search of the data folder finds none of its identifiers, and other groups are unchanged.
2. Given screen 5.12, when the user reads it before confirming, then it names the group and says that the user's Personal vault in it is also deleted from this device, and that an own backup is the only way back.
3. Given a connection, when a member leaves, then the device tries for 10 seconds (proposed) to send a signed notice, and the administrator's app shows that the device left and asks to confirm its removal. Without a connection, screen 5.12 says that the administrator must be told directly.
4. Given the administering device, when its user opens screen 5.12, then Leave is not available until the management has been moved.
5. Given a removed device, when it connects and learns of the removal, then the same deletion happens, and screen 5.13 says who removed it and from which group.
6. Given a locked group, when the device learns of its removal, then the data is deleted all the same, and screen 5.13 appears at the next use.
7. Given a deletion that is interrupted because the app is ended by force, when the app starts next, then the deletion is completed.

**Checked by:** An automated test of the vault core, and a manual check on a Mac and a Windows PC.

**Not included:** Certain deletion on a modified or disconnected device (GAP-51).

### KR-127 Use the menu bar and its shortcuts on a Mac

**As** a member of a group, **I want** commands with keyboard shortcuts in the menu bar, **so that** I can work without a mouse.

- Kind: user
- Phase: 4. Systems: Mac
- Covers: PLT-06, VLT-10. Screens: 2.1, 2.2. Gaps: none
- Design: 2.1 Password list; 2.2 Entry with one-time code. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-095, KR-107, KR-089, KR-090
- Owner action needed: none
- Assumes: Q-31

**Accepted when**
1. Given the app on a Mac, when the user opens the File, Edit, View and Window menus, then they hold the commands shown in the approved Mac design (VD-42), and each does the same as the matching button in the window.
2. Given a selected entry, when the user presses Option-Command-C, Shift-Command-C or Shift-Command-U, then its code, its password or its user name, in that order, is copied.
3. Given open groups, when the user presses Command-N, Command-F or Command-L, then the form for a new password opens, the search gets the input, or all groups lock.
4. Given a command that does not apply, such as copying a code of an entry without a code setup, when the user opens the menu or presses the shortcut, then the command is dimmed and nothing happens.
5. Given that all groups are locked, when the user opens the menus, then only the commands that need no open group are available.
6. Given any state of the app, when the menu titles and the Window menu are read, then they contain no entry title, user name or code.

**Checked by:** A manual check with the keyboard only on macOS 13 and 26.

**Not included:** Shortcuts that work while another app is in front; a menu on Windows.

### KR-128 Keep secrets out of logs, crash reports and window titles

**As** a person who stores passwords, **I want** my secrets to stay out of logs, crash reports and window titles, **so that** a log that I send to somebody else does not reveal them.

- Kind: technical
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V09. Screens: 4.1. Gaps: GAP-17
- Design: 4.1 Settings. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-095, KR-113, KR-086
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a test with known values for the master password, a password, a setup key, a code, a joining code, a kit code and all keys, when it runs every core operation, then none of these values appears in any log, error text or panic report.
2. Given an open entry, when a crash of the core or of the interface is forced, then the reports written by the app contain none of these values.
3. Given any screen, when the window title and the taskbar or Dock text are read, then they show only the app name.
4. Given a new type of secret that does not use a redacting type (a type that prints a placeholder instead of its value, as `internal/obs` does for the pairing code), when CI runs, then a check or the test of criterion 1 fails.
5. Given that the app cannot prevent a memory dump by the system, when the user opens Settings, then it says that other software on this computer can read passwords while a group is open, and that Krypton cannot protect against this.
6. Given logs written by the app, when the network traffic is observed, then the logs stay on the device and the app sends no report by itself.

**Checked by:** An automated search of all output, and a forced crash by hand on a Mac and a Windows PC.

**Not included:** Complete wiping of secrets from memory (GAP-17).

### KR-129 Demonstrate sharing with three people and five devices

**As** the project owner, **I want** a repeatable scenario with three people and at least five devices, **so that** I know that sharing works before the review.

- Kind: technical
- Phase: 4. Systems: Mac, Windows
- Covers: SYN-01, SYN-03, SYN-09, SYN-11, SYN-14, SEC-V07, VLT-03, VLT-06, PLT-01. Screens: none. Gaps: GAP-09, GAP-30
- Depends on: KR-097, KR-103, KR-101, KR-104, KR-126, KR-125
- Owner action needed: none
- Assumes: Q-07, Q-20

**Accepted when**
1. Given a made-up group of three people with at least one Mac, one Windows PC and three further or simulated devices, when the scenario starts, then each device has joined once and all hold the same entries of the shared vault.
2. Given three disconnected devices that change the same password, when they sync, then all five devices show the same current value and keep the other two, which can be chosen on screen 2.6.
3. Given two devices that never meet, and the administering device switched off, when one of the two makes an edit, then it reaches the other through a third device.
4. Given that one person is removed, when ten later edits are made, then the remaining devices use new keys, refuse the person's devices and send them none of the edits, and the data on those devices is deleted on contact.
5. Given that removal, when screen 3.9 is opened, then it lists exactly the entries that the removed person could read.
6. Given a disconnected device that has not learned of the removal, when it returns, then its own edits are kept and it then refuses the removed person.
7. Given the scenario, when the simulated part runs in CI with a test relay and the manual part runs with the app, then the result of the manual part is recorded with the system versions, and any failed step fails the story.

**Checked by:** An automated scenario in CI, and the same script by hand with the app on a Mac and a Windows PC.

**Not included:** 25 devices (phase 3); iPhone.

### KR-130 Demonstrate that two groups on one device stay separate

**As** the project owner, **I want** a test that searches for data of one group in the other group, **so that** I know that using Home and Office in one app reveals neither.

- Kind: technical
- Phase: 4. Systems: Mac, Windows
- Covers: SEC-V18, NET-11, VLT-15, VLT-16, VLT-18. Screens: none. Gaps: GAP-47
- Depends on: KR-109, KR-106, KR-119, KR-061
- Owner action needed: none
- Assumes: Q-20

**Accepted when**
1. Given device X in Home and Office, device Y only in Home and device Z only in Office, with 100 edits in each group, when the stores are searched after sync, then the store of Y holds no record, key, name or identifier of Office, and that of Z holds none of Home.
2. Given all data that X sends to Y and to Z, recorded before encryption, when it is searched, then none of it belongs to the other group.
3. Given a session of Home, when Y asks X for records of Office by their identifiers, then X refuses to give them.
4. Given a session with X, when Y presents the identity or the group key of the other group, then X closes the session.
5. Given Office locked on X, when the devices work, then Home works as before and Office still syncs with Z.
6. Given the Home backup of X, when it is opened, then it contains nothing of Office; after one confirmed copy of an entry to the other group, that new entry is the only thing that passed between the groups.

**Checked by:** An automated test in CI with a test relay, and one manual run with the app on a Mac and a Windows PC.

**Not included:** Protecting the groups on one device from malware on that device.

### KR-131 Check all 54 screens on the Mac and on Windows

**As** the project owner, **I want** every screen checked in the running app on both systems, **so that** I know that the first release is complete.

- Kind: technical
- Phase: 4. Systems: Mac, Windows
- Covers: PLT-01, PLT-06, PLT-07, SEC-V12. Screens: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 1.10, 1.11, 1.12, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10, 2.11, 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11, 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 5.11, 5.12, 5.13. Gaps: none
- Design: 1.1 Welcome; 1.2 Name your first group; 1.3 Create master password; 1.4 Print recovery kit; 1.5 Check recovery kit; 1.6 Join: scan or paste code; 1.7 Join: compare numbers; 1.8 Join: create master password; 1.9 Join: receiving passwords; 1.10 Join: stopped; 1.11 Use the recovery kit; 1.12 Locked; 2.1 Password list; 2.2 Entry with one-time code; 2.3 After Copy Password: Copy Code; 2.4 New password with code setup; 2.5 Edit password; 2.6 Two versions; 2.7 No passwords yet; 2.8 No search results; 2.9 Delete password; 2.10 Previous passwords; 2.11 Recently deleted; 3.1 People, devices and vaults; 3.2 Add: who is it for; 3.3 Add: joining code; 3.4 Add: compare numbers; 3.5 Add: done; 3.6 Add: stopped; 3.7 What a person can see; 3.8 Remove device; 3.9 Passwords to change; 3.10 New shared vault; 3.11 Who can use a vault; 4.1 Settings; 4.2 Change the master password of a group; 4.3 Import passwords; 4.4 Backup; 4.5 Restore a backup; 4.6 Move group management; 4.7 Sync status and clock warning; 5.1 Add a group: new or join; 5.2 New group; 5.3 New group: create its master password; 5.4 Join another group; 5.5 Passwords of one group; 5.6 One group open, one locked; 5.7 Unlock a locked group; 5.8 Settings of a group you manage; 5.9 Settings of a group someone else manages; 5.10 People in a group someone else manages; 5.11 Move or copy, with warning; 5.12 Leave a group; 5.13 Removed from a group. Drawn on the [approved canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea)
- Depends on: KR-066, KR-067, KR-068, KR-091, KR-092, KR-121, KR-122, KR-123, KR-124, KR-118, KR-127, KR-128, KR-115, KR-126, KR-097, KR-103, KR-101, KR-109
- Owner action needed: OA-2: Windows arm64 device or virtual machine, and a Mac or virtual machine with macOS 13
- Assumes: Q-13, Q-14, Q-19

**Accepted when**
1. Given the finished app, when each of the 54 screens of SCREENS.md is reached on Apple Silicon macOS and on Windows amd64 and compared with the approved design (VD-42), then SCREENS.md says Built only for a screen checked on that system.
2. Given screenshots on macOS 13 and 26, when they are compared, then the content drawn by the app has the same positions and sizes.
3. Given Windows on arm64, when the app is started, then it starts, creates a group, joins a group and syncs.
4. Given each screen, when a tester uses the keyboard only, VoiceOver and Narrator, then the screen can be completed and every control has a name that is read out.
5. Given the accepted limits, when the screens are checked, then their texts are present: 1.3, 1.8 and 5.3 (GAP-53), 2.4 (GAP-44), 3.8 and 3.9 (GAP-51), 4.1 (GAP-17), 5.8 (GAP-49) and 5.11 (GAP-48).
6. Given the commit that was checked, when CI runs, then the vault core also compiles for iOS.
7. Given a screen that fails a check, when the result is recorded, then the screen stays Drawn in SCREENS.md and the story is not complete.

**Checked by:** A manual checklist in SCREENS.md for each system, with screenshots kept with the result.

**Not included:** The iPhone and iPad columns.
