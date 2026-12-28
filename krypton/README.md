<img src="press-kit/logos/krypton-app-icon.svg" alt="" width="96" height="96">

# Krypton

Krypton is a planned password vault for a home, an office or any other group. Passwords sync between the members' own devices,
directly or through a relay that carries only encrypted data. The first release is for Mac (Apple Silicon) and Windows. iPhone and iPad follow.

**Status: in design.** The plan is a draft, the screen design is approved, and no application code exists yet. No release date is set.

## Contents

| Folder | Content |
|---|---|
| [doc](doc/README.md) | Plan, requirements, decisions, screens, walkthrough, open gaps, diagrams and user stories |
| [press-kit](press-kit/README.md) | Logos, app icons, colours, rules for using the logo and facts for the press |
| [site](site/index.html) | One-page landing page, not published |

Start with these documents:

- [Plan](doc/README.md): scope, architecture, security design, phases and risks.
- [Walkthrough](doc/WALKTHROUGH.md): what happens when a group is created, a person joins, devices sync and a member leaves.
- [Decisions](doc/DECISIONS.md): what is settled, what is assumed, and the actions for the owner.
- [User stories](doc/stories/README.md): 142 stories for the first release, with their dependencies.

The stories are tracked as [issues](https://github.com/thanosa75/esync/issues) on the [project board](https://github.com/users/thanosa75/projects/1).

## Planned features

- Several separate groups in one app, each with its own members, vaults, master password, recovery kit and backup.
- Full use offline, with sync between devices on the same or on different networks.
- Both values kept when two people change the same password at the same time.
- Time-based one-time codes stored with a password.
- Replacement of the keys when a person is removed, with a list of the passwords that person could read.
- Hybrid post-quantum key exchange (X25519 with ML-KEM-768) and post-quantum signatures (ML-DSA-65).

[REQUIREMENTS.md](doc/REQUIREMENTS.md) has the complete list and the items outside both releases.

## Landing page

The page is static HTML and CSS. It has no build step and no scripts, and it loads nothing from other sites. To view it, run this command in this folder
and open <http://localhost:8000>:

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory site
```

Before the page is published, the name Krypton must be checked for trademarks, app stores and domains ([DECISIONS.md](doc/DECISIONS.md), section 2, action 3).

## Licence

[BSD 3-Clause](LICENSE), the same as esync. The Figtree font in `site/fonts` has its own licence, the [SIL Open Font License 1.1](site/fonts/OFL.txt).
