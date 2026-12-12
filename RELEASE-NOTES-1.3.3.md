# ShellTen 1.3.3

Initial public release candidate with integrated updates.

## Features

- Windows 10-inspired taskbar and Start menu, search, pins, running-window groups, live previews, system tray and audio controls.
- Optional classic File Explorer context menus, Ribbon, drive grouping and available classic system folders on compatible Windows images.
- Integrated **Settings > About > Check for updates**, automatic daily checks (disable in About), a notification for new versions, release notes and consent-based verified downloads.
- Dark Explorer dialogs (Beta) is an optional temporary preview for supported dialog content in Windows dark app mode. Full visual acceptance is outstanding.
- Bottom Details pane is deferred to 1.4.0. Independent classic address/search and native work-area resizing/auto-hide are not advertised as complete.

## Updates and installation

Download and install through the official ShellTen release channel. Setup runs as an ordinary per-user installer. ShellTen uses the existing local desktop restoration and compatibility checks before opening Setup. Updates are never installed silently. The integrated updater accepts stable, newer releases with the exact EXE and SHA-256 sidecar and verifies the GitHub asset digest. The first complete real-world update from this version to a newer public release remains to be demonstrated.

## Compatibility

Windows 11 x64 build family 26200, servicing revision 9974 or later, local interactive desktop, subject to actual compatibility checks. Other architectures, remote desktop and arbitrary future Windows updates are not guaranteed. Avoid competing shell replacements.

## Installer

| Item | Value |
| --- | --- |
| File | ShellTen-Setup-1.3.3-x64.exe |
| SHA-256 | `279DF65C5AA5669CFA3B8E92A8B0CC2CB728D6F27F10218053FEB2D500D5B948` |
| Authenticode | Not signed |
| Automated policy checks | 29/29 passed |
| Original compiled payload members verified | 495 |

Windows may display a SmartScreen reputation warning or block unsigned software. Do not disable Windows security protections. A SHA-256 checksum verifies bytes, not publisher identity or the absence of malware.

The earlier 1.3.1 version was confirmed in ordinary installed use. Actual installed operation of 1.3.3 has not yet been confirmed. The initial proprietary freeware edition is planned for free personal and business use; project contact: [prp98svt@gmail.com](mailto:prp98svt@gmail.com), Switzerland. See the [proposed freeware terms](LICENSE-DRAFT.md). Final legal identification and terms remain subject to review. See [installation and recovery](USER-GUIDE.md), [privacy](PRIVACY.md) and [security reporting](SECURITY.md).
