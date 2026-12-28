# Phase 5: Desktop release gate

Stories KR-132 to KR-142. The form, the assumptions (Q numbers) and the owner actions (OA numbers) are explained in [README.md](README.md).

**Exit check** (README.md of the plan, section 6): Review findings resolved; restore from backup and recovery kit demonstrated on both systems. First release: Mac and Windows.

### KR-132 Prepare the material for the external review

**As** the independent reviewer, **I want** the specifications, the threat description and a fixed version of the code, **so that** I can review without asking for missing parts.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: SEC-V13. Screens: none. Gaps: GAP-20
- Depends on: KR-129, KR-130, KR-131, KR-063
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a tagged commit and a clean machine of each system, when the documented commands are run, then the app builds.
2. Given the review package, when the reviewer opens it, then it names the documents for key handling, sessions, records, backup and update, and lists what is protected and what is not (doc/vault-design/README.md, section 5).
3. Given the package, when its questions are read, then they ask explicitly about the group key mixed in above TLS and HPKE (GAP-34), the rule for the recovery key (VD-41), ML-DSA-65 without a second signature (working default VD-09) and the session ciphers (GAP-16).
4. Given GAPS.md, when the package is compared with it, then all known weaknesses and accepted limits are listed, and every open defect with a security effect is stated.
5. Given all files of the package, when they are searched, then they contain no real password, key or personal data.
6. Given a person who did not write the code, when they follow the instructions, then every step that fails is corrected before the package is given out.

**Checked by:** A trial of the package by a second person.

**Not included:** The review itself (KR-133).

### KR-133 Have the design and code reviewed independently

**As** the project owner, **I want** a written report by an independent reviewer, **so that** real passwords are stored only after somebody else has checked the design.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: SEC-V13. Screens: none. Gaps: GAP-20
- Depends on: KR-132
- Owner action needed: OA-5: appoint an independent security reviewer
- Assumes: none

**Accepted when**
1. Given the finished report, when the owner reads it, then it states that the reviewer took no part in the design or the code, and names the reviewed commit.
2. Given the questions of the review package, when the report is compared with them, then it covers every one, including key handling, sync, recovery and both desktop apps.
3. Given any finding in the report, when it is read, then it has a number, a severity, evidence and a recommendation.
4. Given the report, when its findings are recorded, then every finding is entered in GAPS.md with its state, and details that would help an attacker stay private until the fault is corrected.
5. Given a report that is incomplete or made for another commit, when it is checked, then this story stays open.

**Checked by:** Comparison of the report with the questions in the package.

**Not included:** Correcting the findings (KR-134).

### KR-134 Resolve the findings of the review

**As** the project owner, **I want** every finding corrected or decided, **so that** no known serious fault is released.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: SEC-V13. Screens: none. Gaps: GAP-20
- Depends on: KR-133
- Owner action needed: OA-5: the reviewer confirms the corrections
- Assumes: none

**Accepted when**
1. Given the findings, when the work is complete, then each is either corrected, with a test that fails without the correction, or accepted by the owner with a reason in DECISIONS.md.
2. Given a finding of one of the two highest severities, when its state is checked, then it is corrected and not only accepted.
3. Given the corrections of these two severities, when they are complete, then the reviewer confirms them in writing on a named commit.
4. Given a corrected format or rule, when the specifications and test vectors are compared with the code, then they match.
5. Given a correction that changes a data format, when earlier test data is opened, then it is refused with a message or converted, as the correction states.
6. Given the corrected code, when the scenarios of KR-129 and KR-130 are run again, then they pass. Corrections that need several changes are divided into one pull request for each finding.

**Checked by:** A table of findings with links to tests and decisions, and the written confirmation of the reviewer.

**Not included:** New functions.

### KR-135 Decide the name before identifiers are registered

**As** the project owner, **I want** the name Krypton checked, **so that** the app does not have to be renamed after its release.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: none. Screens: none. Gaps: GAP-52
- Depends on: KR-065
- Owner action needed: OA-3: have the name checked for trademarks, app stores and domains
- Assumes: none

**Accepted when**
1. Given the name Krypton, when it has been checked for software trademarks in the intended countries, in the app stores and in the usual domains, then DECISIONS.md holds the result with its sources and date.
2. Given the earlier authenticator called Krypton by krypt.co, when the result is read, then it assesses that product by name.
3. Given a cleared name, when the decision is recorded, then the final bundle identifier and Windows package identity are recorded with it.
4. Given a name that is not cleared, when a replacement is chosen and changed in its one place in the code, then the built apps show the old name nowhere.
5. Given no decision yet, when anyone plans to register a certificate, app or domain under the name, then the registration is not made.

**Checked by:** Reading of the recorded result, and a search of the built apps for the name.

**Not included:** Designing a new logo.

### KR-136 Obtain permission for the relays or change the list

**As** the project owner, **I want** a written answer from the operator of the default relays, **so that** sync between networks does not rest on a use that was never permitted.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: NET-07, NET-12, NET-14. Screens: none. Gaps: GAP-36
- Depends on: KR-115
- Owner action needed: OA-1: ask Tailscale for written permission, or name another list
- Assumes: Q-36

**Accepted when**
1. Given the request to Tailscale, when it is sent, then it describes the app name, the expected number of devices, the traffic measured in phase 0 and the limits the app applies, and request and answer are recorded in DECISIONS.md.
2. Given permission with conditions, such as a rate or a way of naming the app, when the app settings are checked, then every condition is met.
3. Given a refusal, when the owner names another list, then that list is the default, and two devices on different networks join and sync through it.
4. Given no answer, when the release is prepared, then this counts as not permitted, and the first release waits or uses another list.
5. Given an existing test group and a changed default, when the group's signed settings carry the new address, then its devices receive it, and local sync works throughout.

**Checked by:** The written answer, and a join and sync between two networks with the final default list.

**Not included:** Running own relays.

### KR-137 Protect the release process of the apps

**As** a person who downloads Krypton, **I want** releases to be made only from reviewed code by a protected process, **so that** nobody can replace the app unnoticed.

- Kind: technical
- Phase: 5. Systems: Mac, Windows (CI)
- Covers: PLT-05. Screens: none. Gaps: GAP-19
- Depends on: KR-066, KR-064
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given a vault version tag, when it is on a commit of `main` with passing checks, then the release workflow starts; for any other commit or branch it stops.
2. Given a started release, when the owner has not approved it in the protected environment, then nothing is signed or published.
3. Given a pull request, also from a fork, when its workflow tries to read the signing credentials, then it cannot, because only the protected environment holds them.
4. Given the rolling `latest` release of the `esync` command (.github/workflows/build.yml), when a vault release is made, then that release contains no vault files and this story does not change its workflow.
5. Given a published release, when it is inspected, then it has a version, SHA-256 sums and a build attestation that links the files to the commit, and a published version is never replaced.
6. Given workflow actions pinned to commits, when a published file is changed in a test, then the check of sums and attestation fails.

**Checked by:** A trial release with a pre-release tag, and attempts from a branch, from a fork and without approval.

**Not included:** Signing with real certificates.

### KR-138 Sign and notarise the Mac app

**As** a Mac user, **I want** an installer that macOS recognises, **so that** I know that the app comes from its publisher.

- Kind: technical
- Phase: 5. Systems: Mac
- Covers: PLT-05, PLT-01, SEC-V12. Screens: none. Gaps: GAP-19
- Depends on: KR-135, KR-137
- Owner action needed: OA-4: Apple Developer Program membership
- Assumes: Q-37

**Accepted when**
1. Given the release workflow, when it runs, then it signs the app with a Developer ID and the hardened runtime, has it notarised by Apple and puts it in a disk image with the notarisation ticket attached (distribution outside the store, working default VD-15).
2. Given the disk image downloaded with a browser on macOS 13 and on macOS 26, when the user opens the app, also offline, then no warning about an unknown developer appears.
3. Given the signed app, when it is checked with `codesign` and `spctl`, then both checks pass, the app has only the entitlements it uses, other processes cannot debug it and the web view cannot be inspected.
4. Given a signed app with one byte changed, when it is started or checked, then macOS refuses to start it or the signature check fails.
5. Given that notarisation is refused or not answered, when the workflow runs, then it fails and nothing is published.
6. Given the signed app, when the user restarts it and then installs the next version, then the key store and Touch ID still work. Groups created with an unsigned test build are not carried over.

**Checked by:** A run of the workflow, and a manual installation on macOS 13 and 26.

**Not included:** The Mac App Store; Intel Macs.

### KR-139 Sign the Windows app and its installer

**As** a Windows user, **I want** an installer with a valid signature, **so that** I know that the app comes from its publisher.

- Kind: technical
- Phase: 5. Systems: Windows
- Covers: PLT-05, PLT-01, SEC-V12. Screens: none. Gaps: GAP-19
- Depends on: KR-135, KR-137
- Owner action needed: OA-4: Windows code signing certificate or signing service
- Assumes: Q-13

**Accepted when**
1. Given the release workflow, when it runs, then it signs the app and the installer for amd64 and arm64 with a time stamp, and the signing key stays in hardware or a cloud signing service.
2. Given the signed app and installer, when the user opens their properties and `signtool verify` is run, then both show the publisher and a valid signature, and the web view of the app cannot be inspected.
3. Given Windows 11 on amd64 and on arm64, when a user without administrator rights installs for their own account, then the app starts, and uninstalling asks before any vault data is deleted.
4. Given a PC without the web view runtime, when the installer runs, then it installs the runtime or says what is missing.
5. Given a signed file with one byte changed, when it is checked, then the signature is shown as invalid.
6. Given that the signing service is not available, when the workflow runs, then it fails and nothing is published.
7. Given the download page, when the user reads it, then it says that Windows may still show a warning for a new publisher, and how to check the signature.

**Checked by:** A run of the workflow, and a manual installation on both processor types.

**Not included:** The Microsoft Store; a guarantee that SmartScreen shows no warning.

### KR-140 Install a verified update without losing data

**As** a user of Krypton, **I want** to install a newer version over the old one and check where it comes from, **so that** I stay up to date without risk to my passwords.

- Kind: user
- Phase: 5. Systems: Mac, Windows
- Covers: PLT-05, SYN-02. Screens: none. Gaps: GAP-19
- Depends on: KR-138, KR-139
- Owner action needed: none
- Assumes: none

**Accepted when**
1. Given an installed signed version, when the user installs a newer signed version over it by hand, then groups, entries, settings and device identities are unchanged and sync works.
2. Given a download, when the user reads the instructions beside it, then they say how to check the signature and the SHA-256 sum on that system.
3. Given an unsigned file or a file signed by another publisher, when the documented check is made, then it fails; on the Mac, the system also does not let that app read the key store items of Krypton.
4. Given data in a newer format, when an older version is installed over it, then it refuses to open the data with a message and does not change it.
5. Given two devices with neighbouring versions, when they meet, then they sync, or the older one says that it must be updated.
6. Given an installed app, when its network traffic is observed, then it does not download or install updates by itself and connects to no update server.

**Checked by:** A manual test with two trial releases on a Mac and a Windows PC.

**Not included:** Automatic updates and update notices; the documents do not describe them.

### KR-141 Rehearse the loss of the administering device

**As** the project owner, **I want** to restore a group from a printed kit and a backup file, **so that** I know before the release that nobody is locked out.

- Kind: technical
- Phase: 5. Systems: Mac, Windows
- Covers: VLT-09, VLT-17, VLT-19, SEC-V13, SEC-V19. Screens: none. Gaps: GAP-41, GAP-50, GAP-54
- Depends on: KR-134, KR-140
- Owner action needed: none
- Assumes: Q-11, Q-33

**Accepted when**
1. Given signed builds and a made-up group of three people, when the administering Mac is taken away and the printed kit is used on a Windows PC of the group, then that PC manages the group and all devices refuse the lost Mac.
2. Given the same group setup with an administering Windows PC, when it is taken away and the kit is used on a Mac of the group, then the Mac manages the group and all devices refuse the lost PC.
3. Given that all devices are gone, when a new device of each system restores the group from the backup file and the kit, then entries, earlier passwords and codes equal the recorded originals.
4. Given the lost device opened again, when it signs a removal, then every device that knows of the recovery ignores it.
5. Given a member who forgot the master password, when they join again and restore with their own kit, then their Personal vault is back; the group kit does not open that backup.
6. Given the kit of the wrong group or a damaged backup, when it is used, then it is refused with a message and nothing changes.
7. Given a person who did not build the app and has only the printed instructions, when they perform these steps, then each unclear step is corrected and repeated.

**Checked by:** A manual drill with a written record for each system.

**Not included:** iPhone and iPad (repeated in phase 6).

### KR-142 Publish the first release for Mac and Windows

**As** a member of a household or an office, **I want** to download the first release, **so that** I can keep real passwords in it.

- Kind: user
- Phase: 5. Systems: Mac, Windows
- Covers: PLT-01, PLT-05, SEC-V13. Screens: none. Gaps: GAP-19, GAP-20, GAP-36, GAP-52
- Depends on: KR-141, KR-136
- Owner action needed: OA-1, OA-3, OA-4 and OA-5 are complete; the owner approves the release
- Assumes: Q-01

**Accepted when**
1. Given the release candidate, when it is checked, then all stories of phases 4 and 5 are accepted, every review finding is resolved, and its commit is the one the reviewer confirmed or differs only by changes that the reviewer has seen.
2. Given the release checklist, when the name, the relay permission or replacement list, or one of the two signatures is not recorded, then the release stops.
3. Given the published release, when its files are listed, then it holds a Mac disk image for Apple Silicon and Windows installers for amd64 and arm64, with sums and attestation.
4. Given the files downloaded from the release page on one Mac and one Windows PC on different networks, when a group is created, joined and synced, then all three work.
5. Given the release text, when a user reads it, then it names the supported systems, says that iPhone and iPad follow and that the `esync` command is separate, and describes the accepted limits in plain words.
6. Given the release, when CHANGELOG.md, the root README.md and SCREENS.md are read, then they describe the released state and say that test groups are not carried over.

**Checked by:** A checklist signed off by the owner, and a test with the downloaded files.

**Not included:** iPhone, iPad and direct connections.
