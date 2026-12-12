# Privacy and support information

This page describes the reviewed application behavior for the planned initial release. It is not a completed network-traffic or legal compliance audit.

## On your computer

ShellTen installs per Windows user. Settings, pins, optional recent-application history, local troubleshooting records, compatibility stamps and recovery state are stored locally. Recent-application history is optional and disabled by default. Recent-file presentation uses Windows history. File search queries the local Windows Search index. Exported settings profiles may contain local folder paths.

Local installation-identity markers use Windows machine and current user identifiers. They are not needed for public support. Do not share these markers or raw diagnostic logs.

ShellTen does not require an account, payment or online activation service. It can open Windows Settings, selected files, applications and external pages at your request. Windows, external applications and websites have their own privacy practices; this is not a claim that all network traffic is absent.

## Update checks and downloads

Version 1.3.3 and later can contact the public GitHub Releases API at most once every 24 hours automatically, or when you select Check for updates. Automatic checks are enabled by default and can be disabled in About. GitHub receives normal HTTPS request information such as your IP address and a generic ShellTen update user-agent. The update request does not include your Windows machine GUID, user SID, document contents, history, or authentication tokens. Installer downloads occur only on request. The automatic-check preference, last check and notified version are stored locally. Downloaded installers and temporary one-use installation requests are stored in local application data. No separate update service is installed.

## Support

Public GitHub issues and their attachments may be visible to anyone. The public support summary in Settings > About is designed to contain build information, Windows version, high-contrast state and display dimensions rather than names, file paths, window titles, machine identifiers or usage history. Review it before posting.

Avoid sharing sensitive material. For suspected vulnerabilities, see [Security reporting](SECURITY.md). GitHub operates the hosting platform under its own privacy terms. Local application history controls are available; uninstall may retain preferences and pins.

The publisher's final privacy contact and applicable privacy terms will be provided before public release.
