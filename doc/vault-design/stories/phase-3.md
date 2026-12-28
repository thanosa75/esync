# Phase 3: Record sync (replica)

Stories KR-050 to KR-064. The form, the assumptions (Q numbers) and the owner actions (OA numbers) are explained in [README.md](README.md).

**Exit check** (README.md of the plan, section 6): Randomised tests with 25 simulated devices: all converge after any order, loss or repetition of exchanges, including through intermediaries, after a network split and with wrong clocks.

### KR-050 Specify records and their exchange

**As** the developer of the `replica` package, **I want** a written specification of records, exchange and ordering with test vectors, **so that** all devices reach the same state by the same rules.

- Kind: technical
- Phase: 3. Systems: Documents
- Covers: SYN-01, SYN-03, SYN-04, SYN-05, SYN-06, SYN-12, SYN-14, SEC-V04, SEC-V02. Screens: none. Gaps: GAP-09, GAP-13, GAP-33, GAP-47
- Depends on: KR-025
- Owner action needed: none
- Assumes: Q-06, Q-27

**Accepted when**
1. The file doc/REPLICA_SPEC.md gives the byte format, size limits and format version of a record (one signed change that is never altered). Its fields are group, vault, author device, number in the author's own sequence, link to the author's previous record, replaced versions, UTC time, key number, payload and ML-DSA-65 signature.
2. The specification describes the exchange between two devices: the messages, their order and size limits, what is stored at each step, and the state after the connection is cut at each message.
3. The specification orders versions first by knowledge (a record is newer than the versions it names as replaced), then by time, then by the higher device identifier, and a new record is stamped later than all records it replaces. A worked example shows a device clock that is years ahead.
4. Each of these refusals has its own error code: bad signature, unknown author, author without the right to write, wrong group or vault, reused number with other content, and record after the last accepted number of a removed device.
5. The specification holds a written argument that any two devices with the same records show the same current values, whatever the order in which the records arrived.
6. The specification lists the metadata that stays visible and states that `replica` never reads the payload. It states that the full history is kept (working default VD-18).
7. The specification has test vectors for valid records and for each refusal, and the entry DEF-01 in doc/ARCHITECTURE.md points to it (DECISIONS.md, section 4).

**Checked by:** A comparison of the test vectors in CI, and reading by the reviewer in KR-051.

**Not included:** The content of entries and the merging of fields (phase 4); deletion of history (phase 6).

### KR-051 Have the `replica` specification reviewed by someone else

**As** the project owner, **I want** a review by a person or agent that did not write the specification, **so that** faults that would lose passwords are found before code exists.

- Kind: technical
- Phase: 3. Systems: Documents
- Covers: none. Screens: none. Gaps: GAP-09
- Depends on: KR-050
- Owner action needed: none
- Assumes: none

**Accepted when**
1. The review record states that the reviewer did not write doc/REPLICA_SPEC.md. It names the reviewer by role, not by person.
2. Given the test vectors of the specification, when the reviewer recalculates all of them with a separate program, then every difference is recorded as a finding.
3. The review answers these questions in writing, each with an example: can two devices with the same records differ; can a value disappear without being shown; can an intermediary (a device that passes records on) change, hide or invent a record unnoticed; what happens when a restored old backup uses record numbers again.
4. Each of SYN-01 to SYN-14 and SEC-V02, SEC-V04, SEC-V07 and SEC-V18 is matched to a section of the specification. A missing rule is a finding.
5. Each finding has a number, a severity and a resolution. While one finding is open, the specification stays marked "draft" and the stories that implement it do not start.
6. After the last change, the specification is marked "reviewed" with a version and a date.

**Checked by:** The review record in the repository and the output of the second program.

**Not included:** The external security review (phase 5).

### KR-052 Write and verify a signed record

**As** the developer of the vault core, **I want** each change stored as a signed record that nobody can alter unnoticed, **so that** a device can trust a record whichever device passed it on.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SEC-V02, SEC-V04, SYN-04, SYN-06, SYN-14. Screens: none. Gaps: GAP-33, GAP-09
- Depends on: KR-051, KR-027
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a payload, a vault and the replaced versions, when a record is created, then its bytes match the test vectors of doc/REPLICA_SPEC.md and its signature verifies with the author's public key.
2. Given a system clock that is a year behind, when a record replaces others, then its time is later than that of every replaced record. Otherwise its time is the system time in UTC.
3. Given a valid record, when any single byte is changed, then verification fails with an error code.
4. Given a record with an unknown format version, when it is read, then it is refused with an error that names the version, and it is not treated as damaged data.
5. Given a locked group, when a record is created, then the call returns an error; verifying a record still works.
6. Given input that is too large or cut off, when it is decoded, then it is refused before memory for it is reserved. A fuzz test covers the decoder.

**Checked by:** Automated tests: test vectors, changed bytes and fuzzing.

**Not included:** Storage; encryption of the payload (phase 4).

### KR-053 Store records through an interface of the caller

**As** the developer of the vault core, **I want** `replica` to use the storage that I provide, **so that** the vault can use SQLite while `replica` stays free of a database.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-02, LIB-07, SYN-05. Screens: none. Gaps: GAP-09, GAP-47
- Depends on: KR-052
- Owner action needed: none
- Assumes: Q-11

**Accepted when**
1. Given no network, when the caller appends a record, then it is stored with the next number of this author and its identifier is returned. It can be read back after the store is restarted.
2. The storage interface is defined in `replica`, holds only the operations that `replica` calls, and treats group and vault identifiers as opaque values. The module gets no database dependency.
3. A reusable test suite checks any implementation of the interface, and an implementation in memory passes it.
4. Given two faulty implementations, one that loses a write and one that returns records of another group, when the suite runs, then each of them fails it.
5. Given a store error or a full disk, when the caller appends a record, then the call returns an error, the number is not used up, and earlier records stay readable.
6. Given ten Append calls at the same time, when all have returned, then there are ten records with consecutive numbers.
7. Given an older store that was restored and would use a record number again, when the caller appends a record, then this is detected as doc/REPLICA_SPEC.md describes, before the new record is written.

**Checked by:** Automated tests with the store in memory and with the faulty stores.

**Not included:** The SQLite store (phase 4).

### KR-054 Exchange missing records between two devices

**As** a member of a group, **I want** two devices that meet to exchange everything the other one lacks, **so that** my edits spread without a central copy.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-01, SYN-07, SYN-08, SYN-09, SYN-11, SEC-V07. Screens: none. Gaps: GAP-09
- Depends on: KR-053, KR-032
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given device A with 100 records and device B with 50 other records, when they sync once over one session, then both hold the same 150. The result states the numbers of records and bytes sent and received.
2. Given a record written on device C and fetched by device B, when C is switched off and A syncs with B, then A receives the record and verifies the signature of C.
3. Given a group that is locked on one or both devices, when they sync, then the exchange completes in both directions.
4. Given two devices with no changes since their last sync, when they sync again, then no record is transferred.
5. Records are requested only after the signed member list has been exchanged (KR-032). A device that this list shows as removed receives no records.
6. Given a complete exchange, when the caller queries the partner, then the time and partner of this sync are returned for that device. An incomplete exchange does not change this time.
7. Given a partner that sends an altered record or a record of an unknown author, when it is received, then it is refused with an error code and is neither stored nor passed on. Valid records of other authors are still accepted.

**Checked by:** Automated tests with three simulated devices.

**Not included:** Resuming after a cut (KR-055); showing the sync time on screen (phase 4).

### KR-055 Continue after an interruption or a long absence

**As** a member of a group, **I want** sync to continue where it stopped, also after months, **so that** nothing is lost or doubled.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-05, SYN-12, NET-05. Screens: none. Gaps: GAP-09
- Depends on: KR-054
- Owner action needed: none
- Assumes: Q-11

**Accepted when**
1. Given a connection that is cut after each message in turn, and after random numbers of bytes, when the devices sync again, then both hold the same records, each one once.
2. Given an interrupted sync, when the next sync runs, then records already confirmed as stored are not sent again. The counted bytes show this.
3. Given a process that is stopped while it stores received records, when it restarts, then every record is either complete or absent, and sync finishes.
4. Given a second session over another path, or with another partner that holds the same records, when it completes, then the result is the same.
5. Given a device that was absent for 400 simulated days and has 20 unsent edits, when it returns, then its edits reach all others and it receives all of theirs. The other devices did not wait for it.
6. Given a full disk on the receiving device, when sync runs, then it ends with an error and stored records stay valid. It completes after space is available.

**Checked by:** Automated tests with cut connections, store faults and a simulated clock.

**Not included:** Deletion of old history (working default VD-18, phase 6).

### KR-056 Notice missing or contradictory records

**As** a member of a group, **I want** my device to notice when the records of an author are incomplete, **so that** a faulty or dishonest device cannot hide a change in the middle of the sequence.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-06, SYN-07. Screens: none. Gaps: GAP-09
- Depends on: KR-054
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given 10 records of one author, when a partner leaves out record 5, then the gap is reported with author and number. Records 6 to 10 are kept as doc/REPLICA_SPEC.md describes, but the device does not claim to hold record 5.
2. Given a reported gap, when the device syncs with a device that has record 5, then the gap closes and the report disappears.
3. Given two different records with the same author and number, when a device holds both, then both identifiers are reported. Every device treats the two records in the way the specification describes.
4. Given a record whose link to the author's previous record does not match, when it is received, then it is reported with an error code.
5. Given a partner that withholds the newest records (8 to 10 of 10), when sync runs, then no gap is reported; the last known number and sync time stay old and can be queried. The package documentation states that this case cannot be detected.
6. Given a partner that claims to hold a record and does not deliver it, when sync runs, then this is reported and the records of other authors are still exchanged.

**Checked by:** Automated tests with a manipulated partner.

**Not included:** Display on screen (phase 4).

### KR-057 Give every device the same current version

**As** a member of a group, **I want** all devices to show the same current version and keep the competing ones, **so that** no password disappears because two people edited at the same time.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-01, SYN-03, SYN-04, SYN-14. Screens: none. Gaps: GAP-33
- Depends on: KR-053
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given an item (the object whose versions the records describe), when the caller asks for it, then `replica` returns all versions that no other version replaces, in the order of doc/REPLICA_SPEC.md; the first one is current.
2. Given an edit made with knowledge of another edit, when its device clock is 1 year behind, then it is still the newer one.
3. Given three independent edits, when all devices have them, then the one with the latest time is current on every device, and the two others are returned as competing versions (working default VD-24).
4. Given two independent edits with equal times, when all devices have them, then the edit of the device with the higher identifier is current on every device.
5. Given a device with a clock 1 year ahead, when its edit competes with another, then its edit is current and the other value stays listed. A later edit that replaces both is current and has a later time than both.
6. Given the same records inserted in 1,000 random orders, when each result is compared, then all are the same.
7. Given a delete and an edit made independently, when the item is read, then both are returned as competing versions, so that the caller can keep the edit. A record that names an unknown replaced version is kept and reported as incomplete.

**Checked by:** Automated tests with random order and simulated clocks.

**Not included:** Merging of fields and showing the versions (phase 4).

### KR-058 Refuse records from someone who may only read

**As** an administrator of a group, **I want** other devices to reject changes signed by the device of a reader, **so that** a person with reading rights cannot change a shared vault.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SEC-V02, SEC-V16, VLT-05. Screens: none. Gaps: GAP-09
- Depends on: KR-054
- Owner action needed: none
- Assumes: Q-06, Q-27

**Accepted when**
1. `replica` asks a small policy interface of the caller whether an author may write to a vault, and knows no roles itself. The package `peer` provides an implementation based on the signed member list.
2. Given a record of an editor or an administrator, when a device receives it, then it is accepted. Given a record of a reader, or of a person without access to the vault, then it is refused with an error code, not stored and not passed on.
3. Given the device of a reader, when the caller appends a record, then an error is returned before a record is created.
4. Given an editor who is changed to reader, when devices apply the signed role change, then records up to the last record number named in it stay valid, and every device refuses later ones.
5. Given a device that applies the role change late, when it has applied it, then it has the same set of effective records as the others.
6. Given a reader who is changed to editor, when the first new record arrives at a device that knows the change, then it is accepted. A device that does not know the change yet accepts the record at a later sync and reports no fault.

**Checked by:** Automated tests with four simulated devices and a modified reader app.

**Not included:** Withholding keys from readers, which the design does not do; screens 3.7 and 3.11.

### KR-059 Ignore what a removed device writes later

**As** an administrator of a group, **I want** records written by a device after its removal to be refused everywhere, **so that** a removed device cannot bring in changes through another device.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SEC-V07, SYN-01, SYN-09. Screens: none. Gaps: GAP-31, GAP-09
- Depends on: KR-054, KR-039
- Owner action needed: none
- Assumes: Q-24, Q-27

**Accepted when**
1. Given a removal that names 40 as the last accepted record number of the removed device, when records arrive, then records 1 to 40 stay valid and are passed on. Record 41 is refused, also when a remaining device delivers it.
2. Given a device that stored record 41 before it learned of the removal, when it applies the removal, then record 41 no longer counts for the current version and is reported to the caller. All devices then agree.
3. Given a device that knows the removal, when it appends a record, then it uses the new key number. An Append call with the old key number is refused.
4. Given a remaining device that was offline and wrote under the old key, when it returns, then its records are accepted, because it was not removed.
5. Given a recovery that removes a lost administering device (KR-042), when records of that device arrive, then the same rule applies to them.
6. Given records of the removed device that other records name as replaced versions, when the removal is applied, then they are kept, so that no link is broken.

**Checked by:** Automated tests with five simulated devices and late arrival.

**Not included:** The list of passwords to change (phase 4).

### KR-060 Limit how many devices sync at once

**As** a member of a group, **I want** my device to sync with a few others at a time and to prefer those that are often on, **so that** a large group does not overload devices and relays.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SYN-11, NET-14. Screens: none. Gaps: GAP-32
- Depends on: KR-054
- Owner action needed: none
- Assumes: Q-28

**Accepted when**
1. Given 3 open sync sessions for one group (all limits in this story are proposed), when a further one is requested, then it is refused with "busy, try later" and tried again after a growing waiting time (NET-14).
2. Given several possible partners, when a device chooses, then those seen most often during the last 7 days are tried first and those without history last. On a simulated clock, each reachable partner is tried at least once in 24 hours.
3. Given a connected partner, when a local edit is made or a new record arrives from another device, then a sync with that partner starts within 5 seconds. Without new records, each partner is contacted at most once every 15 minutes.
4. Given 25 simulated devices that are all online, when one makes an edit, then it reaches all of them within 5 simulated minutes, and no device has more than 3 sessions.
5. Given that the preferred partner is switched off, when the other devices sync, then they still reach the same records, so no single device is required.
6. Given a partner that stops responding, when 60 seconds have passed, then it is dropped and its session slot is free.

**Checked by:** An automated simulation with a simulated clock that prints the measured numbers.

**Not included:** Settings for these limits.

### KR-061 Keep the records of two groups apart

**As** a member of two groups, **I want** records and keys of one group never to reach the other, **so that** my office does not learn about my home group.

- Kind: technical
- Phase: 3. Systems: Linux CI, Mac, Windows
- Covers: SEC-V18, NET-11. Screens: none. Gaps: GAP-47
- Depends on: KR-054, KR-043
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given one device in the groups Home and Office, each with its own replica, store area, identity and settings, when edits are made in both, then each edit spreads only within its group.
2. Given a session that belongs to one group, when a record with another group identifier arrives, then it is refused with an error code, the session ends and nothing is stored.
3. Given a device that is only in Office, when all sync has finished, then a test that searches all bytes it received and stored for marker texts finds no record, key, identifier or name of Home.
4. Given the device that is in both groups, when its identities are compared, then its device identifier and its relay address differ between the two groups.
5. Given two groups, when one is stopped or deleted, then the records, sessions and settings of the other are unchanged.
6. Given the same vault identifier or item identifier in both groups, when both sync, then nothing is mixed.

**Checked by:** Automated tests with three devices and two groups.

**Not included:** Locking each group on its own and copying between groups (phase 4).

### KR-062 Prove that 25 devices always agree

**As** the project owner, **I want** randomised tests with 25 simulated devices, **so that** I can rely on the sync before real passwords use it.

- Kind: technical
- Phase: 3. Systems: Linux CI
- Covers: SYN-01, SYN-05, SYN-09, SYN-11, SYN-14. Screens: none. Gaps: GAP-09, GAP-32
- Depends on: KR-056, KR-055, KR-057, KR-060
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given 25 simulated devices that make random edits while exchanges run in random order and are cut, repeated or lost, when a final period with all connections ends, then all devices hold the same records and show the same current versions.
2. Given a chain in which each device reaches only its neighbours, when the exchanges finish, then the first and the last device, which never met, agree.
3. Given a network split into two halves that both edit the same items, when the halves are joined, then all devices agree and no value is missing from the competing versions.
4. Given device clocks between 1 year behind and 1 year ahead, when the run ends, then all devices agree, and no edit made with knowledge of another edit loses to it.
5. Each run prints its seed (the start value of its random choices), and the same seed repeats the same steps. CI runs at least 100 new seeds, and a longer run of 10,000 seeds can be started by hand.
6. Given a fault built in on purpose (the tie-break left out, or one record dropped without notice), when the tests run, then it is found within 100 seeds.
7. Given any finished run, when the stored records are counted, then on every device their number equals the number of different record identifiers, so nothing is stored twice.

**Checked by:** The simulation in CI and the stored output of one run with 10,000 seeds.

**Not included:** Real networks; the SQLite store.

### KR-063 Measure size and time at the capacity target

**As** the project owner, **I want** measured numbers for 5,000 entries with 10 versions each, **so that** the decision to keep the full history rests on a measurement.

- Kind: technical
- Phase: 3. Systems: Linux CI
- Covers: SYN-12. Screens: none. Gaps: GAP-13
- Depends on: KR-054
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given the store in memory, when the measuring program runs, then it creates 50,000 records (5,000 items with 10 versions each, payload of 512 bytes) by 25 authors.
2. DECISIONS.md states the total encoded size, the size of the signatures and their share of the total (about 165 MB of signatures expected), and the size of one record without payload.
3. DECISIONS.md states the time and the bytes for a first sync of a new device and for a sync after one edit, on a named type of CI runner.
4. DECISIONS.md states the peak memory of both sides at 10,000 and at 50,000 records. Sync works in portions: the peak at 50,000 records is at most twice the peak at 10,000 (proposed).
5. Given the same code, when the program is run again with one command, then it gives the same sizes.
6. If a result contradicts the reason for working default VD-18 (a Mac or PC can store the full history), then this is written as a finding for the owner. No cleanup of history is built.

**Checked by:** The benchmark run and the entry in DECISIONS.md.

**Not included:** Cleanup of history; measurements with SQLite (phase 4) and on iPhone (phase 6).

### KR-064 Publish the module with `peer` and `replica`

**As** a developer of another Go program, **I want** numbered versions of the second module, **so that** I can use enrolment and sync in my own program.

- Kind: technical
- Phase: 3. Systems: Linux CI
- Covers: LIB-01, LIB-02, LIB-08. Screens: none. Gaps: GAP-38, GAP-01
- Depends on: KR-062, KR-061, KR-021
- Owner action needed: none
- Assumes: Q-21

**Accepted when**
1. Given a tag sync/vX.Y.Z, when it is pushed, then `make ci` runs and a release note is created, and no esync binary changes. A failing check, an invalid version, or version 1 or higher is refused.
2. The published go.mod of the module names a published version of the root module and contains no replace line.
3. Given the first published tag, when a sample program outside the repository gets the module with `go get`, then it creates a group on two nodes over loopback, joins with a code and syncs 10 records.
4. Given a wrong code, when the sample tries to join, then it ends with an error that carries an E code (LIB-05), and the library writes nothing to stdout or stderr.
5. Each exported name has a documentation comment. The package text and README.md state that the module is at v0 and has not been reviewed externally.
6. The dependency versions that the sample gets are those pinned in the module.

**Checked by:** A trial tag, then the sample program with the published version.

**Not included:** A stable version 1; signing.
