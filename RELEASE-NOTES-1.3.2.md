# ShellTen 1.3.2

First public-release candidate. The installer has been built but is not yet publicly released.

## Edition

The initial edition is planned to be free for personal and business use, with no account, subscription, advertising or mandatory payment. ShellTen is proprietary software. Original third-party rights and notices remain unaffected. The final license terms will accompany the release.

## Features

Windows 10-inspired taskbar and Start menu, local search, grouped applications, live previews, customizable appearance, notification area and audio controls. Optional classic File Explorer context menus, Ribbon, drive grouping and available system folders require compatible Windows images.

## Compatibility and known limitations

- Windows 11 x64, build family 26200, revision 9974 or later, interactive local desktop. Actual compatibility checks must pass.
- Dark Explorer dialogs is an opt-in, temporary beta, limited to supported dialog content in Windows dark app mode. It is not a persistent theme. Full visual acceptance remains outstanding.
- Bottom Details pane is not included. Independent classic address/search and native work-area resizing/auto-hide are not advertised as complete.
- Do not run competing shell replacements concurrently.
- The installed application performs local compatibility and recovery checks. It requires no development tools.
- Automated checks passed, but are not proof of compatibility with all systems. The earlier 1.3.1 build was confirmed in ordinary installed use. Version 1.3.2 corrects the download and support links; its own installed-use confirmation remains pending.

## Installer identity

| Item | Value |
| --- | --- |
| File | ShellTen-Setup-1.3.2-x64.exe |
| SHA-256 | `77284108E5D608B962A1B06D45195D3042321BAF498B623236C5BAF69F8C703F` |
| Authenticode | Not signed |
| Automated policy checks | 28/28 passed |
| Compiled payload files checked before packaging | 495 |

The installer does not have a trusted code signature. Windows security settings may warn about or prevent its execution. The checksum verifies the file bytes but does not establish a trusted publisher. Do not disable Windows security protections.

See [installation and recovery](USER-GUIDE.md), [privacy and support](PRIVACY.md) and [security reporting](SECURITY.md).
