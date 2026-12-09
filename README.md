# SysBroom

A small, free junk cleaner for Windows 10 and 11. It clears caches and temporary files, tells you honestly what it deleted, and collects nothing about you. It also shows where your disk space went, and what's inside your PC.

## Download

**[Get it from the Microsoft Store](https://apps.microsoft.com/detail/9N5N2WC3KJQ6)** (recommended): no security warning, and the Store keeps it up to date.

Or go to **[Releases → Latest](https://github.com/hightarun/SysBroom-releases/releases/latest)** and download the installer, `SysBroom-setup.exe`.

- **Windows 10** (version 2004 or later) or **Windows 11**, 64-bit.
- About 53 MB to download. Everything SysBroom needs is included, so there's nothing else to install first.
- **Installs for your user account only.** No administrator rights, no UAC prompt.

**"Windows protected your PC"?** The installer isn't code-signed yet, so Microsoft SmartScreen may warn you the first time. Click **More info → Run anyway**. Only download SysBroom from this page or the Microsoft Store.

## What it cleans

| Windows | Browsers | Apps | Developer caches (off by default) | System |
|---|---|---|---|---|
| Temporary files (older than 24 hours) | Chrome cache | Discord cache | npm cache | Recycle Bin (off by default) |
| Thumbnail cache | Edge cache | VS Code cache | pip cache | |
| Shader cache | Firefox cache | Steam web cache | NuGet download cache | |
| Crash dumps (off by default) | Brave cache | Teams cache | Gradle cache | |
| | Opera and Opera GX cache | | | |
| | Vivaldi cache | | | |
| | Chromium cache | | | |

Only the browsers, apps and developer tools you actually use are listed. The scan looks for each one's data folder, so it finds a browser wherever it's installed.

You see the size of each item before anything is deleted, and you choose what to clean. Only what's harmless is ticked at first: caches and temporary files that rebuild themselves. Emptying the Recycle Bin is the one step that can't be undone, so it starts unticked, and the Clean button says so when you tick it. Developer caches start unticked too, because your next build downloads them again.

**Never touched:** your documents, Desktop, Downloads, pictures, music and videos, and any browser or app cookies, passwords, history, sign-ins, messages, sessions or saved form data. If an app is open, SysBroom cleans what it safely can and tells you what it skipped. It never closes your programs.

## Storage Analyzer

See where your disk space went. Scan a whole disk, or just one folder (quicker); a bar fills in with the biggest folders while it scans. Then:

- **Browse** one folder at a time, biggest first. Click a folder to open it.
- **Large files:** the 100 biggest, grouped by type (videos, photos, music, documents, archives and installers, other).
- **Duplicates:** exact copies of your own files, compared byte for byte, for the file types you tick or all files.
- **Old Windows** leftovers from an upgrade, with a button to Windows' own Storage settings, which removes them safely.
- **App leftovers:** folders that look like they belong to apps you've uninstalled. Strict: when in doubt, it isn't listed.

It only looks. It never deletes, moves or changes anything: every row has **Open location** (or double-click a file) to show it in File Explorer, and what you do with it is up to you. Anything inside Windows or an app's own folders carries a warning. **Scan again** refreshes the results after you've deleted files.

## System

What's in your PC, including things Windows' own screens don't show: each memory stick's size, speed and part number, and free slots; connected monitors with model and year made; each drive's model, connection (NVMe, SATA, USB) and SSD or HDD; the processor's cores, threads and caches; Windows edition and when it was first installed; UEFI, Secure Boot, virtualization and TPM; and on laptops, battery wear. **Copy** puts it all on the clipboard as plain text, for a support request. Temperatures and fan speeds aren't shown: Windows only gives those to admin or driver code.

## What it doesn't do

**Runs on your PC · No account · Nothing in the background · Closing it quits it.**

- **No background process.** No tray icon, service or scheduled task. It runs only while its window is open.
- **No telemetry**, analytics, ads or accounts.
- **One network call** (installer copy only): a check of this page for a newer version, at most once a day, which you can turn off. It only tells you; it never downloads or installs anything by itself. The Microsoft Store copy makes no network requests: the Store updates it.

## Uninstall

**Settings → Apps → Installed apps → SysBroom → Uninstall** (Windows 10: **Settings → Apps → Apps & features**). It removes the program and its one settings file, and leaves nothing behind.

## Reporting a problem

Open an [issue](https://github.com/hightarun/SysBroom-releases/issues) with your Windows version, the SysBroom version (shown on the About page) and what happened.

## Licence

[MIT](LICENSE). This repository holds releases only; the source code is kept separately. The licence doesn't cover the name: forks may not call themselves *SysBroom*.
