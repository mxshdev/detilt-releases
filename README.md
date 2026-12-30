<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="">

# Detilt

### Computer on tilt? Back to normal.

Cleans, tunes and speeds up your computer with one button.<br>
Shows what it will do and why that is safe, and tells you beforehand what can be taken back.

[**Download for Mac**](https://github.com/mxshdev/detilt-releases/releases/latest) &nbsp;·&nbsp; [**Download for Windows**](https://github.com/mxshdev/detilt-releases/releases/latest) &nbsp;·&nbsp; [**Download for Linux**](https://github.com/mxshdev/detilt-releases/releases/latest)

Free · no account · 5 to 7 MB to download

**English** · [Русский](README.ru.md)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/home-dark-en.png">
  <img src="assets/home-light-en.png" alt="The home page of Detilt: 27 GB can be freed, one button to do it, and the state of the computer below">
</picture>

## Why people keep it

| | |
|---|---|
| **One button** | *Optimize* finds what is worth doing, ticks only what is safe, and does it. You see the list before anything happens. |
| **It explains itself** | Beside everything it finds: whose it is, what happens if it goes, and whether it comes back by itself. |
| **You can change your mind** | Files and what programs left behind are held for 7 days. Settings go back to exactly what they were. What cannot be undone is marked before you press. |
| **No scare tactics** | No health score, no red alarms, no price beside a problem. If there is nothing to do, it says so. |
| **It keeps to itself** | No account and no ads. Counts of what was cleaned go out only if you allow it. |

## What it does

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/clean-dark-en.png">
  <img src="assets/clean-light-en.png" alt="The cleaning page: caches by program, with the size of each and what happens when it goes">
</picture>

- **Clean up.** Caches of browsers and programs, old logs, forgotten installers. Your documents are never ticked for you.
- **Programs.** Remove a program together with what it left behind, update the others, decide what starts with the computer.
- **Files.** A map of the disk, large and old files, identical files and similar photos.
- **Speed and memory.** See which programs are heavy and end the ones that were left running.
- **Internet.** Measure the speed, find out whether it is the Wi-Fi, the provider or the site, choose the fastest DNS, block ads and fraud.
- **Games.** Graphics settings and game profiles; on Windows also FPS measurements and driver settings.
- **Tweaks.** Useful switches the system hides, each with a way back.

What is on a page depends on the system: Detilt shows only what works on yours.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/programs-dark-en.png">
  <img src="assets/programs-light-en.png" alt="The programs page: what is installed, how much room each takes, and what has a newer version">
</picture>

### For developers

Build folders, package caches, Docker, Xcode simulators and forgotten git worktrees are known by name, and projects you worked on recently are left alone. Everything is also a command, with JSON and an MCP server for AI agents. Agents get the same safety rules as you do.

```text
detilt clean --plan    # show, change nothing
detilt undo            # take the last one back
```

## Free and Plus

What you do by hand is free. Plus is for what happens by itself.

| | Free | Plus |
|---|:---:|:---:|
| Finding, explanations, cleaning with one button | ✓ | ✓ |
| Undo and every protection | ✓ | ✓ |
| Removing programs, disk map, internet check | ✓ | ✓ |
| Terminal, JSON, MCP | ✓ | ✓ |
| A reminder on schedule | ✓ | ✓ |
| Cleaning on schedule by itself | | ✓ |
| Your own project folders | 3 | any number |

**Plus is not on sale yet.** You can try it for 14 days in the program: no card, no account, and nothing you set up is lost afterwards.

## Install

Take the file for your system from the [latest version](https://github.com/mxshdev/detilt-releases/releases/latest).

| System | Needs | File | How |
|---|---|---|---|
| **Mac** | macOS 14 or newer, Apple chip | `…-arm64.dmg` | open it, drag Detilt into Applications |
| **Windows** | 10 or 11, x64 | `…-windows-x86_64.zip` | unpack into any folder, open `detilt.exe` |
| **Steam Deck, any Linux** | x86_64 | `…-linux-x86_64.tar.gz` and `install.sh` | `sh install.sh detilt-….tar.gz`, no password needed |
| **Debian, Ubuntu** | x86_64 | `….deb` | open it or use `apt` |
| **Fedora, openSUSE** | x86_64 | `….rpm` | open it or use `dnf`, `zypper` |
| **Arch** | x86_64 | `….pkg.tar.zst` | `pacman -U` |

There are also portable archives, which run from a folder or a USB drive.

> [!NOTE]
> **The system will ask once.** Detilt has no paid certificates from Apple and Microsoft yet, so the first start is stopped.
>
> - **Mac:** System Settings → Privacy & Security → *Open Anyway*
> - **Windows:** *More info* → *Run anyway*
>
> Download it from this page only. `SHA256SUMS` beside the files lets you check what you got.

On Mac and Windows new versions install with a button in the window. On Linux you take them from here.

## Questions

<details>
<summary><b>Will it delete something I need?</b></summary><br>

It only ticks what programs make again by themselves. Your own files are shown and never chosen for you. If Detilt cannot tell what something is, it leaves it. Your files and what removed programs left behind are held for 7 days before they are gone for good.

</details>

<details>
<summary><b>Can everything be undone?</b></summary><br>

No, and it says so beforehand. Files and settings can be put back. Caches go at once, because programs make them again. Some things are done by other programs with commands of their own, such as Docker clearing its images: those are marked as final before you press.

</details>

<details>
<summary><b>What leaves my computer?</b></summary><br>

By itself Detilt only asks this page whether there is a newer version. That can be switched off. Anonymous counts of what was cleaned are sent only if you allow it, and the program shows exactly what they contain. The speed test and the site lists use the network when you press their buttons.

</details>

<details>
<summary><b>Is it open source?</b></summary><br>

No. This repository holds the built program and its version history, not the source. Free of charge for your own computers; the terms are in [LICENSE](LICENSE).

</details>

<details>
<summary><b>I used Desilt or Framelift</b></summary><br>

Detilt is both of them in one program.

</details>

<details>
<summary><b>How do I remove it?</b></summary><br>

First choose *Settings → Put everything back* if you want the system as it was: the record of what was changed lives in the program. Then remove it like any other program.

</details>

## Help and news

- **Something is wrong, or something is missing:** *Settings → Report a problem* in the program writes the text for you, without names or paths.
- **What is new:** [CHANGELOG](CHANGELOG.md), or the same list inside the program.

<div align="center"><br>

[**Download Detilt**](https://github.com/mxshdev/detilt-releases/releases/latest)

<sub>All rights reserved · <a href="LICENSE">Terms of use</a> · <a href="THIRD-PARTY.txt">Third-party parts</a></sub>

</div>
