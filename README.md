# DayZ Panel for Windows: downloads

Installers for **DayZ Panel**, a desktop app for running and managing DayZ servers on your own Windows PC.

**[Download the latest version](https://github.com/PhaseN-Digital/dayzpanel-releases/releases/latest)**: get `DayZPanel-<version>-x64.msi` from the release's Assets.

## Install

1. Run the `.msi` (it needs administrator rights). It installs:
   - the **DayZ Panel** Windows service, which runs the panel and your game servers;
   - Windows Firewall rules for UDP 2302-2351 and 27016-27020;
   - **DayZ Panel** in the Start menu and on the desktop.
2. Open **DayZ Panel** from the Start menu.
3. Follow [Set up after installing](#set-up-after-installing) below: a Steam Web API key, and opening the ports on your router.

You need **Steam**, signed in with an account that owns DayZ. Then install **DayZ Server** from Steam's Library → Tools. The panel uses your own Steam client: mods come from your Workshop subscriptions, the same ones the DayZ Launcher uses.

## Set up after installing

### 1. Steam Web API key (for the Workshop browser and the Launcher)

The panel needs a free Steam Web API key to search the Steam Workshop for mods, show mod dependencies, and list public servers in the Launcher. Adding mods by their Workshop ID works without one.

1. Open **https://steamcommunity.com/dev/apikey** and sign in with your Steam account. Steam only gives keys to accounts that aren't "limited", i.e. accounts that have spent at least $5 on Steam.
2. Under **Domain Name**, enter anything, e.g. `localhost`. Tick the agreement and click **Register**.
3. Copy the **Key** that's shown.
4. In DayZ Panel, open **Settings** (left menu) → **Steam** → **Steam Web API key**, paste the key and save.

Keep the key private. You can get a new one (and cancel the old one) on the same Steam page.

### 2. Open the ports on your router

Players on the internet reach your server through your router, so the router must forward the server's ports to your PC. The installer already opens the ports in **Windows Firewall**; your **router** has to be set up by hand.

**Which ports:** every server uses **UDP** ports:

| | First server | Each further server |
|---|---|---|
| Game ports | 2302-2305 | the next block of 4, 10 apart (2312-2315, 2322-2325, …) |
| Steam query port | 27016 | the next one (27017, 27018, …) |

Each server's page in the panel shows its game and query ports. The simplest setup is to forward the whole ranges once: **UDP 2302-2351** and **UDP 27016-27020** (the panel's defaults, under Settings → Ports). Don't forward the RCon ports (19000 and up): they only need to work on your PC.

**How:**
1. Find your PC's local address: open PowerShell or Command Prompt and run `ipconfig`. Look for **IPv4 Address** under your network adapter, e.g. `192.168.1.8`. The **Default Gateway** shown below it is your router's address, e.g. `192.168.1.254`.
2. Open the router's address in a web browser and sign in. The password is often on a sticker on the router. Some routers are set up in a phone app instead (e.g. Google, eero, TP-Link Deco, Virgin Media).
3. Find the port forwarding settings. They're usually under Advanced, Security, Firewall or NAT, and called **Port Forwarding**, **Virtual Server**, **Port Mapping** or **Applications & Gaming**.
4. Add a rule for **UDP 2302-2351** to your PC's address, and another for **UDP 27016-27020**. Some routers want one port range per rule, others a start and end port. If a router only allows single ports, add each port listed in the table above for your servers.
5. Save, and restart the router if it asks you to.
6. Give your PC a fixed local address so the rules keep working. In the router, look for **DHCP reservation**, **Static lease** or **Address reservation** and reserve your PC's current address.

Search the web for "*your router model* port forwarding" for step-by-step pictures.

**If it still doesn't work:**
- Some internet providers share one public address between customers (**CGNAT**). Port forwarding can't work then: ask your provider for a public IPv4 address. A sign of CGNAT: the router's own "WAN" or "Internet" address starts with `100.64` to `100.127`, or doesn't match your address on a site like whatismyip.com.
- If you have two routers (e.g. your own router behind your provider's), forward the ports on both, or put the provider's one in modem/bridge mode.
- Players on your own network should join with your PC's local address. Many routers don't let devices at home connect to the home's own public address.

## Updating

The app checks for new versions and offers to install them. You can also run a newer `.msi` over the installed one: your servers and settings are kept.

## Checking a download

Each release has a `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\DayZPanel-<version>-x64.msi -Algorithm SHA256
```

The hash should match the line for that file.

The installer and app are unsigned, so Windows SmartScreen warns the first time ("More info → Run anyway").
