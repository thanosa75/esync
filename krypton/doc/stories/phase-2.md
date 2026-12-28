# Phase 2: Identity, sessions and relays (peer)

Stories KR-022 to KR-049. The form, the assumptions (Q numbers) and the owner actions (OA numbers) are explained in [README.md](README.md).

**Exit check** (README.md of the plan, section 6): A device joins locally and through the relay. Devices of a group still meet when their first region is unreachable. Tests refuse a wrong device, a wrong group key, a reused or expired code, an unapproved join and tampering. After recovery, changes signed by the lost administering device are refused.

### KR-022 Specify identities, sessions and keys of `peer`

**As** a developer of the `peer` package, **I want** a written specification of device identity, sessions and key derivation with test vectors, **so that** independent implementations produce the same bytes and a reviewer can examine the design before it is coded.

- Kind: technical
- Phase: 2. Systems: Documents
- Covers: SEC-V01, SEC-V02, SEC-V04, SEC-V14, SEC-V15, SEC-V18, SYN-13. Screens: none. Gaps: GAP-15, GAP-34, GAP-10
- Depends on: KR-007, KR-002
- Owner action needed: none
- Assumes: Q-03, Q-05, Q-30

**Accepted when**
1. Given doc/PEER_SPEC.md, when it is read, then it gives byte formats, limits and versions for the device identifier (SHA-256 of the public identity key), the ML-DSA-65 certificates, session set-up, the group key proof and the clock exchange.
2. Given the key schedule in that document, when a derived key is looked up, then its input, HKDF label, length, holder and availability while the group is locked are listed, including how a locked device receives new keys (Q-30). The session part and the entry part of the group key have separate labels, and the entry key needs the vault key and the group key.
3. Given the group key proof, when the text is read, then it is an HMAC-SHA-256 over the TLS exporter (a value derived from the session) with a label for each direction, and the text shows why it cannot be replayed in another session or sent back to its author.
4. Given the refusal rules, when they are read, then each has an error code: peer with classical algorithms only, unknown version, wrong device key, wrong group key, message longer than its limit, message out of order.
5. Given test vectors with fixed inputs for every derivation and message, when a small generator in the repository runs, then it reproduces the file, and a changed input byte changes the result.
6. Given the choices VD-08 and VD-09 and the limits of GAP-16 and GAP-17, when the document is read, then they are stated together with what is not protected.
7. Given doc/INITIAL_REQS.md and doc/ARCHITECTURE.md, when the work is done, then they mark NG-01, NG-02, NG-04, CON-02, CON-03 and CON-05 as applying to the esync command only (DECISIONS.md, section 4).

**Checked by:** CI runs the generator and compares its output with the vectors; the reviewer of KR-025 reads the document.

**Not included:** Joining, membership, recovery and relays, which have their own specifications.

### KR-023 Specify joining, membership, removal and recovery

**As** a developer of the `peer` package, **I want** written rules for how a group is created, changed and recovered, **so that** two devices do not disagree on who belongs to the group.

- Kind: technical
- Phase: 2. Systems: Documents
- Covers: SEC-V06, SEC-V07, SEC-V16, SEC-V17, SEC-V19, SYN-10, SYN-11, NET-10. Screens: none. Gaps: GAP-14, GAP-30, GAP-31, GAP-35, GAP-41
- Depends on: KR-022
- Owner action needed: none
- Assumes: Q-02, Q-04, Q-07, Q-22, Q-23, Q-24, Q-25, Q-26, Q-27

**Accepted when**
1. Given doc/PEER_GROUPS_SPEC.md, when it is read, then it gives formats and state diagrams for use of the code, proof of its secret, commitment and six-digit number, approval, key delivery, member list, further device, removal, key change, handover and recovery.
2. Given the member list, when its rules are applied, then it is a base signed by the group signing key plus additions signed by a member's own device, one order rule gives one result for any order of arrival, and an addition that a device signed after its removal is void.
3. Given a key change, when a remaining device still has the old group key, then it can connect only to receive the member list and its new wrapped key, and a removed device receives only the signed removal. Old session keys and relay addresses are erased when all remaining devices have confirmed (Q-24).
4. Given a recovery, when the rules are applied, then the higher recovery number always wins, the lower SHA-256 of the signed change decides between two recoveries with the same number (Q-26), and the list names both public keys (group signing and recovery).
5. Given a removal or a role change, when it is written, then it names for each affected device the last record number that is accepted (Q-27).
6. Given each message, when the connection ends before or after it, then the text states what happens, so that no step leaves half a member; it also states that one new key wrapped for 25 devices takes 29,200 bytes.
7. Given each signed message, the six-digit number and each refusal rule, when the test vectors are read, then they cover every message and the number, with at least one invalid example for each rule.

**Checked by:** CI generates and compares the vectors; the reviewer of KR-025 reads the document.

**Not included:** Screens; record formats (KR-050).

### KR-024 Specify how devices find and reach each other

**As** a developer of the `peer` package, **I want** written rules for addresses, relay regions, paths and use of relays, **so that** all devices of a group look for each other in the same place.

- Kind: technical
- Phase: 2. Systems: Documents
- Covers: NET-05, NET-06, NET-08, NET-10, NET-11, NET-12, NET-13, NET-14. Screens: none. Gaps: GAP-11, GAP-12, GAP-37, GAP-40
- Depends on: KR-022, KR-008, KR-006
- Owner action needed: none
- Assumes: Q-20, Q-29

**Accepted when**
1. Given doc/PEER_NETWORK_SPEC.md, when it is read, then it derives, with test vectors, the relay address of a device from the session part of the group key and the device identifier, the temporary joining address, the ranking of relay regions from the code secret and the replacement regions from the group key.
2. Given a relay address, when the text describes it, then it shows that the address differs from the device identifier, differs for each group and changes with the group key.
3. Given the announcement on the local network, when its format is read, then the service type and fields are exact and no device identifier, group name or person's name appears in clear text.
4. Given the paths, when the document describes them, then the order, the time between attempts, the time after which a path counts as lost and the time to try earlier regions again each have a value that a test can change.
5. Given relay use, when it is described, then it states the app name that is sent, the traffic limit and a waiting time after a refusal that doubles from 1 second to 5 minutes with random variation (proposed); the values agree with the recorded result of KR-008.
6. Given that KR-008 recorded that relays refuse the app, when the specification is written, then it names the relay list used instead, and the default stays configurable.
7. Given two devices whose relay lists differ by one region, when the worked examples are read, then one shows that they still meet and one shows a case where they do not.

**Checked by:** CI compares the vectors; the reviewer of KR-025 reads the document.

**Not included:** Direct connections by STUN and hole punching, which open a direct path between two networks (phase 7).

### KR-025 Have the `peer` specifications reviewed by someone else

**As** the project owner, **I want** a review by a person or agent that did not write the specifications, **so that** mistakes in the key and membership rules are found before code exists.

- Kind: technical
- Phase: 2. Systems: Documents
- Covers: none. Screens: none. Gaps: GAP-34, GAP-41
- Depends on: KR-023, KR-024
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the review record, when it is read, then the reviewer wrote none of the three documents (of KR-022, KR-023 and KR-024), and the record names the reviewer's role, not a person.
2. Given the test vectors, when the reviewer recalculates all of them with a separate program that shares no code with the generator, then every difference is a finding.
3. Given the documents, when the review ends, then it answers in writing whether a lost administering device can compete after recovery, a removed device can read or join again, a proof can be replayed, a relay operator can join, and each secret is unavailable when it should be.
4. Given every SEC-V, SYN and NET requirement of phase 2, when it is matched to a section, then a requirement without a rule is a finding.
5. Given a finding, when it is recorded, then it has a number, a severity and a resolution (changed, or accepted with a reason); while one is open, the documents stay marked "draft" and the stories that implement them do not start.
6. Given the last change, when the findings are resolved, then the documents are marked "reviewed" with version and date.

**Checked by:** The review record in the repository and the output of the second program.

**Not included:** The external security review before the release (SEC-V13, phase 5).

### KR-026 Create the module for `peer` and `replica`

**As** a developer of the `peer` and `replica` packages, **I want** a second Go module with its own checks in this repository, **so that** the relay and QUIC packages do not reach users of `transfer`.

- Kind: technical
- Phase: 2. Systems: Linux CI
- Covers: LIB-01, LIB-07. Screens: none. Gaps: GAP-38
- Depends on: KR-011
- Owner action needed: none
- Assumes: Q-01, Q-21

**Accepted when**
1. Given the repository, when the change is done, then the directory sync/ holds the module github.com/thanosa75/esync/sync with the packages `peer` and `replica`; its go directive is 1.27.4 or later and the root module stays at 1.27.1.
2. Given both modules, when `make ci` runs, then it runs tidy, format, vet, goroutine check, race tests and the 80% coverage limit in each, and a failing test in sync/ makes CI red.
3. Given the new module, when its tests run, then a test imports each of internal/paircode, internal/obs and internal/fault of this project.
4. Given a forbidden dependency, when `make ci` runs, then it fails if sync/ depends on Wails, a database or cgo (C code), or if the root module depends on quic-go or tailscale.com.
5. Given the new module, when `go vet` runs with CGO_ENABLED=0 for darwin/arm64, windows/amd64 and windows/arm64, then it passes.
6. Given the go.mod of sync/, when it is inspected, then every dependency is pinned to an exact version.
7. Given doc/ARCHITECTURE.md, section 17, and AGENTS.md, when the change is done, then they describe the second module and state that the single-dependency rule applies to the root module only.

**Checked by:** A CI run of both modules; trial branches with a forbidden import and a failing test.

**Not included:** Any protocol code; publishing the module (KR-064).

### KR-027 Create the keys that identify a device in a group

**As** a developer of the vault core, **I want** each device to have its own key pairs for each group, kept in a store that the caller provides, **so that** a device is recognised by its key on any network.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-01, SEC-V02, SEC-V09, SEC-V14, SEC-V18, LIB-02. Screens: none. Gaps: GAP-10, GAP-17, GAP-18
- Depends on: KR-025, KR-026
- Owner action needed: none
- Assumes: Q-03, Q-30

**Accepted when**
1. Given a new identity, when it is created, then it has two ML-DSA-65 pairs (transport and record signing) and two hybrid X25519 + ML-KEM-768 pairs for receiving keys (one usable while locked, one only while open), and the device identifier matches the vector of the specification.
2. Given two groups on one device, when both identities are created, then no key pair and no identifier is the same.
3. Given the small storage interface of the caller, when secrets are stored, then the transport pair, the first receiving pair and the session part of the group key are marked "available while locked", and the record signing pair and second receiving pair "only while open"; `peer` contains no key store of an operating system.
4. Given that the caller reports "locked", when a record is to be signed, then an error with a code is returned, and opening a session still works.
5. Given a store that fails or lacks a key, when it is read, then an error with a code is returned and no new identity is created silently.
6. Given a marker value used as a secret, when logs, error texts and %v output are searched, then it does not appear; secret buffers under the control of the package are overwritten after use.
7. Given a stored identity whose public and private parts do not match, when it is loaded, then it is refused.

**Checked by:** Automated tests with a store in memory and the test vectors.

**Not included:** The key stores of macOS and Windows and Argon2id, the password key derivation (phase 4).

### KR-028 Open an encrypted session to a known device

**As** a developer of the vault core, **I want** a session that both sides accept only from the expected device key, **so that** records are protected against listeners now and later.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V01, SEC-V04, NET-01, LIB-02, LIB-03, LIB-05. Screens: none. Gaps: GAP-10, GAP-15
- Depends on: KR-027
- Owner action needed: none
- Assumes: Q-05

**Accepted when**
1. Given two nodes on loopback, when they connect with QUIC and TLS 1.3, only X25519MLKEM768 and both certificates pinned, then each sees the device identifier of the other and 1 MiB arrives unchanged.
2. Given a peer with another valid ML-DSA-65 key, when it dials or is dialled, then it is refused before any application data and the error has a code.
3. Given a peer that offers only X25519, or a TLS version below 1.3, when it connects, then it is refused.
4. Given a peer with an unknown algorithm version, when it connects, then it is refused with an error that names both versions.
5. Given a packet stream that is changed or cut, when data is sent, then changed data is never delivered; the session ends with an error or recovers by QUIC retransmission.
6. Given any net.PacketConn (the Go interface for packet transport) from the caller, such as one in memory, when a session is opened over it, then the same session code works.
7. Given an open or opening session, when the context is cancelled, then sockets and goroutines close within 1 second; a connection without a completed handshake is dropped after 10 seconds.

**Checked by:** Automated tests on Linux and the same tests on hosted macOS and Windows runners.

**Not included:** The group key proof; relays; finding addresses.

### KR-029 Create a group with its shared secrets

**As** a developer of the vault core, **I want** one call that creates all secrets of a new group and the first member list, **so that** a first device can start a group and administer it.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V09, SEC-V14, SEC-V15, SEC-V16, SEC-V18, SEC-V19. Screens: none. Gaps: GAP-14, GAP-18, GAP-41
- Depends on: KR-027
- Owner action needed: none
- Assumes: Q-02

**Accepted when**
1. Given a device, when it creates a group, then a random 256-bit group key, the group signing pair, the recovery secret and a first member list exist; the list is signed by the group signing key and names this device as administering, the public signing key and the public recovery key.
2. Given the new group, when the group key is split, then its session part and entry part match the test vectors, and while the group is locked only the session part can be read from the store.
3. Given two groups on one device, when their keys are compared, then they share no secret and no public key.
4. Given the recovery secret returned as text with a check value for printing, when the same text is entered correctly, then the secret is erased from the store and from memory under the control of the package, and only its public half remains.
5. Given that text, when it is typed wrongly, then it is refused, nothing is erased and the group stays marked "kit not checked".
6. Given a store that fails or a process that ends during creation, when the app starts again, then it finds either the complete group or no group.
7. Given any call of the package, when its result is inspected, then it does not hand the group key or a private signing key to the caller in a printable form.

**Checked by:** Automated tests with a store that fails at each write.

**Not included:** Printing the recovery kit, the master password and the vaults (phase 4).

### KR-030 Accept a session only with the group key

**As** a developer of the vault core, **I want** both sides to prove that they hold the group key in every session, **so that** a copied device key alone gives no access.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V14, SEC-V15. Screens: none. Gaps: GAP-34
- Depends on: KR-028, KR-029
- Owner action needed: none
- Assumes: Q-03

**Accepted when**
1. Given two devices with the same group key, when they exchange proofs bound to the TLS exporter of this session (a value derived from it), then the session opens and the proofs match the test vectors.
2. Given different group keys, when the devices connect, then each refuses the other before any member list or record is sent, and the error differs from "wrong device".
3. Given a proof recorded in one session, when it is sent in another or sent back to its author, then it is refused.
4. Given a peer that sends anything other than the proof first, or nothing, when it connects, then it is disconnected, in the second case after 10 seconds.
5. Given a locked group, when a session opens, then the proof uses only the session part of the group key and succeeds.
6. Given the code that compares proofs, when it is reviewed, then it compares in constant time (crypto/hmac.Equal or an equal function).

**Checked by:** Automated tests with test vectors and a manipulated peer.

**Not included:** Devices that missed a key change (KR-039).

### KR-031 Keep a signed list of members and devices

**As** a developer of the vault core, **I want** a member list that every device can verify by itself, **so that** no server and no single ordinary device decides who belongs to the group.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V16, SEC-V02, SYN-10, SYN-11, SEC-V04. Screens: none. Gaps: GAP-14, GAP-30
- Depends on: KR-029
- Owner action needed: none
- Assumes: Q-06

**Accepted when**
1. Given a member list in the specified format, when it is read, then it holds people, their devices (identifier, public keys, relay address, last known addresses), roles, the administering device, relay regions, the public signing and recovery keys, the recovery number and the version.
2. Given a person or a removal that the group signing key did not sign, when it arrives, then it is refused; a further device is accepted if a valid device of the same person signed it.
3. Given a further device that a member signed for another person, when it arrives, then it is refused.
4. Given the same set of valid changes, when they arrive in at least 1,000 random orders, then every order gives the same list.
5. Given a newer list, when an older list arrives or a change is repeated, then the list does not change.
6. Given a damaged, cut or oversized list, when it is decoded, then it is refused before memory for it is reserved and the stored list stays unchanged; a fuzz test (random inputs) covers the decoder.
7. Given two different changes with the same version signed by the group signing key, when a device sees both, then it reports an error and chooses by the rule of the specification, the same on every device.

**Checked by:** Automated tests with test vectors, random orders and fuzzing.

**Not included:** Exchange between devices (KR-032); what a role permits (KR-058).

### KR-032 Exchange the member list first in every session

**As** a member of a group, **I want** every device to learn of new and removed members before it exchanges anything else, **so that** a device that joined once is accepted by all others.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SYN-10, SYN-11, SEC-V07, NET-01. Screens: none. Gaps: GAP-30, GAP-31
- Depends on: KR-031, KR-030
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given two devices that passed the proofs, when a session starts, then they compare and exchange changes of the member list, and the caller can send data only after both have applied them; a test records the message order.
2. Given that device A pairs device C while device B is offline, when B later meets A and then C connects to B, then B accepts C without a code.
3. Given that device A is switched off, when device B meets device C, which holds a list that names device D, then B learns of D through C.
4. Given an acceptor that does not know the connecting device, when that device holds a newer list, then the specified first step carries the signed addition and it is accepted only if the signature is valid; otherwise the session ends.
5. Given several devices, when the caller asks, then it gets for each the list version that the device last confirmed.
6. Given a connection lost in the middle of the exchange, when the device is inspected, then it holds the previous or the new list, never a mixture.
7. Given a change of a device's addresses, when another device receives it, then it is applied only if the device itself signed it.

**Checked by:** Automated tests with four simulated devices.

**Not included:** Showing the confirmation to the user (phase 4).

### KR-033 Compare clocks when two devices meet

**As** a member of a group, **I want** devices to compare their clocks at every sync, **so that** I can correct a wrong clock before it misleads anyone.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SYN-13. Screens: none. Gaps: GAP-33
- Depends on: KR-030
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a session, when it starts, then both sides exchange UTC time and calculate the difference with half of the measured round trip deducted, and the caller receives the difference and the device identifier.
2. Given simulated clocks without delay, when they differ by 121 seconds, then a warning is reported; at 119 seconds none is.
3. Given the caller's setting "shows one-time codes", when the clocks differ by 31 seconds, then a warning is reported; at 29 seconds none is.
4. Given a warning, when the session continues, then both devices report it and sync goes on.
5. Given any result, when the comparison ends, then neither the system clock nor the time in any record has changed.
6. Given a round trip above 10 seconds, when the difference is calculated, then the result is "not measured" without a warning; an impossible time value ends the session with an error.

**Checked by:** Automated tests with simulated clocks and delays.

**Not included:** The text on screen 4.7 and the 30-second setting in the app (phase 4); ordering of records (KR-057).

### KR-034 Create a joining code that works once and expires

**As** an administrator of a group, **I want** to create a joining code that works once and only for ten minutes, **so that** a photo or copy of an old code is worthless.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V06, NET-10, SEC-V09. Screens: none. Gaps: GAP-35
- Depends on: KR-025, KR-026
- Owner action needed: none
- Assumes: Q-08

**Accepted when**
1. Given a new invitation, when its code is made, then it has the existing pairing-code format with a new random 128-bit secret and the local addresses (47 characters for one IPv4 address), and the same text is the content of a QR code.
2. Given a code with one changed character, when it is entered, then the existing checksum refuses it before any connection.
3. Given a code that was used for one successful join, when a second device uses it, then it is refused.
4. Given a simulated clock, when 10 minutes (proposed) have passed, then the code is refused and the listener is closed; a join that proved the secret before that moment may finish.
5. Given an open invitation, when 5 proofs have failed, then the invitation ends and the caller is told.
6. Given an open invitation, when the user cancels or closes the app, then the invitation ends, is not stored and does not return after a restart.
7. Given an ended invitation, when the caller receives the reason (used, expired, too many attempts or cancelled), then neither logs nor errors contain the secret.

**Checked by:** Automated tests with a simulated clock.

**Not included:** Drawing the QR code (phase 4); scanning (phase 6); approval (KR-035).

### KR-035 Let a new person's device join after approval

**As** an administrator of a group, **I want** to approve a new device before it receives any secret, **so that** only people that I accept become members.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V01, SEC-V06, SEC-V16, SYN-10, NET-10. Screens: none. Gaps: GAP-10, GAP-30, GAP-35
- Depends on: KR-034, KR-032
- Owner action needed: none
- Assumes: Q-08

**Accepted when**
1. Given a new device on the same network, when it enters the code, both sides prove the secret bound to this session and the administrator approves, then it holds the group key, the member list and the keys of the vaults chosen for this person, and it can open a normal session with a third device (WALKTHROUGH.md, section 3).
2. Given a device that is not yet approved, when all messages are inspected, then it has received neither the group key, the member list nor the name of any person of the group.
3. Given a rejection, or no answer until the invitation of 10 minutes (proposed) ends, when the join ends, then the member list is unchanged and the new device gets the reason.
4. Given a device that cannot prove the secret, when it tries to join, then it is refused before the approval step.
5. Given an approval, when the group key is sent, then it is additionally encrypted with a key from the code secret, as specified, and the code itself does not contain the group key.
6. Given a connection lost after approval, when the devices are inspected, then either the new device is a complete member after it reconnects by a normal session, or the administrator sees the join as not completed and can remove the device; no third state exists.
7. Given a device that is not the administering one, when it tries to add a new person, then the call returns an error.

**Checked by:** Automated tests with three simulated devices and a cut at each message.

**Not included:** The six-digit number; relays; screens; sending entries (KR-054).

### KR-036 Compare a six-digit number before approval

**As** an administrator of a group, **I want** both devices to show the same number calculated from their keys, **so that** I notice when somebody else has intercepted the code.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V17, SEC-V06. Screens: none. Gaps: none
- Depends on: KR-035
- Owner action needed: none
- Assumes: Q-07, Q-41

**Accepted when**
1. Given a join, when both sides have exchanged keys, then both get the same six digits, with leading zeros, as in the test vectors, before the approval call can succeed.
2. Given each side commits to its key before it sees the other's, when a side then opens a different key than it committed to, then it is refused.
3. Given an attacker that takes both ends of the join with its own keys, when 10,000 such interceptions are simulated, then the two numbers match at most once (the expected rate is about 1 in 1,000,000).
4. Given a join through the relay, when the approval lacks the confirmation "numbers match", then `peer` refuses it; the number is offered for local joins too.
5. Given the answer "numbers differ", when it is entered, then the invitation ends, the code is used up, both sides get the reason and the member list is unchanged.
6. Given any join, when the logs are searched, then they do not contain the number.

**Checked by:** Automated tests with test vectors and a simulated interceptor.

**Not included:** Screens 1.7 and 3.4 (phase 4).

### KR-037 Add another device of the same person

**As** a member of a group, **I want** to add my second device from my first one, **so that** I do not need the administrator for my own devices.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SYN-10, SYN-11, SEC-V06, SEC-V16. Screens: none. Gaps: GAP-30
- Depends on: KR-035
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a member's device, when it invites and approves a further device with the same steps as in KR-035, then it signs the new device as belonging to the same person (WALKTHROUGH.md, section 4).
2. Given that the administering device is switched off during the whole process, when a third device receives the signed addition, then it accepts the new device.
3. Given the approval, when the new device receives keys, then it gets the group key and only the keys of vaults that the member can use.
4. Given a modified app that signs a device for another person or changes a role, when others receive the change, then they refuse it.
5. Given a member who was removed meanwhile, when the new device connects to a device that knows the removal, then it is refused.
6. Given the new device, when the messages are inspected, then it has key pairs of its own and no private key of the first device was sent.

**Checked by:** Automated tests with four simulated devices.

**Not included:** The master password on the new device (phase 4).

### KR-038 Remove a person or a device from the group

**As** an administrator of a group, **I want** all other devices to refuse removed devices, **so that** a lost device or a former member gets nothing new.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V07, SEC-V16. Screens: none. Gaps: GAP-31
- Depends on: KR-032
- Owner action needed: none
- Assumes: Q-04, Q-23, Q-27

**Accepted when**
1. Given the administering device, when it removes one device, or a person with all their devices, then it creates a change signed by the group signing key that states the last accepted record number of each removed device, as supplied by the caller.
2. Given a device that applied the removal, when the removed device connects in either direction, then it is sent the signed removal first, so that its caller can report "removed", and the session is refused.
3. Given device B that is not yet informed, when the removed device connects, then B still accepts it; after B has met an informed device, B refuses it.
4. Given that the removed device meets B and holds the newer list itself, when the lists are exchanged, then B applies the list and refuses the session.
5. Given a removal, when the caller asks which remaining devices have not confirmed it, then the answer shrinks as they connect.
6. Given a removal signed by another device or by the removed device, when it arrives, then it is refused.
7. Given the administering device, when it tries to remove itself, then the call returns an error that names handover or recovery.

**Checked by:** Automated tests with five simulated devices.

**Not included:** New keys (KR-039); deleting data on the removed device and the list of passwords to change (phase 4).

### KR-039 Replace the keys after a removal

**As** an administrator of a group, **I want** the remaining devices to receive new keys automatically, **so that** a removed member cannot read what is written later.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V01, SEC-V07, NET-08. Screens: none. Gaps: GAP-18, GAP-31
- Depends on: KR-038
- Owner action needed: none
- Assumes: Q-04, Q-22, Q-24, Q-30, Q-40

**Accepted when**
1. Given the removal of a device or person, when it is applied, then a new group key and new keys for the shared vaults they could use are created; a personal vault gets its new key from another device of the same person (Q-40); removing a person from one vault only creates a new key for that vault and leaves the group key.
2. Given remaining devices, when they receive keys wrapped (encrypted) with HPKE MLKEM768-X25519, 1,168 bytes for each key and device (29,200 bytes for one key and 25 devices), then each device can open only its own.
3. Given the removed device, when the test uses all that it stored and received, then it holds no wrapped key for itself and cannot derive the new group key.
4. Given a device that was offline during two key changes, when it connects with its old key, then it receives only the list and its newest wrapped keys and then opens a normal session; if its group is locked, it uses the new session part at once, and the new group key and vault keys stay wrapped until the group is opened.
5. Given a device that applied the change, when it writes, then it uses only the new keys and a call with the old key number is refused; older keys stay available to read old entries.
6. Given the new group key, when it takes effect, then the relay address of every device changes, and the former address is given up when all remaining devices have confirmed.
7. Given a crash while the change is stored, when the app starts again, then it holds the old or the new state, and repeating the change has no effect.

**Checked by:** Automated tests with 25 simulated devices, two of them offline.

**Not included:** The optional new scan of a code on each device (VD-19); encrypting entries (phase 4).

### KR-040 Hand administration to another device

**As** an administrator of a group, **I want** to pass my role to another device while my device still works, **so that** the group can be managed after I replace my computer or leave.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V16. Screens: none. Gaps: GAP-14
- Depends on: KR-032
- Owner action needed: none
- Assumes: Q-02, Q-17

**Accepted when**
1. Given a second device of the group, when it creates its own group signing pair and the old administering device signs the change that names it, then the new device can add and remove people and the old one cannot.
2. Given the handover, when the signed change is stored, then the old device erases its private group signing key, and no private key is sent.
3. Given a device that knows the handover, when a change signed with the old key arrives with a later version, then it is refused.
4. Given a connection lost at any message, when both devices have reconnected, then exactly one of them can administer the group.
5. Given a valid recovery kit, when the new administrator enters the old kit, then a new recovery key is named, signed with the old one, and the old kit is then refused; without this step the old kit stays valid.
6. Given a wrong or mistyped old kit, when it is entered, then it is refused and nothing changes.
7. Given a target device that is not in the group, or a caller that is not the administering device, when handover is called, then it returns an error.

**Checked by:** Automated tests with three devices and a cut at each message.

**Not included:** Screen 4.6 (phase 4); loss of the administering device (KR-042).

### KR-041 Let a recovery overrule the lost device

**As** an administrator of a group, **I want** a change signed with the recovery kit to win over every change of the lost device, **so that** whoever finds the lost computer cannot keep control of the group.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V19, SEC-V16. Screens: none. Gaps: GAP-41
- Depends on: KR-032
- Owner action needed: none
- Assumes: Q-26

**Accepted when**
1. Given the present member list, when a list with a higher recovery number arrives, signed by the recovery key that the present list names, then it replaces the present one, whatever its version (working default VD-41).
2. Given an applied recovery, when changes signed by the replaced group signing key arrive in any order, including devices that it admitted after the recovery, then they are ignored (randomised test).
3. Given a raised recovery number signed by the group signing key, when it arrives, then it is refused.
4. Given two recoveries with the same number, when devices receive both, then each chooses the same one by the rule of the specification and tells the caller that another recovery was rejected.
5. Given a recovery key that was itself replaced, when a change signed with it arrives, then it is refused.
6. Given a device that has not received the recovery, when the lost device connects, then it still accepts it; after its next meeting with an informed device it refuses it.

**Checked by:** Automated tests with constructed member lists; no complete recovery is needed.

**Not included:** Entering the kit and creating new keys (KR-042).

### KR-042 Take over the group with the recovery kit

**As** an administrator of a group whose administering device is lost, **I want** to appoint another device with the printed kit, **so that** the group can be managed again and the lost device is shut out.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: SEC-V19, SEC-V16, SEC-V07, SEC-V18. Screens: none. Gaps: GAP-14, GAP-41
- Depends on: KR-039, KR-041
- Owner action needed: none
- Assumes: Q-02, Q-17, Q-25

**Accepted when**
1. Given a device of the group, when the kit text is entered, the newest list is fetched from a reachable device and the user has confirmed whom to remove, then one signed change makes this device the administering one (WALKTHROUGH.md, section 9).
2. Given that change, when it is made, then it creates a new group signing pair, recovery key, group key and vault keys for the vaults that this device can use, raises the recovery number by 1 and removes the lost device.
3. Given remaining devices that receive the change, when they apply it, then they accept the new administrator and refuse the lost device, and each refuses a person or removal that the lost device signs later.
4. Given the new kit returned for printing, when it is checked as in KR-029, then every device that knows the change refuses the old kit.
5. Given a mistyped kit or the kit of another group, when it is entered, then it is refused and nothing changes.
6. Given no reachable device, when the caller supplies state read from a backup, then recovery uses it; without either, the call returns an error that says so.
7. Given a crash before the change is stored, when the app starts again, then the group is as before and the old kit still works.

**Checked by:** An automated test of the whole process with five simulated devices, one of them lost.

**Not included:** Printing the kit, screen 1.11 and the backup file (phase 4); vaults that this device cannot open keep their keys.

### KR-043 Carry a session through a relay

**As** a member of a group, **I want** my devices to connect through a relay when they are on different networks, **so that** sync works away from home.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-02, NET-03, NET-06, NET-08, NET-11, NET-14. Screens: none. Gaps: GAP-12, GAP-37, GAP-38
- Depends on: KR-030
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given two nodes that can reach only a local test server of DERP (the relay protocol of Tailscale), when they open the normal session through it, then 1 MiB arrives unchanged; DERP sits behind a small packet interface of `peer`, and no other package imports tailscale.com.
2. Given a test server that records all forwarded packets, when a marker text is sent in the session, then the text does not appear in them.
3. Given a server that changes, repeats or drops packets, when data is sent, then the result is an error, a retry or a delay, never changed data.
4. Given packets from a relay address that is neither in the member list nor in an open invitation, when they arrive, then they are discarded without reply and counted.
5. Given a relay address, when it is computed, then it matches the test vectors, differs from the device identifier, differs for two groups on one device and is new after a key change.
6. Given a wrong device or a wrong group key, when it connects through the relay, then it is refused as on a local path.
7. Given the automated tests, when a test dialler is given any address except loopback, then it refuses it, and a test proves this, so tests cannot reach other relays.

**Checked by:** Automated tests with a DERP server in the same process.

**Not included:** Choice of relay (KR-046); joining (KR-047); direct connections (phase 7).

### KR-044 Limit what the app asks of a relay

**As** an operator of a relay, **I want** the app to name itself, limit its traffic and wait after a refusal, **so that** it does not burden a service that others run.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-14. Screens: none. Gaps: GAP-36
- Depends on: KR-043
- Owner action needed: none
- Assumes: Q-20, Q-29

**Accepted when**
1. Given a relay connection, when it opens, then it carries the app name Krypton in the field found in KR-008, or uses the recorded alternative if the protocol has no such field.
2. Given traffic of one group, when it is averaged over 10 seconds, then it stays at or below 256 KiB per second (proposed); 5 MiB sent at once are delayed, not lost.
3. Given a refusal or a rate message, when the app retries, then it waits 1, 2, 4 seconds and so on up to 5 minutes, each varied at random by up to 20%, and a simulated clock shows at most 20 attempts in the first hour.
4. Given a connection that lasted at least 1 minute, when it ends and fails again, then the waiting time starts at 1 second again.
5. Given a restart of the app, when it connects, then no waiting time is shorter than 1 second and each group makes only one connection.
6. Given any state of the connection, when the caller asks, then it gets connected, waiting until a time, or refused with a reason.

**Checked by:** Automated tests with a local server that refuses and limits, and a simulated clock.

**Not included:** Permission from the relay operator (DECISIONS.md, section 2, action 1).

### KR-045 Load and refresh the list of relays

**As** a member of a group, **I want** the app to know the available relays even without a fresh list, **so that** connections survive a failed download.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-07, NET-11, NET-12. Screens: none. Gaps: GAP-36
- Depends on: KR-025, KR-026
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given no network, when the module reads its built-in copy of Tailscale's default list, then the regions and the date of the copy are available.
2. Given a simulated clock, when the app restarts several times, then it refreshes the list over HTTPS at most once in 24 hours.
3. Given a failed download, a wrong status, invalid JSON, an empty list or more than 1 MiB, when the refresh runs, then the last valid copy stays in use and the reason is reported.
4. Given two groups, when the list address of one is changed, then the other is not affected; only https addresses are accepted.
5. Given a new list address, when a valid list has been read from it, then it is stored; otherwise the old address stays.
6. Given the tests, when they run, then they use a local HTTPS server and none contacts Tailscale.

**Checked by:** Automated tests with a local server and a simulated clock.

**Not included:** The settings screen (phase 4); measuring regions (KR-046).

### KR-046 Meet in the same relay region

**As** a member of a group, **I want** all devices of my group to choose the same relay region, also when one region fails, **so that** the devices find each other without a server that knows us.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-05, NET-13. Screens: none. Gaps: GAP-12
- Depends on: KR-043, KR-045, KR-031
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given three local relay servers with fixed delays, when the first device measures each region of the list once, then it stores the three fastest in order in the signed member list.
2. Given that the first region cannot be reached, when two devices of the group connect, then they meet in the second region within 60 seconds.
3. Given that the first region is available again, when the interval of the specification has passed, then both devices return to it without losing data.
4. Given that one device sees the first region and the other does not, when they try to meet, then they meet by the rule of the specification.
5. Given a region missing from the refreshed list, when a device chooses, then it skips it; if all three are gone, both devices calculate the same replacement from the group key, as in the test vectors.
6. Given a device that is not the administering one, when it tries to change the three regions, then others refuse the change.
7. Given that no region can be reached, when the caller asks, then it gets "no relay", and local sessions continue.

**Checked by:** Automated tests with four local relay servers.

**Not included:** Showing the region in the settings (phase 4).

### KR-047 Join a group from another network

**As** a new member of a group, **I want** to join with a code although I am in another place, **so that** I do not have to visit the administrator.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-09, NET-10, NET-06, SEC-V17. Screens: none. Gaps: GAP-40, GAP-35
- Depends on: KR-036, KR-043, KR-045
- Owner action needed: none
- Assumes: Q-07, Q-08

**Accepted when**
1. Given a new device that reaches the inviting one only through a local relay server, when both derive a temporary address and region from the code, the numbers are compared and the administrator approves, then the device is a full member.
2. Given both local addresses and a relay, when a join starts, then both are tried at the same time and exactly one join takes place.
3. Given a code made for this join, when it is compared with a local joining code, then format and length are the same and it names no region.
4. Given that the first region of the ranking cannot be reached, when the devices join, then both use the second; with lists that differ in one region the join succeeds as in the worked example of the specification.
5. Given use, expiry after 10 minutes (proposed), rejection or cancelling, when the invitation ends, then the inviting device leaves the temporary address within 5 seconds, and packets sent there later get no answer.
6. Given a stranger who knows the temporary address but not the secret, when it connects, then it is refused and learns no group data.
7. Given a relay lost during the join, when the new device is told, then the same code can be used again until it expires, unless approval had already been given.

**Checked by:** Automated tests with two local relay servers.

**Not included:** Screens 1.6 to 1.10; tests over public relays.

### KR-048 Find group devices on the local network

**As** a member of a group, **I want** my devices to find each other at home without a relay, **so that** sync at home needs no outside service.

- Kind: technical
- Phase: 2. Systems: Mac, Windows, Linux CI
- Covers: NET-07, NET-01. Screens: none. Gaps: GAP-11
- Depends on: KR-030, KR-031
- Owner action needed: OA-2: an Apple Silicon Mac and a Windows PC
- Assumes: none

**Accepted when**
1. Given two devices of a group on one network with all relays switched off, when they search, then they find each other within 10 seconds and open a normal session.
2. Given an announcement, when it is captured, then it holds only the fields of the specification and no device identifier, group name or person's name in clear text.
3. Given announcements of other groups and other apps, when they arrive, then they are ignored; a false announcement leads to a refused session and does not stop discovery.
4. Given a device whose address changed, when it announces itself again, then it is found again within 2 minutes.
5. Given refused permission or blocked multicast, when discovery runs, then the caller gets a distinct state, and connecting by the last known or a typed address still works where the system permits it.
6. Given the two systems, when discovery is built, then it sits behind one small interface with the implementation chosen in KR-006 for each system.

**Checked by:** Automated tests with a simulated network; a manual check with a Mac and a PC.

**Not included:** The text that explains the permission (phase 4); iOS.

### KR-049 Use another path when one fails

**As** a member of a group, **I want** a lost connection to be replaced by another one, **so that** a change of network does not stop sync.

- Kind: technical
- Phase: 2. Systems: Linux CI, Mac, Windows
- Covers: NET-05, NET-07, NET-02. Screens: none. Gaps: GAP-11, GAP-12
- Depends on: KR-046, KR-048
- Owner action needed: none
- Assumes: Q-20

**Accepted when**
1. Given a device to dial, when a connection is opened, then discovered, last known, manually entered and relay addresses are tried at the same time, and the local one is used if it answers within the time given in the specification.
2. Given a session on a local path, when that path is cut, then a new session through the relay is open within 60 seconds and the caller is told to continue there.
3. Given a relayed session and a local path, when the relay is cut, then the session moves to the local path in the same way.
4. Given a relayed session, when the devices come to the same network, then a local session opens and the relayed one is closed after that.
5. Given a manual address with a wrong device behind it, when it is tried, then it is refused and the other paths are still tried.
6. Given no working path, when the caller asks, then it gets "not reachable" with the time of last contact, and retries wait 1 second doubling up to 5 minutes with random variation (proposed) until the context is cancelled.
7. Given a successful connection, when it ends, then the address used has been stored as the last known address of that device.

**Checked by:** Automated tests that switch simulated paths on and off.

**Not included:** Opening direct paths by hole punching and router ports (phase 7).
