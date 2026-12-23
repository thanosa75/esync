# Family vault: process walkthrough

| | |
|---|---|
| Status | **Draft for owner review.** This describes the proposed design. None of it is implemented. |
| Version | 0.7, 2026-12-23 |
| Audience | Project owner |
| Companions | [README.md](README.md) · [REQUIREMENTS.md](REQUIREMENTS.md) · [GAPS.md](GAPS.md) · [DECISIONS.md](DECISIONS.md) |

A family device joins once, by a single-use code from a device that is already enrolled. From then on it syncs with any
other family device it can reach, and no device holds a master copy. One administering device adds and removes people.

| Process | Section |
|---|---|
| Keys and what each one protects | [1](#1-keys) |
| New family | [2](#2-new-family) |
| New member | [3](#3-new-member) |
| Further device of a member | [4](#4-further-device-of-a-member) |
| Connection and sync | [5](#5-connection-and-sync) |
| Changing an entry | [6](#6-changing-an-entry) |
| Competing edits | [7](#7-competing-edits) |
| Removing a member or a device | [8](#8-removing-a-member-or-a-device) |
| Loss of the administering device | [9](#9-loss-of-the-administering-device) |

The components are shown in [README.md, section 4](README.md#4-goal-2-the-vault), and the network paths in
[Connections between different networks](README.md#connections-between-different-networks).

## 1. Keys

![Device keys, shared keys and the family signing key, with the use of each](../diagrams/vault-keys.png)

*Figure 1. A session needs both the device's own key and the family key. An entry key is derived from both the vault key and the family key.*

- **Device key pairs.** Each device creates its own. The private halves never leave the device.
- **Family key.** One random 256-bit secret held by every family device. It is a shared secret and has no public half.
- **Vault key.** One for each vault, held only by the devices of that vault's members.
- **Family signing key pair.** It authorises adding and removing people. The private half exists only on the administering device and
  in the recovery kit. Every device knows the public half.

## 2. New family

![Sequence for creating a family on the first device](../diagrams/vault-new-family.png)

*Figure 2. The first device creates all family secrets and becomes the administering device.*

1. The administrator chooses a master password on the first device.
2. The app creates the device's key pairs, the family key, the family signing key pair and a key for each vault.
3. The secrets are encrypted under the master password. The identity key goes into the operating system's key store, so the
   device can sync while the vault is locked.
4. The app prints the recovery kit. Whoever holds the kit can take over administration, so it must be stored securely.

## 3. New member

![Sequence for adding a new member, including the six-digit check](../diagrams/vault-new-member.png)

*Figure 3. The code opens the connection. Approval on the administering device completes the joining.*

1. The administering device creates a single-use 128-bit secret and shows it, with its network addresses, as a QR code and as text. The text
   has 47 characters for one IPv4 address and more for several.
2. Both devices derive a temporary relay address from the secret. The relay admits that address until the code expires.
3. The new device creates its own key pairs, reads the code and connects, locally or through the relay.
4. Each device proves that it knows the secret, without sending it. The proof is bound to this connection.
5. Both screens show a six-digit number, which the two people compare. The check is mandatory when joining through the relay,
   because a code sent by message can be intercepted.
6. The administrator approves. The administering device signs the new member list and sends the family key, the member list, and
   the keys and entries of the vaults shared with this member. Personal vaults of other members are not sent.

If the numbers differ, or the new device shows none, the administrator rejects the request and creates a new code.

## 4. Further device of a member

![Sequence for adding a further device from a member's existing device](../diagrams/vault-further-device.png)

*Figure 4. A member adds further devices without the administrator.*

The process is that of section 3, with the member's existing device in place of the administering device. That device signs the
new one as belonging to the same member. The signed addition spreads in normal sync, so the other devices accept the new
device without another code.

## 5. Connection and sync

![Sequence for connecting two devices and exchanging missing records](../diagrams/vault-sync.png)

*Figure 5. The member list is exchanged before any vault record, so that a known removal takes effect first.*

1. The devices connect over the local network, directly over the internet or through the relay.
2. Each proves its device key and the family key.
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

1. The administering device signs the removal and creates a new family key and new keys for the vaults the member shared.
2. It sends the new keys to the remaining devices, encrypted separately for each one.
3. Devices that have learned of the removal refuse the removed devices and write only under the new keys.
4. The app lists the entries the member could read. Those passwords must be changed on the websites concerned, because entries
   already received remain readable to the removed member.

A device that has not synced since the removal still accepts the removed devices. Removing a single lost or stolen device follows the same steps.

## 9. Loss of the administering device

![Sequence for appointing a replacement administering device from the recovery kit](../diagrams/vault-lost-admin.png)

*Figure 9. The recovery kit restores administration and allows the lost device to be removed.*

The lost device still holds the private family signing key, protected by the master password. A person who unlocks it could sign changes that
compete with those of the replacement. The rule that makes the recovery kit prevail is not yet designed (GAP-41).

## Rendering the diagrams

The Mermaid sources (`.mmd`) and PNG files are in [`doc/diagrams`](../diagrams). After editing a source, render it from that directory with
Mermaid CLI (12.2.0 was used):

```sh
mmdc -c mermaid-config.json -b white -s 2 -i vault-sync.mmd -o vault-sync.png
```
