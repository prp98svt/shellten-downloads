# ShellTen

**Windows 10 experience. Windows 11 foundation.**

ShellTen is an independent desktop customization application for Windows 11, designed around the familiar Windows 10 taskbar and Start menu.

## Download

The first public installer, 1.3.3, has been built. See [release notes and installer identity](RELEASE-NOTES-1.3.3.md). Official downloads are provided through the [Releases page](https://github.com/prp98svt/shellten-downloads/releases) once a release is published.

The initial edition is planned as proprietary freeware, free for personal and business use, without an account, advertising or mandatory payment. Future optional paid editions or features are possible. The application source is private; this repository is the official download and support channel.

## Features

- Windows 10-inspired taskbar, Start menu and local application search.
- Separate pins, running application groups and live window previews.
- Customizable colors, appearance, notification area and audio controls.
- Optional classic File Explorer context menus, Ribbon, drive grouping and available classic system folders on compatible Windows images.
- Dark Explorer dialogs (Beta), an optional temporary appearance preview with restricted compatibility.
- Integrated update checks, release notes and checksum-verified downloads with explicit installation approval.

## System requirements

The initial target is Windows 11 x64, build family 26200, revision 9974 or later, in a local interactive Windows session. Local compatibility checks must pass. Eligibility is not a guarantee of compatibility with every Windows update, PC or display configuration. Other build families, ARM64 and remote desktop are not advertised as supported.

Use the ordinary per-user Setup installer. Do not run competing taskbar or shell replacement products concurrently. Windows security features should remain enabled.

## Windows SmartScreen warning during installation

When opening the official ShellTen installer, Windows may display **"Windows protected your PC"** or identify the installer as an unrecognized app. The initial ShellTen release is not digitally signed, so this reputation-based warning can occur even for a legitimate download. It does not, by itself, mean that malware has been detected.

Download ShellTen only from this repository's [official Releases page](https://github.com/prp98svt/shellten-downloads/releases) and compare the installer’s SHA-256 checksum with the value supplied for that release. The checksum verifies file integrity, not publisher identity or absence of malware.

Do not disregard a specific malware detection, a checksum mismatch or a security-policy block. Keep Windows security features enabled. Unsigned updates may also display the reputation warning.

[Microsoft's explanation of SmartScreen reputation](https://learn.microsoft.com/windows/apps/package-and-deploy/smartscreen-reputation).

## Project and contact

ShellTen is an independent software project based in Switzerland. Project contact: [prp98svt@gmail.com](mailto:prp98svt@gmail.com). For ordinary product questions and bug reports, please use GitHub Issues. For private security or privacy matters, use the contact instructions below.

## Documentation and support

- [Installation, settings, updates and recovery](USER-GUIDE.md)
- [Privacy and support information](PRIVACY.md)
- [Proposed freeware terms for the initial release](LICENSE-DRAFT.md)
- [Report ordinary bugs and request features](https://github.com/prp98svt/shellten-downloads/issues)
- [Security reporting](SECURITY.md)

Use **Settings > About > Copy public support summary** for bug reports. Check all information before posting it publicly.

ShellTen is not affiliated with or endorsed by Microsoft. Original third-party license and attribution notices are included with the application. Check the final release's license terms before installing.
