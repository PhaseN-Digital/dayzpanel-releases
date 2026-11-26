# DayZ Panel for Windows: downloads

Installers for **DayZ Panel**, a desktop app for running and managing DayZ servers on your own Windows PC.

**[Download the latest version](https://github.com/PhaseN-Digital/dayzpanel-releases/releases/latest)**: get `DayZPanel-<version>-x64.msi` from the release's Assets.

## Install

1. Run the `.msi` (it needs administrator rights). It installs:
   - the **DayZ Panel** Windows service, which runs the panel and your game servers;
   - Windows Firewall rules for UDP 2302-2351 and 27016-27020;
   - **DayZ Panel** in the Start menu and on the desktop.
2. Open **DayZ Panel** from the Start menu.

You need **Steam**, signed in with an account that owns DayZ. Then install **DayZ Server** from Steam's Library → Tools. The panel uses your own Steam client: mods come from your Workshop subscriptions, the same ones the DayZ Launcher uses.

## Updating

The app checks for new versions and offers to install them. You can also run a newer `.msi` over the installed one: your servers and settings are kept.

## Checking a download

Each release has a `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\DayZPanel-<version>-x64.msi -Algorithm SHA256
```

The hash should match the line for that file.

The installer and app are unsigned, so Windows SmartScreen warns the first time ("More info → Run anyway").
