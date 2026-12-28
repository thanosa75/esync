# Screens

Status: **design approved by the owner (VD-42), app not built**, 2026-12-28. The design has 54 screens, each drawn for iPhone, iPad, Mac and Windows (216 artboards).
They are on the design canvas [Krypton app designs](https://claude.ai/artifact/P2TSqFk4GARYvpNumXEBKh#page-decea906bdea), which is private to its owner.
Anyone else who builds or checks a screen needs access from the owner or an exported copy. The canvas has one page for each of the sections 1 to 5 below.
Its Checklist page lists all 54 screens. The numbers and names below were compared with that page on 2026-12-28 and are the same.
The requirement column differs for 1.4, 1.5, 1.11, 4.4 and 4.6. The entries below are the more recent ones for these five screens.
The stories that build each screen are listed in [stories/README.md](stories/README.md), section 9.
The same canvas has a Press kit page with the logos, app icons, colours, rules for using the logo and a short description of the app.
The logos and pages are also in this repository, in the [press kit](../press-kit/README.md).
The Colour options page compares six palettes. Option C was chosen (VD-39) and is applied to all screens.
The Mac and Windows columns belong to the first release, iPhone and iPad to the second (VD-40).

"Drawn" means that an approved design exists. A screen counts as built only when it runs in the app and has been checked against the design on that system.

**Open point.** Screens 2.9 and 2.11 say that a deleted entry is kept for 30 days. VD-18 deletes nothing in the first release. The stories assume that
entries are kept and that these texts change (Q-31 in [DECISIONS.md](DECISIONS.md), section 6).

## 1. Start

| No. | Screen | Requirement | iPhone | iPad | Mac | Windows |
|---|---|---|---|---|---|---|
| 1.1 | Welcome | VLT-03 | Drawn | Drawn | Drawn | Drawn |
| 1.2 | Name your first group | VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 1.3 | Create master password | SEC-V05 | Drawn | Drawn | Drawn | Drawn |
| 1.4 | Print recovery kit | VLT-09, VLT-19 | Drawn | Drawn | Drawn | Drawn |
| 1.5 | Check recovery kit | VLT-09, SEC-V19 | Drawn | Drawn | Drawn | Drawn |
| 1.6 | Join: scan or paste code | SEC-V06, NET-09 | Drawn | Drawn | Drawn | Drawn |
| 1.7 | Join: compare numbers | SEC-V17 | Drawn | Drawn | Drawn | Drawn |
| 1.8 | Join: create master password | SEC-V05, VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 1.9 | Join: receiving passwords | SYN-10 | Drawn | Drawn | Drawn | Drawn |
| 1.10 | Join: stopped | SEC-V17 | Drawn | Drawn | Drawn | Drawn |
| 1.11 | Use the recovery kit | SEC-V19, VLT-09 | Drawn | Drawn | Drawn | Drawn |
| 1.12 | Locked | SEC-V08 | Drawn | Drawn | Drawn | Drawn |

## 2. Everyday

| No. | Screen | Requirement | iPhone | iPad | Mac | Windows |
|---|---|---|---|---|---|---|
| 2.1 | Password list | VLT-01 | Drawn | Drawn | Drawn | Drawn |
| 2.2 | Entry with one-time code | VLT-10 | Drawn | Drawn | Drawn | Drawn |
| 2.3 | After Copy Password: Copy Code | VLT-10, SEC-V11 | Drawn | Drawn | Drawn | Drawn |
| 2.4 | New password with code setup | VLT-01, VLT-02, VLT-10 | Drawn | Drawn | Drawn | Drawn |
| 2.5 | Edit password | VLT-01, VLT-10 | Drawn | Drawn | Drawn | Drawn |
| 2.6 | Two versions | SYN-03 | Drawn | Drawn | Drawn | Drawn |
| 2.7 | No passwords yet | VLT-01, VLT-08 | Drawn | Drawn | Drawn | Drawn |
| 2.8 | No search results | VLT-01 | Drawn | Drawn | Drawn | Drawn |
| 2.9 | Delete password | VLT-01 | Drawn | Drawn | Drawn | Drawn |
| 2.10 | Previous passwords | VLT-07 | Drawn | Drawn | Drawn | Drawn |
| 2.11 | Recently deleted | VLT-01 | Drawn | Drawn | Drawn | Drawn |

## 3. People

| No. | Screen | Requirement | iPhone | iPad | Mac | Windows |
|---|---|---|---|---|---|---|
| 3.1 | People, devices and vaults | VLT-03, SYN-07 | Drawn | Drawn | Drawn | Drawn |
| 3.2 | Add: who is it for | VLT-03, VLT-05 | Drawn | Drawn | Drawn | Drawn |
| 3.3 | Add: joining code | SEC-V06 | Drawn | Drawn | Drawn | Drawn |
| 3.4 | Add: compare numbers | SEC-V17 | Drawn | Drawn | Drawn | Drawn |
| 3.5 | Add: done | SYN-10 | Drawn | Drawn | Drawn | Drawn |
| 3.6 | Add: stopped | SEC-V17 | Drawn | Drawn | Drawn | Drawn |
| 3.7 | What a person can see | VLT-05 | Drawn | Drawn | Drawn | Drawn |
| 3.8 | Remove device | VLT-03, SEC-V07 | Drawn | Drawn | Drawn | Drawn |
| 3.9 | Passwords to change | VLT-06 | Drawn | Drawn | Drawn | Drawn |
| 3.10 | New shared vault | VLT-03 | Drawn | Drawn | Drawn | Drawn |
| 3.11 | Who can use a vault | VLT-05 | Drawn | Drawn | Drawn | Drawn |

## 4. Settings

| No. | Screen | Requirement | iPhone | iPad | Mac | Windows |
|---|---|---|---|---|---|---|
| 4.1 | Settings | SEC-V08, SEC-V11, NET-07 | Drawn | Drawn | Drawn | Drawn |
| 4.2 | Change the master password of a group | SEC-V05 | Drawn | Drawn | Drawn | Drawn |
| 4.3 | Import passwords | VLT-08 | Drawn | Drawn | Drawn | Drawn |
| 4.4 | Backup | VLT-08, VLT-17, VLT-19 | Drawn | Drawn | Drawn | Drawn |
| 4.5 | Restore a backup | VLT-08 | Drawn | Drawn | Drawn | Drawn |
| 4.6 | Move group management | SEC-V16 | Drawn | Drawn | Drawn | Drawn |
| 4.7 | Sync status and clock warning | SYN-02, SYN-07, SYN-13 | Drawn | Drawn | Drawn | Drawn |

## 5. Groups

| No. | Screen | Requirement | iPhone | iPad | Mac | Windows |
|---|---|---|---|---|---|---|
| 5.1 | Add a group: new or join | VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 5.2 | New group | VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 5.3 | New group: create its master password | SEC-V05, VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 5.4 | Join another group | VLT-13, SEC-V06 | Drawn | Drawn | Drawn | Drawn |
| 5.5 | Passwords of one group | VLT-14 | Drawn | Drawn | Drawn | Drawn |
| 5.6 | One group open, one locked | VLT-18 | Drawn | Drawn | Drawn | Drawn |
| 5.7 | Unlock a locked group | VLT-18 | Drawn | Drawn | Drawn | Drawn |
| 5.8 | Settings of a group you manage | VLT-13, VLT-09 | Drawn | Drawn | Drawn | Drawn |
| 5.9 | Settings of a group someone else manages | VLT-13 | Drawn | Drawn | Drawn | Drawn |
| 5.10 | People in a group someone else manages | VLT-05, SYN-07 | Drawn | Drawn | Drawn | Drawn |
| 5.11 | Move or copy, with warning | VLT-04, VLT-15 | Drawn | Drawn | Drawn | Drawn |
| 5.12 | Leave a group | VLT-16 | Drawn | Drawn | Drawn | Drawn |
| 5.13 | Removed from a group | VLT-16 | Drawn | Drawn | Drawn | Drawn |

## Using a one-time code

1. **Set up.** On the website, the user chooses two-step sign-in with an authenticator app. In the vault entry they paste the setup key or
   `otpauth://` link, or scan the QR code on iPhone or iPad. The entry shows a live code, which the user types on the website to finish.
2. **Sign in.** The user chooses Copy Password and pastes it. The confirmation message offers Copy Code for up to 30 seconds, so the second copy
   needs no search. The code can also be copied from the entry, the password list, or with ⌥⌘C on a Mac.
3. **Share.** In a shared vault, every member sees the same code. Nobody has to ask the person whose phone was used for the setup.

The field is optional. For banks and the main email account, a separate authenticator is safer, because a vault that holds both the password and the code
opens the account by itself (GAP-44).

## Differences between systems

| System | Navigation | Notes |
|---|---|---|
| iPhone | Tabs at the bottom, one column. Groups are chosen with buttons above the list | Camera for joining codes and one-time code setup |
| iPad | Sidebar with a section for each group, list and details | Camera as on iPhone |
| Mac | Sidebar with a section for each group, list and details; menu bar; Settings in a dialog | Same layout on macOS 13 to 26 (VD-32). Window corners, window buttons, menus and system dialogs follow the installed version |
| Windows | Sidebar with a section for each group, list and details; Windows title bar | Codes are pasted as text |
