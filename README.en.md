# ArchLatam Support

[Español](README.md) · **English** · [Português (BR)](README.pt-BR.md)

This is where problems with **Core Linux** (the Arch-based ISO from the ArchLatam community) are reported, and where the rules for getting along and asking for help in the project are explained.

## Where to get help

| I need to… | Go to… |
| --- | --- |
| Install, write the USB drive, try it in a virtual machine | [The wiki](https://archlatam.github.io/wiki/en/) |
| Report a bug in the ISO, the installer or the welcome app | [Open an issue](https://github.com/archlatam/support/issues/new/choose) |
| Ask a general question or talk to the community | [Discord](https://discord.gg/4r8AmxSB2B) |
| Download the ISO | [archlatam.github.io](https://archlatam.github.io/) |

## Before opening an issue

1. Search the [wiki](https://archlatam.github.io/wiki/en/) and the [existing issues](https://github.com/archlatam/support/issues?q=is%3Aissue): it may already be solved.
2. Check that you downloaded the ISO correctly (`sha256sum -c Core-YYYY.MM.DD-x86_64.iso.sha256` must show `OK`).
3. Use the latest published Core version.

## How to report a problem

A good report gets solved faster. Include:

- **ISO version** (for example `Core-2026.11.27`).
- **Whether it is a Live session or an installed system**, and which bootloader (GRUB or Limine) and desktop (KDE Plasma or GNOME) you use.
- **What you tried to do and what error you saw.** Paste the error as text; a screenshot helps but does not replace it.
- **Your hardware** if the problem looks driver-related (GPU, Wi‑Fi), for example the output of `lspci -nn`.
- **System and kernel version**:

```bash
cat /etc/os-release && uname -r
```

If the installer fails, run `calamares` from a terminal and copy the error.

> **Security.** If you find a vulnerability, do not post it in a public issue: let the moderators know by private message on [Discord](https://discord.gg/4r8AmxSB2B).

## Community policy

ArchLatam brings together people from many countries, skill levels and tastes. These rules apply to issues, Discord and any other project space.

### Respect above all

Everyone is treated with respect. Insults, harassment, discrimination, threats and spam are not allowed.

### Languages

You can write in **Spanish, English or Portuguese**. If you don't understand a message, ask for an explanation; do not use it to mock or silence anyone.

### Asking for and giving help

- Nobody was born knowing: beginner questions are welcome.
- People who answer do it voluntarily. Say thanks and tell us if it worked.
- Don't demand answers or repeat the same message in several channels.
- One question, one topic: open one issue per problem.

### Content

- Don't post passwords, keys, tokens or personal data (yours or anyone else's). Review logs before pasting them.
- Advertising, selling and illegal content are not allowed, nor are links to pirated software.
- Respect the licenses of the free software projects we use.

### Moderation

The team may edit or delete messages, close issues, warn and, if needed, remove people who break these rules, explaining the reason whenever possible.

To report behavior, send a private message to the moderators on [Discord](https://discord.gg/4r8AmxSB2B).

## Contributing

Fixes to the wiki and the site are welcome: every [wiki](https://archlatam.github.io/wiki/en/) page has a link to edit it on GitHub.
