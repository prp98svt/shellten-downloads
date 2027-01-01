# ShellTen - installation and everyday use

This guide describes ShellTen 1.6.1. Check the release notes for known limitations and the [freeware license](LICENSE.md) before installing.

## Requirements

Windows 11 x64, build family 26200, servicing revision 9974 or later, interactive local desktop. Windows must pass the actual compatibility checks. This is a narrow eligibility rule, not a guarantee for all Windows 11 updates, devices or display configurations. Other build families, ARM64 and remote desktop are not advertised as supported. Optional Explorer enhancements require separately recognized Windows system images.

Do not run competing taskbar or shell replacement products at the same time. Leave Windows security features enabled.

Turn off **Automatically hide the taskbar** under **Settings > Personalization > Taskbar > Taskbar behaviors** in Windows. ShellTen cannot start while that option is on.

## Installation and updates

1. Obtain the official ShellTen Setup EXE and its SHA-256 checksum from the [official releases page](https://github.com/prp98svt/shellten-downloads/releases). Check the release notes and publisher/signature information.
2. Run Setup normally, without elevated privileges. Choose whether ShellTen should start at Windows sign-in, create a desktop shortcut, and launch after installation. The self-contained application includes its runtime and does not require developer tools.
3. Start ShellTen from the Start menu. Initial background checks verify the installed files and actual desktop state. If they cannot be confirmed, ShellTen will not start its replacement desktop. No first-use manual test checklist.
4. Right-click an empty area of the taskbar to open Settings or Exit ShellTen. The About page contains build information, update information and a privacy-limited public support summary.
5. To check for a newer release, open **Settings > About > Check for updates**. You can turn off automatic daily checks there. Review the version and release notes, choose **Download and install** and confirm. ShellTen restores the original desktop before starting Setup. For a manual update, exit ShellTen and run the newer Setup. Setup is designed to preserve your settings and pins.

### If Setup reports a loaded Explorer module

Save your work, finish file operations and close Setup. Sign out of Windows and sign back in. Run Setup again before opening ShellTen. If you cancelled and want to continue using the installed version, close Setup, open ShellTen manually and confirm resumption if prompted. Leave installed DLLs in place.

## Start and the notification area

Open **All apps** to browse program folders. Select a folder to expand or collapse it. The arrow keys navigate the list. You can search for applications inside closed folders. If an app has several launch variants, right-click its name to see the other choices.

Select the arrow near the clock to see hidden notification icons. To check startup or tray behavior, open **Settings > About > View startup diagnostics**. The live tray counters show whether icon routing returned on its own or required a correction. If Windows repeatedly takes over the notification area, ShellTen checks whether routing returns on its own before stopping at the correction limit. If ShellTen stops, check that the original taskbars and notification icons have returned before restarting. Keep full diagnostics private.

## Explorer

The classic Ribbon replaces the modern command bar on eligible images; Windows 11 tabs are not retained in the classic layout. Classic menus, drive grouping and available Control Panel folders are optional. If a Windows update changes the underlying image, an option may become unavailable while its preference is retained.

When classic context menus are enabled, ShellTen checks for new File Explorer processes in the background. If a new window initially shows the Windows 11 menu, close the menu and try again once Explorer has loaded. The startup diagnostics report the number of confirmed Explorer processes. They cannot confirm which menu you saw.

Dark Explorer dialogs is an explicit temporary beta. It requires Windows dark app mode and no high contrast. Exit ShellTen, restore optional native Explorer features to defaults, open a supported file Properties dialog, and use Start > ShellTen > Beta > Dark Explorer dialogs (Beta). The beta affects supported content in that dialog for up to three minutes; not all native controls are recolored. No persistent or global dark theme is promised. Bottom Details pane is not included.

## Restore Windows and uninstall

Choose Exit ShellTen for normal taskbar restoration. If necessary, use the installed **Emergency restore Windows taskbars** shortcut. Separate Start menu shortcuts restore the Windows 11 Explorer layout and default drive/folder features. If restoration is incomplete, save work and sign out and sign back in.

Uninstall via Windows Settings > Apps > Installed apps > ShellTen. If native adapters remain loaded, follow the maintenance message before retrying. Normal preferences and pins may remain for a future reinstall.

## Reporting a problem

In Settings > About, select **Copy public support summary**. Include the affected feature, what you expected, what happened, and steps to reproduce it. Check screenshots and logs for private information before sharing them. Do not post raw registry exports, machine identifiers, document names, account details or full diagnostic logs in public. For suspected security problems, follow [Security reporting](SECURITY.md) rather than posting a public issue.
