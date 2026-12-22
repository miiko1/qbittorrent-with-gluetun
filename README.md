# qBittorrent with Gluetun (Docker Compose)

This guide walks you through setting up qBittorrent behind a VPN using Gluetun, based on the Docker Compose stack from [miikonet/qbittorrent-with-gluetun](https://gitea.miikonet.net/miikonet/qbittorrent-with-gluetun/src/branch/main).

---

## Table of Contents

1. [What Is This?](#what-is-this)
2. [Prerequisites](#prerequisites)
3. [Understanding the Components](#understanding-the-components)
4. [Getting the Files](#getting-the-files)
5. [Configuring the .env File](#configuring-the-env-file)
6. [Understanding the Compose File](#understanding-the-compose-file)
7. [Getting Your WireGuard Key](#getting-your-wireguard-key)
8. [Starting the Stack](#starting-the-stack)
9. [Accessing qBittorrent](#accessing-qbittorrent)
10. [Verifying the VPN Connection](#verifying-the-vpn-connection)
11. [Common VPN Providers](#common-vpn-providers)
12. [Troubleshooting](#troubleshooting)
13. [Maintenance](#maintenance)
14. [Security Notes](#security-notes)

---

## What Is This?

This is a Docker Compose stack that runs two containers:

- **Gluetun** — a VPN client that creates a secure tunnel to a VPN server.
- **qBittorrent** — a torrent client whose network traffic is forced through the Gluetun VPN tunnel.

The end result: all of qBittorrent's traffic (downloads, uploads) except for Web UI access goes through the VPN. Your real IP address is never exposed to the torrent swarm.

---

## Prerequisites

Before you begin, make sure you have the following:

### Hardware

- A computer, server, or NAS (Network Attached Storage) that can run Docker.
- At least 512 MB of free RAM for the containers.
- Some disk space for downloads (how much depends on what you are downloading).

### Software

- **Docker** installed and running (version 20.10 or later recommended).
- **Docker Compose** (version 2.0 or later). This is usually bundled with Docker Desktop or available as the `docker compose` subcommand.

To check your versions:

```bash
docker --version
docker compose version
```

### VPN Subscription

- A subscription to a VPN provider that supports **WireGuard**. Gluetun supports many providers. See the [Common VPN Providers](#common-vpn-providers) section below for details.

---

## Understanding the Components

### What is Gluetun?

Gluetun is a lightweight VPN client that runs inside a Docker container. It connects to a VPN server using either WireGuard or OpenVPN. Think of it as a gateway — once it is connected, other containers can send their traffic through it.

Key features of Gluetun:

- Supports many VPN providers out of the box (Mullvad, ProtonVPN, NordVPN, PIA, Surfshark, Windscribe, and more).
- Built-in kill switch. If the VPN drops, traffic is blocked rather than leaking.
- DNS over TLS for encrypted DNS lookups.
- Very small container image (around 54 MB).

### What is qBittorrent?

qBittorrent is a free, open-source torrent client. The version used here is the LinuxServer.io image, which is a well-maintained Docker build of qBittorrent with a web-based interface.

Key points:

- You manage it through a web browser (no desktop needed).
- It supports magnet links, .torrent files, RSS feeds, and more.
- The LinuxServer image keeps it up to date and easy to configure through environment variables.

### How They Work Together

The compose file uses a Docker networking trick called `network_mode: service:gluetun`. This means:

1. Gluetun gets its own network and connects to the VPN.
2. qBittorrent does **not** get its own network. Instead, it shares Gluetun's network.
3. All traffic from qBittorrent passes through Gluetun's VPN tunnel.
4. The only way to reach qBittorrent's web UI is through the port that Gluetun exposes.

This is sometimes called a "sidecar" or "stacked" container setup. It is the recommended way to run a torrent client behind a VPN in Docker.

---

## Getting the Files

Clone the repository or download the files manually.

### Option A: Clone with Git

```bash
git clone https://gitea.miikonet.net/miikonet/qbittorrent-with-gluetun.git
cd qbittorrent-with-gluetun
```

### Option B: Download Manually

Create a new directory and create two files inside it:

```bash
mkdir qbittorrent-with-gluetun
cd qbittorrent-with-gluetun
```

Then create `compose.yaml` and `.env` with the contents from the repository.

---

## Configuring the .env File

The `.env` file holds your personal settings. Docker Compose reads it automatically when you start the stack. You **must** fill in every value before starting.

Here is what the file looks like:

```env
host_port=
VPN_SERVICE_PROVIDER=
WIREGUARD_PRIVATE_KEY=
SERVER_COUNTRIES=
SERVER_CITIES=
FIREWALL_OUTBOUND_SUBNETS=
TZ=
```

### Variable-by-Variable Guide

#### `host_port`

The host-side port for the qBittorrent Web UI. Compose publishes it as `$host_port:8080` — Gluetun's container port 8080 is the qBittorrent Web UI. There is no default, so set it explicitly (e.g. `8080`); leaving it blank publishes on port `8080` of every interface anyway, but an explicit value is clearer. If another service already owns the port, pick a free one and use it in the browser URL.

Example:

```env
host_port=8080
```

#### `VPN_SERVICE_PROVIDER`

The name of your VPN provider. This must match one of Gluetun's supported providers exactly.

Common values:

| Provider | Value |
|----------|-------|
| Mullvad | `mullvad` |
| ProtonVPN | `protonvpn` |
| NordVPN | `nordvpn` |
| Private Internet Access | `private internet access` |
| Surfshark | `surfshark` |
| Windscribe | `windscribe` |
| AirVPN | `airvpn` |
| IVPN | `ivpn` |
| Cyberghost | `cyberghost` |
| ExpressVPN | `expressvpn` |
| TorGuard | `torguard` |

Example:

```env
VPN_SERVICE_PROVIDER=mullvad
```

#### `WIREGUARD_PRIVATE_KEY`

Your WireGuard private key. This is a long string of letters, numbers, and symbols that your VPN provider gives you. It authenticates your device to the VPN server.

**Do not share this key with anyone.** Treat it like a password.

How to get it depends on your provider. See the [Getting Your WireGuard Key](#getting-your-wireguard-key) section below.

Example:

```env
WIREGUARD_PRIVATE_KEY=your-wireguard-private-key
```

#### `SERVER_COUNTRIES`

The country (or countries) where you want the VPN server to be located. Use the full country name.

If you specify multiple countries, Gluetun will pick one. If you want a specific city as well, use `SERVER_CITIES`.

Examples:

```env
SERVER_Countries=Australia
```

```env
SERVER_COUNTRIES=Netherlands
```

```env
SERVER_COUNTRIES=Germany
```

For multiple countries (Gluetun picks one):

```env
SERVER_COUNTRIES=Netherlands,Germany,Sweden
```

#### `SERVER_CITIES`

If you want to be more specific than just a country, set the city name here.

Examples:

```env
SERVER_CITIES=Sydney
```

```env
SERVER_CITIES=Amsterdam
```

```env
SERVER_CITIES=Frankfurt
```

**Note:** You can use `SERVER_COUNTRIES` alone, `SERVER_CITIES` alone, or both together. If you set a city, it is a good idea to also set the country it belongs to.

#### `FIREWALL_OUTBOUND_SUBNETS`

This tells Gluetun's firewall to allow traffic to your local network. You need this if you want to access the qBittorrent web UI from other devices on your LAN (like your laptop or phone).

Set this to your local network's subnet in CIDR notation.

Most home networks use one of these:

| Router IP | Your Subnet |
|-----------|-------------|
| 192.168.1.1 | `192.168.1.0/24` |
| 192.168.0.1 | `192.168.0.0/24` |
| 192.168.10.1 | `192.168.10.0/24` |
| 10.0.0.1 | `10.0.0.0/24` |

To find yours:

- **Windows:** Open Command Prompt and type `ipconfig`. Look for "IPv4 Address" and "Subnet Mask".
- **Linux/macOS:** Open a terminal and type `ip route` or `ifconfig`. Look for your network's range.

Example:

```env
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24
```

If you only access qBittorrent from the same machine that runs Docker, you can leave this blank or omit it. But if you want to access the web UI from your phone or another computer, you need to set it.

#### `TZ`

Your timezone. This makes log timestamps match your local time.

Use the "Country/City" format (IANA timezone database).

Common Australian timezones:

| Timezone | Value |
|----------|-------|
| Australian Eastern Standard Time (Sydney, Melbourne) | `Australia/Sydney` |
| Australian Central Standard Time (Adelaide) | `Australia/Adelaide` |
| Australian Western Standard Time (Perth) | `Australia/Perth` |
| Australian Eastern (Brisbane, no DST) | `Australia/Brisbane` |
| Lord Howe Island | `Australia/Lord_Howe` |

Other examples:

```env
TZ=America/New_York
TZ=Europe/London
TZ=Asia/Tokyo
TZ=Pacific/Auckland
```

### Complete .env Example

Here is a filled-out example for someone in Sydney using Mullvad VPN with a server in Australia:

```env
host_port=8080
VPN_SERVICE_PROVIDER=mullvad
WIREGUARD_PRIVATE_KEY=your-wireguard-private-key
SERVER_COUNTRIES=Australia
SERVER_CITIES=Sydney
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24
TZ=Australia/Sydney
```

---

## Understanding the Compose File

Let's walk through the `compose.yaml` file section by section so you understand what each part does.

### Stack Name

```yaml
name: qbittorrent
```

This names the entire Docker Compose project "qbittorrent". All containers and volumes created by this stack will be prefixed with `qbittorrent_`.

### Default Logging

```yaml
x-default-logging: &default-logging
  driver: local
  options:
    max-size: "10m"
    max-file: "3"
```

This is a YAML anchor (reusable snippet). It sets up log rotation so that container logs do not fill up your disk:

- **driver: local** — uses Docker's built-in local log driver.
- **max-size: "10m"** — each log file can grow to 10 megabytes before rotating.
- **max-file: "3"** — keeps at most 3 log files (current + 2 rotated).

This means logs use at most 30 MB of disk space per container.

### Gluetun Service

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun:latest
    restart: unless-stopped
```

- **image:** Uses the latest Gluetun image from Docker Hub.
- **restart: unless-stopped:** If the container crashes or the server reboots, Docker will restart it automatically. It only stays stopped if you manually stop it.

```yaml
    cap_add:
      - NET_ADMIN
```

Gives the container permission to manage network interfaces. This is required for creating the VPN tunnel.

```yaml
    ports:
      - $host_port:8080
```

Maps a port on your host machine to port 8080 inside the Gluetun container. Since qBittorrent shares Gluetun's network, this is how you reach the qBittorrent web UI.

**Note:** The compose file references `$host_port` but this variable is not in the `.env` file. You should add it. For example:

```env
host_port=8080
```

Or you can change the compose file to use a fixed port:

```yaml
    ports:
      - "8080:8080"
```

```yaml
    environment:
      - VPN_SERVICE_PROVIDER=$VPN_SERVICE_PROVIDER
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=$WIREGUARD_PRIVATE_KEY
      - SERVER_COUNTRIES=$SERVER_COUNTRIES
      - SERVER_CITIES=$SERVER_CITIES
      - FIREWALL_OUTBOUND_SUBNETS=$FIREWALL_OUTBOUND_SUBNETS
```

These pass your `.env` values into Gluetun. Key points:

- **VPN_TYPE=wireguard** — the stack is configured to use WireGuard (faster and more modern than OpenVPN).
- **FIREWALL_OUTBOUND_SUBNETS** — allows traffic to your LAN so you can reach the web UI.

```yaml
    devices:
      - /dev/net/tun:/dev/net/tun
```

Passes the TUN device from the host into the container. This is required for WireGuard (and OpenVPN) to create virtual network interfaces.

### qBittorrent Service

```yaml
  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:5.3.1
    restart: unless-stopped
```

- **image:** Uses the LinuxServer.io qBittorrent image, pinned to version 5.3.1. Pinning the version prevents unexpected breaking changes.
- **restart: unless-stopped:** Same auto-restart behaviour as Gluetun.

```yaml
    user: root
```

Runs qBittorrent as the root user inside the container. This avoids file permission issues with the Docker volumes.

```yaml
    network_mode: service:gluetun
```

This is the critical line. It tells Docker: "Do not give qBittorrent its own network. Instead, let it use Gluetun's network." This is what forces all qBittorrent traffic through the VPN.

Because of this line:

- qBittorrent cannot start until Gluetun is running and connected.
- qBittorrent does not need its own port mappings (ports are exposed through Gluetun).
- qBittorrent's web UI is accessible on Gluetun's port 8080.

```yaml
    environment:
      - PUID=0
      - PGID=0
      - TZ=$TZ
      - WEBUI_PORT=8080
      - TORRENTING_PORT=6881
```

- **PUID/PGID:** User and group IDs for file ownership. Set to 0 (root) to match the `user: root` setting.
- **TZ:** Your timezone, passed from `.env`.
- **WEBUI_PORT:** The port the qBittorrent web interface listens on inside the container. Must match the port that Gluetun forwards (8080).
- **TORRENTING_PORT:** The port used for incoming torrent connections. Set this to 6881. You should also configure your VPN provider to forward this port for best performance (see provider-specific notes below).

```yaml
    volumes:
       - qbittorrent_data:/config
       - qbittorrent_downloads:/downloads
```

Uses Docker named volumes to persist data:

- **qbittorrent_data** — stores qBittorrent's configuration, settings, and state.
- **qbittorrent_downloads** — stores your downloaded files.

Named volumes are managed by Docker and stored in Docker's data directory (usually `/var/lib/docker/volumes/` on Linux).

### Volumes Declaration

```yaml
volumes:
  qbittorrent_data:
  qbittorrent_downloads:
```

This tells Docker Compose to create these named volumes if they do not already exist.

---

## Getting Your WireGuard Key

The process for obtaining your WireGuard private key depends on your VPN provider.

### Mullvad

1. Log in to the [Mullvad website](https://mullvad.net).
2. Go to your account page.
3. If you do not have a WireGuard key yet, generate one.
4. You can also use the Mullvad app or CLI to generate keys.
5. The private key is a base64-encoded string.

Alternatively, generate a key locally using the `wg` command:

```bash
# Generate a private key
wg genkey
```

Then add the corresponding public key to your Mullvad account.

### ProtonVPN

1. Log in to the [ProtonVPN website](https://account.protonvpn.com).
2. Go to **Downloads** > **WireGuard configuration**.
3. Generate a new WireGuard key pair.
4. Download the configuration file — it contains your private key.
5. The private key is in the `[PrivateKey]` field of the config file.

### NordVPN

1. Log in to the [NordVPN website](https://my.nordaccount.com).
2. Go to **NordVPN** > **Manual setup** > **NordLynx / WireGuard**.
3. Generate a new key pair.
4. Copy the private key.

### Private Internet Access (PIA)

PIA uses a username/password for WireGuard rather than a key. For this compose stack (which uses WireGuard key auth), you may need to use PIA's WireGuard configuration method:

1. Log in to the [PIA website](https://www.privateinternetaccess.com).
2. Go to your account and generate WireGuard keys.
3. Download the configuration to find your private key.

### Surfshark

1. Log in to the Surfshark dashboard.
2. Go to **Manual setup** or **WireGuard** section.
3. Download the WireGuard configuration file.
4. Extract the private key from the `[PrivateKey]` field.

### Windscribe

1. Log in to the [Windscribe website](https://windscribe.com).
2. Go to **My Account** > **WireGuard Key**.
3. Generate a new key or use an existing one.

### Generic Method (Any Provider)

If your provider gives you a `.conf` file, look for a line like:

```
PrivateKey = abcdef1234567890...
```

Copy the value after `= ` (the part after the equals sign) and paste it into your `.env` file as the `WIREGUARD_PRIVATE_KEY`.

---

## Starting the Stack

Once your `.env` file is configured, start the stack:

```bash
docker compose up -d
```

The `-d` flag runs the containers in the background (detached mode).

### What to Expect

1. Docker pulls the Gluetun and qBittorrent images (first time only — may take a minute or two depending on your connection speed).
2. Gluetun starts and connects to the VPN. Watch the logs to confirm:

```bash
docker compose logs -f gluetun
```

Look for a message like:

```
[VPN] WireGuard connection to a server in Australia was successful
```

Or similar. The exact message varies by provider.

3. Once Gluetun is connected, qBittorrent starts automatically.

To see all logs:

```bash
docker compose logs -f
```

Press `Ctrl+C` to stop following the logs (the containers keep running).

### Checking Status

```bash
docker compose ps
```

Both containers should show as "running" or "Up".

---

## Accessing qBittorrent

### First-Time Login

Open a web browser and go to:

```
http://<your-server-ip>:8080
```

Replace `<your-server-ip>` with:

- The IP address of the machine running Docker (if accessing from another device on your LAN).
- `localhost` or `127.0.0.1` (if accessing from the same machine).

### Default Credentials

The LinuxServer qBittorrent image sets a random password on first launch. To find it:

```bash
docker compose logs qbittorrent
```

Look for a line like:

```
The WebUI administrator username is: admin
The WebUI administrator password was set to a random value: [xxxxxxxx]
```

Use those credentials to log in.

**Important:** Change the default password immediately after logging in. Go to:

**Tools** > **Options** > **Web UI** > set a new password.

### From Other Devices on Your LAN

If you set `FIREWALL_OUTBOUND_SUBNETS` correctly, you can access the web UI from any device on your network:

```
http://192.168.1.100:8080
```

(Replace `192.168.1.100` with your Docker host's actual IP address.)

---

## Verifying the VPN Connection

It is important to confirm that qBittorrent is actually using the VPN and not leaking your real IP.

### Method 1: Check Gluetun Logs

```bash
docker compose logs gluetun | grep -i "ip address"
```

You should see the VPN-assigned IP address, not your real one.

### Method 2: Use a Torrent IP Checker

1. Download a torrent file from a site like [torguard.net/checkmytorrentipaddress.php](https://torguard.net/checkmytorrentipaddress.php) or [ipleak.net](https://ipleak.net).
2. Add the torrent to qBittorrent.
3. The tracker will report back the IP address it sees. It should show the VPN's IP, not your real one.

### Method 3: Check from Inside the Container

```bash
docker compose exec qbittorrent wget -qO- https://ifconfig.me
```

This should return the VPN server's IP address.

---

## Common VPN Providers

### Mullvad

- **Value:** `mullvad`
- **WireGuard support:** Yes (native)
- **Port forwarding:** No (Mullvad does not support port forwarding)
- **Notes:** Mullvad is privacy-focused and accepts cash payments. No port forwarding means your download speeds may be lower for rare torrents, but it works fine for most use cases.

### ProtonVPN

- **Value:** `protonvpn`
- **WireGuard support:** Yes
- **Port forwarding:** Yes (on paid plans, for specific servers)
- **Notes:** ProtonVPN supports automatic port forwarding in Gluetun. You will need a paid plan. Set the torrenting port in qBittorrent to match the forwarded port.

### NordVPN

- **Value:** `nordvpn`
- **WireGuard support:** Yes (via NordLynx)
- **Port forwarding:** No
- **Notes:** Large server network. No port forwarding support.

### Private Internet Access (PIA)

- **Value:** `private internet access`
- **WireGuard support:** Yes (via custom provider config or native)
- **Port forwarding:** Yes (automatic)
- **Notes:** PIA supports automatic port forwarding. Good choice if port forwarding is important to you.

### Surfshark

- **Value:** `surfshark`
- **WireGuard support:** Yes
- **Port forwarding:** No
- **Notes:** Affordable with a large server list.

### Windscribe

- **Value:** `windscribe`
- **WireGuard support:** Yes
- **Port forwarding:** Yes (on paid plans)
- **Notes:** Has a free tier (limited data). Port forwarding available on paid plans.

### AirVPN

- **Value:** `airvpn`
- **WireGuard support:** Yes
- **Port forwarding:** Yes
- **Notes:** Very privacy-focused. Supports port forwarding. Good for torrenting.

---

## Troubleshooting

### qBittorrent Web UI Not Loading

**Symptom:** You navigate to `http://<ip>:8080` and get "connection refused" or a timeout.

**Possible causes and fixes:**

1. **Gluetun is not connected yet.** Check the Gluetun logs:
   ```bash
   docker compose logs gluetun
   ```
   Wait until you see a successful connection message. qBittorrent cannot start until Gluetun is ready.

2. **Wrong port.** Make sure the port in your browser matches what is in the compose file. If you changed `host_port` in `.env`, use that value.

3. **Firewall blocking access.** Check your host machine's firewall:
   ```bash
   # On Linux (ufw):
   sudo ufw status
   sudo ufw allow 8080/tcp
   ```

4. **FIREWALL_OUTBOUND_SUBNETS not set.** If you are accessing from another device, make sure this is set to your LAN subnet.

### Gluetun Fails to Connect

**Symptom:** Gluetun logs show connection errors or keep retrying.

**Possible causes and fixes:**

1. **Wrong VPN provider name.** Check the spelling matches exactly. It is case-sensitive for some providers.

2. **Invalid WireGuard key.** Double-check you copied the full key without extra spaces or line breaks.

3. **Server location not available.** Try a different country or city. Some providers have limited servers in certain locations.

4. **TUN device not available.** Make sure your host system supports TUN devices:
   ```bash
   ls -la /dev/net/tun
   ```
   If this file does not exist, your system may not support TUN (some virtualised environments need special configuration).

### Slow Download Speeds

**Possible causes and fixes:**

1. **No port forwarding.** Without port forwarding, you can only make outgoing connections. Many peers will not connect to you. Check if your VPN provider supports port forwarding and enable it.

2. **VPN server is overloaded.** Try a different server location.

3. **ISP throttling.** Some ISPs throttle VPN traffic. Try a different server or protocol.

4. **Torrent has few seeders.** This is not a VPN issue — the torrent itself may be unpopular.

### "Peer ID" or IP Leak Warnings

If you suspect your real IP is leaking:

1. Stop the stack immediately:
   ```bash
   docker compose down
   ```
2. Check your Gluetun configuration.
3. Verify the kill switch is working (Gluetun has it enabled by default).
4. Test again with an IP checker torrent.

### Container Keeps Restarting

Check the logs for errors:

```bash
docker compose logs --tail=50 gluetun
docker compose logs --tail=50 qbittorrent
```

Common causes:

- Invalid credentials or keys.
- Missing TUN device.
- Port conflicts on the host.

---

## Maintenance

### Updating the Containers

To update to the latest images:

```bash
docker compose pull
docker compose up -d
```

This pulls new versions of both images and recreates the containers with zero data loss (your data is in named volumes).

**Note:** The qBittorrent image is pinned to version `5.3.1` in the compose file. To update qBittorrent, change the version tag in `compose.yaml` or switch to `latest`:

```yaml
image: lscr.io/linuxserver/qbittorrent:latest
```

### Viewing Logs

```bash
# All containers:
docker compose logs -f

# Specific container:
docker compose logs -f gluetun
docker compose logs -f qbittorrent

# Last 100 lines only:
docker compose logs --tail=100 gluetun
```

### Stopping the Stack

```bash
docker compose down
```

This stops and removes the containers. Your data in the named volumes is preserved.

### Backing Up

To back up your qBittorrent configuration and downloads:

```bash
# Find the volume paths:
docker volume inspect qbittorrent_qbittorrent_data
docker volume inspect qbittorrent_qbittorrent_downloads
```

Then copy the data:

```bash
# Example backup command:
docker run --rm -v qbittorrent_qbittorrent_data:/data -v $(pwd):/backup alpine tar czf /backup/qbit-config-backup.tar.gz /data
docker run --rm -v qbittorrent_qbittorrent_downloads:/data -v $(pwd):/backup alpine tar czf /backup/qbit-downloads-backup.tar.gz /data
```

### Updating the VPN Server List

Gluetun bundles a list of VPN servers. To update it:

```bash
docker compose exec gluetun /gluetun-update
```

Or set the `UPDATER_PERIOD` environment variable in the compose file to have it update automatically:

```yaml
environment:
  - UPDATER_PERIOD=24h
```

### Restarting a Single Container

```bash
docker compose restart gluetun
docker compose restart qbittorrent
```

If you restart Gluetun, qBittorrent will also restart (since it depends on Gluetun's network).

---

## Security Notes

### Keep Your .env File Private

The `.env` file contains your WireGuard private key. Do not commit it to a public repository. If you are using Git, add `.env` to your `.gitignore`:

```bash
echo ".env" >> .gitignore
```

### File Permissions

Restrict access to the `.env` file:

```bash
chmod 600 .env
```

### Running as Root

The compose file runs qBittorrent as root (`user: root`, `PUID=0`, `PGID=0`). This is done for simplicity with Docker volumes but is not ideal from a security perspective. If you want to run as a non-root user:

1. Change `user: root` to `user: "1000:1000"` (or your user's UID:GID).
2. Change `PUID=0` and `PGID=0` to match.
3. Make sure the volume directories are owned by that user.

### Kill Switch

Gluetun's built-in kill switch is active by default. If the VPN connection drops:

- qBittorrent loses network access entirely.
- Traffic does **not** fall back to your real IP.
- Gluetun will keep trying to reconnect.

This is the behaviour you want. Do not disable the kill switch unless you have a specific reason.

### Firewall

Gluetun's firewall rules:

- Only allow traffic through the VPN tunnel.
- Allow traffic to the VPN server itself (to establish the connection).
- Allow traffic to subnets listed in `FIREWALL_OUTBOUND_SUBNETS`.
- Block everything else.

This means qBittorrent cannot reach the internet except through the VPN. This is correct and expected.

### DNS

Gluetun handles DNS for the containers behind it. It uses DNS over TLS by default, which encrypts your DNS queries. You do not need to configure DNS separately for qBittorrent.

---

## Quick Reference

### Useful Commands

| Action | Command |
|--------|---------|
| Start the stack | `docker compose up -d` |
| Stop the stack | `docker compose down` |
| Restart the stack | `docker compose restart` |
| View logs | `docker compose logs -f` |
| Check status | `docker compose ps` |
| Update images | `docker compose pull && docker compose up -d` |
| Enter qBittorrent shell | `docker compose exec qbittorrent bash` |
| Check VPN IP | `docker compose exec qbittorrent wget -qO- https://ifconfig.me` |

### File Structure

```
qbittorrent-with-gluetun/
├── .env              # Your personal configuration (DO NOT SHARE)
├── .env.example      # Variable names with placeholders
├── compose.yaml      # Docker Compose stack definition
├── LICENSE           # GPL-3.0 licence
└── README.md         # Repository readme
```

### Ports

| Port | Service | Purpose |
|------|---------|---------|
| 8080 (host) → 8080 (container) | qBittorrent (via Gluetun) | Web UI |
| 6881 | qBittorrent (inside VPN) | Torrent connections |

---

## Further Reading

- [Gluetun Wiki](https://github.com/qdm12/gluetun-wiki) — comprehensive documentation for Gluetun, including provider-specific setup guides.
- [LinuxServer qBittorrent Documentation](https://docs.linuxserver.io/images/docker-qbittorrent/) — full list of environment variables and options.
- [Connect a Container to Gluetun](https://github.com/qdm12/gluetun-wiki/blob/main/setup/connect-a-container-to-gluetun.md) — how to add more containers behind the VPN.
- [Gluetun GitHub](https://github.com/qdm12/gluetun) — source code and issue tracker.

---

*This guide is based on the repository at [gitea.miikonet.net/miikonet/qbittorrent-with-gluetun](https://gitea.miikonet.net/miikonet/qbittorrent-with-gluetun/src/branch/main), licenced under GPL-3.0.*
