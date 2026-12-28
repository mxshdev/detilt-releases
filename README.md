# Detilt

Компьютер в тильте? Вернём в норму. Detilt чистит, настраивает и ускоряет компьютер: показывает, что сделает и почему это безопасно, и заранее говорит, что потом можно вернуть, а что нет.

Раньше это были две программы, Desilt и Framelift. Теперь одна, для Windows, macOS, Linux и Steam Deck.

[In English](#in-english) · [Скачать](https://github.com/mxshdev/detilt-releases/releases/latest)

![Окно Detilt](window.png)

## Как установить

| Система | Что нужно | Как |
|---|---|---|
| Windows | 10 или 11, x64 | распаковать архив в любую папку, открыть `detilt.exe` |
| macOS | 14 или новее, процессор Apple | открыть `.dmg`, перетащить Detilt в «Программы» |
| Steam Deck, любой Linux | x86_64 | `sh install.sh detilt-….tar.gz`, пароль не нужен |
| Debian, Ubuntu, Fedora, openSUSE, Arch | x86_64 | пакет `.deb`, `.rpm` или `.pkg.tar.zst` |

Программа пока не подписана сертификатами Microsoft и Apple, поэтому при первом запуске система остановит её и спросит:

- **Windows:** «Подробнее» → «Выполнить в любом случае».
- **macOS:** «Системные настройки» → «Конфиденциальность и безопасность» → «Всё равно открыть».

Скачивайте только с этой страницы. На Windows и Mac новые версии ставятся кнопкой в окне, на Linux их скачивают отсюда.

## Что уходит с компьютера

Ничего о вас. Сам Detilt спрашивает только, есть ли здесь новая версия; это выключается в настройках. Проверка скорости и списки сайтов обращаются к сети, когда вы нажали их кнопку.

---

## In English

Computer on tilt? Back to normal. Detilt cleans, tunes and speeds up a computer: it shows what it will do and why that is safe, and says beforehand what can be put back and what cannot.

It used to be two programs, Desilt and Framelift. Now it is one, for Windows, macOS, Linux and Steam Deck.

[Download](https://github.com/mxshdev/detilt-releases/releases/latest)

### Install

| System | Needs | How |
|---|---|---|
| Windows | 10 or 11, x64 | unpack the archive into any folder, open `detilt.exe` |
| macOS | 14 or newer, an Apple processor | open the `.dmg`, drag Detilt into Applications |
| Steam Deck, any Linux | x86_64 | `sh install.sh detilt-….tar.gz`, no password needed |
| Debian, Ubuntu, Fedora, openSUSE, Arch | x86_64 | a `.deb`, `.rpm` or `.pkg.tar.zst` package |

The program is not signed with certificates of Microsoft or Apple yet, so the system stops it once and asks:

- **Windows:** "More info" → "Run anyway".
- **macOS:** System Settings → Privacy & Security → "Open Anyway".

Download it from this page only. On Windows and a Mac newer versions are installed with a button in the window, on Linux they are downloaded from here.

### What leaves the computer

Nothing about you. By itself Detilt only asks whether there is a newer version here; that can be switched off in its settings. The speed test and the lists of sites use the network when you press their button.

---

This repository holds only the built program and the file it learns about updates from. All rights reserved; terms of use are in [LICENSE](LICENSE).
