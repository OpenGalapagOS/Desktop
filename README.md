# Desktop

**The desktops of GalapagOS.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** · [한국어](docs/locales/README_ko.md)

> Desktop is part of GalapagOS, an independent implementation. It is not affiliated with, endorsed
> by or sponsored by Apple Inc. See [Trademarks](#trademarks).

## What it is

An app of GalapagOS is to open from the computer's own start menu and to show as one of its own windows,
so using apps will take no desktop. This repository is for those who want the whole screen of the guest: the
desktop, the list of apps, the bars and the file manager.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS) is where the parts are put together and the
version of each is pinned.

## Status

Nothing is written yet. It is written last, when apps for macOS and iOS run.

## What it holds

| Part | What it does |
|---|---|
| Three desktops | for macOS, iPadOS and iOS apps. One is chosen at installation, and the others can be added later |
| The launcher | the list of apps, one for each desktop |
| The app bar and the menu bar | the running apps, and the menus of the one in front |
| The file manager | looking at files and moving them |
| The settings | of the desktop and the system |

## What it starts from

| Part | Source |
|---|---|
| All of it | written here. Its sizes, colours and motion are to follow macOS. The logo, fonts, names, icons, wallpaper and arrangement are our own, and those of Apple's desktops are not copied |

## Where it ends

- **It calls three contracts and nothing below them.** Windows: their list, names, icons and order, from the window server. Apps: the installed ones and starting them, from LaunchServices. State: notifications, volume, network and battery, from the system services.
- **So what is below can change** without the desktop changing.
- **It is for the guest alone.** There is no version of it for Linux.

## Contributing

Work happens on the `develop` branch, and `main` gets it through a pull request. Open a pull request
against `develop`, with one logical change per commit and a test for every behaviour change.

## License

[Apache-2.0](LICENSE) for what is written here.

## Trademarks

Apple, iPadOS and macOS are trademarks of Apple Inc., registered in the U.S. and other countries. iOS is a trademark or registered
trademark of Cisco in the U.S. and other countries.
They are used here only to say what Desktop is compatible with.
