---
title: "Getting Started"
description: "Install Shen, add a Leviathan host, and start your first stream."
---

## Prerequisites

- A machine running [Leviathan](https://leviathan.theaethersea.com/docs/getting-started) (the host PC).
- Network connectivity between the host and this client.
- The **username and password** the Leviathan operator configured via `leviathan set-credentials`.

## Installation

### Windows

Download the latest `Shen-Setup-<version>.exe` from the [GitHub Releases](https://github.com/aethersea/aethersea/releases) page and run the NSIS installer. The installer allows per-user or per-machine install and lets you choose the install directory.

### macOS

Download the latest `Shen-<version>-arm64.dmg` (Apple Silicon) or `Shen-<version>-x64.dmg` (Intel) from the [GitHub Releases](https://github.com/aethersea/aethersea/releases) page. Open the DMG and drag **Shen** to your Applications folder.

On first launch, macOS will prompt for several permissions depending on what you use:

- **Input Monitoring** — for gamepad (SDL3)
- **Accessibility** — required by immersive mode; Shen proactively prompts at startup if any saved server has `immersive_mode = true`
- **Local Network** — required to reach the Leviathan host

### Linux

Linux builds are produced as an **AppImage** and are currently experimental. Download `Shen-<version>-x86_64.AppImage`, `chmod +x` it, and run. On distributions without a system `libfuse2`, run the AppImage with `--appimage-extract-and-run`.

For Debian or Ubuntu, download `shen_<version>_amd64.deb` and install it with `sudo apt install ./shen_<version>_amd64.deb`. Using `apt` (rather than `dpkg -i`) lets it resolve runtime dependencies automatically.

## Find a host

**Local** lists your saved computers. Mark a computer with a star to include it in **Favorites**. Removing the star keeps the saved computer.

Connect to the same local network as Leviathan. Open **Neighbor** on desktop or **Neighbors** on supported Android builds. On Android, grant Local Network access if requested. Use the refresh button to send another query. Leaving the section stops the search.

- Check the name, address, and port, then choose **Add**. A computer can appear once per network interface. An address and port already in your list cannot be added twice. A link-local address alone cannot be saved.
- If a paired computer moved, choose **Update address** when offered. Shen checks the saved certificate against the new endpoint before saving. If the identity differs or the computer cannot be reached, the old address stays in place.
- If the section is unavailable or the network blocks discovery, enter the IP address or hostname and gRPC port manually. The default port is `21218`. See [Leviathan networking](https://leviathan.theaethersea.com/docs/networking#service-discovery) for troubleshooting.

## Pairing

Pairing is a one-time step that establishes a trusted relationship between Shen and a Leviathan server. It is **username/password-based**, not PIN-based: the server operator sets long-lived credentials on Leviathan (`leviathan set-credentials`) and shares them with you out-of-band.

1. Add the host using either method above and select it.
2. Confirm the address and port with the operator over a trusted channel. A discovery announcement does not prove who sent it. If Shen reports an identity change, stop and check the TLS certificate fingerprint with the operator before proceeding.
3. Enter the username and password the operator gave you.
4. Shen verifies the host using its TLS certificate and saves the fingerprint. Leviathan remembers the client identity so you can reconnect without entering the password again.
5. Select the paired host on the home screen to start streaming.

On desktop, **Remove** deletes the saved entry locally. To revoke access, remove the client from the paired devices on the Leviathan host.

## Credentials Storage

On desktop, Shen keeps the device certificate and private key in the **OS keyring** (Credential Manager on Windows, Keychain on macOS, Secret Service on Linux). The saved host list in `servers.json` includes each paired host's public certificate fingerprint.

## First Connection Checklist

- [ ] Leviathan is running on the host machine (default port `21218/TCP`).
- [ ] The host firewall permits inbound `21218/TCP` and the WebRTC UDP range Leviathan advertises (ephemeral `49152–65535` in `lan` mode, or the fixed port you set in `manual` mode).
- [ ] You know the host address (IP, hostname, or VPN address) and the operator's username/password.

If the host sits behind NAT and you are connecting across the internet, see [Networking](https://leviathan.theaethersea.com/docs/networking) on the Leviathan side for how to set up `manual` network mode and which ports to forward.

## Server Card Badges

A server card carries a badge when something would stop a session before it starts, and Shen refuses to launch that host until it is resolved:

- **Update required** — the host only accepts Shen builds newer than yours. Update Shen.
- **Permission needed** — a macOS host is missing **Screen Recording** and/or **Accessibility**. Hover the badge to see which. Fix it on the *host* machine under System Settings → Privacy & Security; Leviathan relaunches itself to pick up a Screen Recording grant when it runs as a service, and the badge clears on its own within about a second of the grant landing — no refresh needed.

Hosts running Windows or Linux never show the permission badge; neither does a host running a Leviathan too old to report its permission state.
