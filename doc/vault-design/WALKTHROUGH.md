# Shared vault: process walkthrough

| | |
|---|---|
| Status | **Draft for owner review.** This describes the proposed design. None of it is implemented. |
| Version | 0.13, 2026-12-28 |
| Audience | Project owner |
| Companions | [README.md](README.md) · [REQUIREMENTS.md](REQUIREMENTS.md) · [GAPS.md](GAPS.md) · [DECISIONS.md](DECISIONS.md) |

A group is a set of people who share vaults, for example Home or Office. A device joins a group once, by a single-use code from a device that is already enrolled. From then on it syncs with any
other device of the group it can reach, and no device holds a master copy. One administering device adds and removes people.
Sections 1 to 9 describe one group. Section 10 describes several groups in one app.

| Process | Section |
|---|---|
| Keys and what each one protects | [1](#1-keys) |
| New group | [2](#2-new-group) |
| New member | [3](#3-new-member) |
| Further device of a member | [4](#4-further-device-of-a-member) |
| Connection and sync | [5](#5-connection-and-sync) |
| Changing an entry | [6](#6-changing-an-entry) |
| Competing edits | [7](#7-competing-edits) |
| Removing a member or a device | [8](#8-removing-a-member-or-a-device) |
| Loss of the administering device | [9](#9-loss-of-the-administering-device) |
| Several groups in one app | [10](#10-several-groups-in-one-app) |

The components are shown in [README.md, section 4](README.md#4-goal-2-the-vault), and the network paths in
[Connections between different networks](README.md#connections-between-different-networks).

## 1. Keys

![Device keys, shared keys and the group signing key, with the use of each](../diagrams/vault-keys.png)

*Figure 1. A session needs both the device's own key and the group key. An entry key is derived from both the vault key and the group key.*

- **Device key pairs.** Each device creates its own. The private halves never leave the device.
- **Group key.** One random 256-bit secret held by every device of the group. It is a shared secret and has no public half.
- **Vault key.** One for each vault, held only by the devices of that vault's members.
- **Group signing key pair.** It authorises adding and removing people. The private half exists only on the administering device.
  Every device knows the public half.
- **Recovery key.** It exists only in the printed recovery kit. It can appoint a new administering device and open the group's backup file.
  Every device knows its public half.

## 2. New group

![Sequence for creating a group on the first device](../diagrams/vault-new-group.png)

*Figure 2. The first device creates all group secrets and becomes the administering device.*

1. The administrator names the group and chooses a master password for it on the first device. The password opens this group on this
   device only and is never sent.
2. The app creates the device's key pairs, the group key, the group signing key pair, the recovery key and a key for each vault.
3. The secrets are encrypted under this master password. The identity key goes into the operating system's key store, so the
   device can sync while the vault is locked.
4. The app prints the recovery kit. The user types it back as a check, and the app then erases the recovery key from the device. Whoever holds the kit can take over administration, so it must be stored securely.

## 3. New member

![Sequence for adding a new member, including the six-digit check](../diagrams/vault-new-member.png)

*Figure 3. The code opens the connection. Approval on the administering device completes the joining.*

1. The administering device creates a single-use 128-bit secret and shows it, with its network addresses, as a QR code and as text. The text
   has 47 characters for one IPv4 address and more for several.
2. Both devices derive a temporary relay address and a region from the secret. The region is one from Tailscale's relay list. The administering
   device listens there until the code expires.
3. The new device creates its own key pairs, reads the code and connects, locally or through the relay.
4. Each device proves that it knows the secret, without sending it. The proof is bound to this connection.
5. Both screens show a six-digit number, which the two people compare. The check is mandatory when joining through the relay,
   because a code sent by message can be intercepted.
6. The administrator approves. The new member chooses a master password for this group on the new device, which will protect the keys stored there.
7. The administering device signs the new member list and sends the group key, the member list, and
   the keys and entries of the vaults shared with this member. Personal vaults of other members are not sent.

If the numbers differ, or the new device shows none, the administrator rejects the request and creates a new code.

## 4. Further device of a member

![Sequence for adding a further device from a member's existing device](../diagrams/vault-further-device.png)

*Figure 4. A member adds further devices without the administrator.*

The process is that of section 3, with the member's existing device in place of the administering device. That device signs the
new one as belonging to the same member. The signed addition spreads in normal sync, so the other devices accept the new
device without another code. The master password of the group is chosen again on the new device. It can be the same as on the first one
or different, because it never leaves a device.

## 5. Connection and sync

![Sequence for connecting two devices and exchanging missing records](../diagrams/vault-sync.png)

*Figure 5. The member list is exchanged before any vault record, so that a known removal takes effect first.*

1. The devices connect over the local network, directly over the internet or through the relay.
2. Each proves its device key and the group key.
3. They exchange the signed member list. If one of them has been removed, the other closes the session.
4. They compare clocks and warn the user if the difference is more than 2 minutes.
5. Each states the last record it holds from every author, and each sends what the other lacks. This includes records written on third devices.

## 6. Changing an entry

![Sequence for changing a password on a phone and receiving it on a tablet through a PC](../diagrams/vault-change-entry.png)

*Figure 6. The phone and the tablet do not need to be online at the same time.*

An edit creates a new record and leaves the earlier one unchanged. The record has a timestamp and names the version it replaces. It is encrypted,
signed by the device that made it, and passed on by any device that holds it. Creating and deleting an entry work in the same way.

## 7. Competing edits

![Decision flow for two versions of the same entry](../diagrams/vault-conflict.png)

*Figure 7. Timestamps decide only between edits made independently of each other.*

If two people change the same password without having seen each other's edit, the later timestamp becomes current. The other value is
kept and flagged, so a wrong clock cannot erase it.

## 8. Removing a member or a device

![Sequence for removing a member and replacing the keys](../diagrams/vault-remove-member.png)

*Figure 8. Removal takes effect on each device when that device learns of it.*

1. The administering device signs the removal and creates a new group key and new keys for the vaults the member shared.
2. It sends the new keys to the remaining devices, encrypted separately for each one.
3. Devices that have learned of the removal refuse the removed devices and write only under the new keys.
4. The app lists the entries the member could read. Those passwords must be changed on the websites concerned, because entries
   already received remain readable to the removed member.

When a removed device next connects and learns of its removal, its app deletes the data of this group. This depends on an unmodified app, so
a copy could survive (GAP-51).

A device that has not synced since the removal still accepts the removed devices. Removing a single lost or stolen device follows the same steps.

## 9. Loss of the administering device

![Sequence for appointing a replacement administering device from the recovery kit](../diagrams/vault-lost-admin.png)

*Figure 9. The recovery kit restores administration and allows the lost device to be removed.*

1. On another device, the user enters the recovery kit and chooses a master password for the group.
2. The device fetches the latest member list from a remaining device, or opens the backup file with the kit.
3. The user checks the list and removes the lost device and any device they do not recognise.
4. The device creates a new group signing key pair, a new recovery key, a new group key and new vault keys. It signs the change with the recovery key from the kit.
5. The remaining devices accept the change and refuse the lost device. The app prints a new kit, and the old one no longer works.

**Why the lost device cannot compete.** It still holds the old group signing key, and somebody who unlocks it could sign changes. Every
member list therefore carries a recovery number, which only the recovery key can raise. A device always prefers the list with the higher
recovery number. It ignores later changes signed with the old group signing key, including devices admitted by them. A device that has not yet
received the recovery change still accepts the lost device, as with any removal. The external review must examine this rule (VD-41).

**Handing over management while the device is still available.** The administering device signs the new one's group signing key. The recovery
kit stays valid and must be handed over with the role. The new administrator can replace it by entering the old one.

## 10. Several groups in one app

Each group is separate: its own people, administering device, keys, recovery kit and backup file. Each group also has its
own master password on each device (VD-35).

**Adding a second group.** The user chooses Add Group.

- *New group.* The app follows section 2: name, master password for the new group, keys. The device becomes the
  administering device of the new group. A second recovery kit is printed, labelled with the group's name.
- *Join a group.* The app follows section 3 with a code from the other group, including a master password for it. The device creates new key pairs for this group, so its
  members cannot see that the device also belongs to another one.

**Using both.** The list shows all passwords together, or those of one group or vault, and each entry names its group. A new entry is saved
in the vault shown in the form, together with the people who can see it. Each group syncs on its own.

**Opening and locking.** On the lock screen the user chooses a group and enters its master password, or opens every group for which Face ID,
Touch ID or Windows Hello is switched on. A group that stays closed appears by name only: its entries are not listed or searched, and it
continues to sync. It can be opened later from the list. The lock button closes all groups, and one group can also be closed by itself.

**Using an entry in another group.** Within a group, an entry can be moved to another vault. To another group it can only be copied. Both groups must be open. The app
names the people who will be able to read the copy and asks for confirmation. The original stays, and the two are not linked afterwards.

**Leaving a group.** The app deletes that group's data from the device and keeps the other groups. The administering device must first
hand over the management of the group. If the member is removed by the administrator, the app does the same and says which group was removed.

## Rendering the diagrams

The Mermaid sources (`.mmd`) and PNG files are in [`doc/diagrams`](../diagrams). After editing a source, render it from that directory with
Mermaid CLI (12.2.0 was used):

```sh
mmdc -c mermaid-config.json -b white -s 2 -i vault-sync.mmd -o vault-sync.png
```
