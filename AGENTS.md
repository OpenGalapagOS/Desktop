# AGENTS.md

Guidance for working in this repository.

## Rules

The rules are those of DSX: read
[`AGENTS.md` on the `develop` branch of `thisisthepy/desktop-subsystem-for-everything`](https://github.com/thisisthepy/desktop-subsystem-for-everything/blob/develop/AGENTS.md)
first, all of it. This file has only what is different here.

Every part of GalapagOS keeps these as well:

- **Nothing of Apple's is in it:** no SDK, no file of macOS or iOS, no font, no SF Symbols. What Apple
  publishes as source is fetched at a pinned version and patched, and is not in the repository.
- **A licence is checked file by file before code is taken over.** It has to fit beside Apache-2.0. Code
  that names no licence is not taken, and neither is Darling's code under the GPL-3.0.
- **It runs inside the guest.** What reaches the computer outside is DSX's work.
- **An app built for macOS or iOS runs unchanged**, so names, symbols and class layouts are the same as
  Apple's, and not only the calls.
- **Nothing is made up.** A function that is not written yet says so, and gives no false answer.

GalapagOS's plan, and the repository that puts the parts together, are not public yet. When a change needs
a decision from there, say so in the pull request.

## Branches

`main` and `develop`, and no others that stay. Work happens on `develop`, and `main` gets it through a
pull request.

## What to know before a change

- **Done means:** each desktop shows its launcher and opens apps from it, and its programs use no name of
  the window server or the kernel outside the three contracts.
- **Three contracts, nothing else.** A program here that needs a function outside them gets it by a change
  to the contract: ask first.
- **No name, icon or arrangement of Apple's desktops.** Do not call a program here Finder, Dock or
  Launchpad.
- **helloSystem is GPL-2.0 in part, and ravynOS's programs name no licence.** Do not copy from either.
- **A program that is not part of the desktop** does not go here.
- **Versions are decided in one place for all parts**, the repository that puts them together. Ask in the
  pull request before taking another version of a source.
- **Fetched sources and build outputs stay out of git**, in `.scratch/` and `build/`.
- **What belongs here and what does not** is in the README, under "Where it ends". Ask
  before a change that moves that line, because another repository changes with it.
