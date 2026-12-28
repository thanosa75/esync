# Phases 6 to 8: later themes

These themes follow the Mac and Windows release. They are not stories yet, because results of phases 0 to 5 will change them.

## Phase 6: iPhone and iPad apps

### Trial on a physical iPhone

Before any other iPhone work, a small Wails app on a physical iPhone calls Go, uses the Keychain and Face ID, and opens a session to a Mac on the local network and on mobile data. If a part fails, the fallback of VD-03 applies: a SwiftUI shell over the same core. The owner provides a Mac with Xcode, an iPhone, an iPad and the Apple membership (OA-4, OA-6). (PLT-03, GAP-21, GAP-22)

### Storage, keys and clipboard on iOS

The core uses a shared app-group container from the first iOS build, so that AutoFill can read it later. The key store, Face ID and clipboard interfaces receive an iOS implementation with expiry and local-only options. SQLite is tested on a device (VD-10). (SEC-V05, SEC-V11, SEC-V14, SEC-V15, GAP-18, GAP-26, GAP-28)

### Local network and suspended apps

The iPhone finds devices through the system Bonjour interface, with a declared service type and reason, and not with a Go multicast library. It connects outwards when the app is opened, because iOS suspends it otherwise. Sync resumes after suspension and on mobile data. (NET-02, NET-05, SYN-05, SYN-08, GAP-23, GAP-24)

### Camera for joining codes and code setup

On iPhone and iPad the camera reads joining codes, recovery kits and the QR codes of websites for one-time codes. Pasting stays possible. A refused camera permission or an unreadable code leads to the text field. (VLT-12, SEC-V06, NET-09, GAP-35, GAP-43)

### The 54 screens on iPhone and iPad

All 54 screens are built for iPhone and iPad and checked by touch and with VoiceOver. Backup and recovery kit use the share sheet, because save dialogs return an error on iOS. The approved design (VD-42) has all 54 screens for iPhone and iPad on the [canvas](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea); its Checklist page lists them. (PLT-01, PLT-06, GAP-21, GAP-27)

### Decision on the cleanup of old history

The history measured in phase 3 and in real use is compared with the storage of an iPhone. Only if it is too large is old history deleted: an absent device stops holding back the cleanup after 90 days, receives a fresh copy on return, and its unsent edits are merged (VD-18). (SYN-12, GAP-13)

### Second release: iPhone and iPad

The phase 4 scenario is repeated with at least two iPhones or iPads, after suspension and on mobile data. Review, signing and recovery drill of phase 5 are repeated for iOS. TestFlight is used for testing; the App Store is decided here (VD-15). (PLT-01, PLT-05, SEC-V13, GAP-19, GAP-20, GAP-22)

## Phase 7: Direct connections

### Direct connections between networks

Devices learn their public address by STUN, exchange it through the relay and open a direct path by hole punching. On Mac and PC the router may be asked to open a port by UPnP, NAT-PMP or PCP; on iOS it is not. The exit check is a direct path between two home networks and an automatic return to the relay when it is blocked. (NET-04, NET-05, GAP-12, GAP-39)

## Phase 8: Later

### AutoFill on iPhone and iPad

A native Swift extension reads the shared container and unlocks through the Keychain without running Argon2id, because its memory is limited. It is the first item after the iPhone release (VD-06). (GAP-25)

### Encrypted mailbox for offline devices

A relay or server could keep encrypted records for devices that are never online together (VD-27). It needs quotas, deletion rules and a new look at the metadata. Until then, one Mac or PC left on gives the same result.

### Browser extension

An extension could fill passwords on websites. It is outside both releases (REQUIREMENTS section 6) and is decided separately, with its own security review.
