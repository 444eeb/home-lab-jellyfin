# Homelab: Self-Hosted Media Server on a Repurposed Laptop

I turned an old Acer Aspire 3 laptop into a hardened Linux home server. It runs **Jellyfin** in Docker with **Intel Quick Sync hardware transcoding**, is reachable securely from anywhere through **Tailscale** (no open router ports), and has **automated, off-site, restore-tested backups**.

I built this to get hands-on experience with Linux administration, containers, networking and security, and to have real evidence to talk about for IT, systems and cloud roles. Everything below is something I set up, broke, fixed and verified myself.

---

## Contents
1. [At a glance](#1-at-a-glance)
2. [Architecture](#2-architecture)
3. [Hardware](#3-hardware)
4. [Stage 1 – Base server and hardening](#4-stage-1--base-server-and-hardening)
5. [Stage 2 – Docker and Jellyfin with hardware transcoding](#5-stage-2--docker-and-jellyfin-with-hardware-transcoding)
6. [Stage 3 – Secure remote access with Tailscale](#6-stage-3--secure-remote-access-with-tailscale)
7. [Stage 4 – Automated, off-site, tested backups](#7-stage-4--automated-off-site-tested-backups)
8. [Troubleshooting log](#8-troubleshooting-log)
9. [What I learned](#9-what-i-learned)
10. [Next steps](#10-next-steps)

---

## 1. At a glance

| Area | What I used | Why |
|---|---|---|
| OS | Ubuntu Server 26.04.1 LTS | Long-term support, headless, widely used in industry |
| Access | SSH with key-only login | No passwords to guess or brute-force |
| Firewall | UFW (default deny incoming) | Only the ports I choose are reachable, only from networks I trust |
| Containers | Docker Engine + Docker Compose | Repeatable, documented service setup |
| Media | Jellyfin | Free and open source, hardware transcoding without a subscription |
| Transcoding | Intel Quick Sync (iGPU passed into the container) | Offloads video conversion from the CPU to the graphics chip |
| Remote access | Tailscale (WireGuard-based mesh VPN) | Watch from anywhere with **zero ports forwarded** on the router |
| Name resolution | Avahi (mDNS) + DHCP reservation | Reach the server as `homelab.local` at a stable address |
| Backups | Bash script + systemd timer + rclone to Dropbox | Nightly, versioned, off-site, and **restore-tested** |

---

## 2. Architecture

**Figure 1 – Network and service overview**

```mermaid
flowchart LR
    subgraph Internet
        Phone4G["iPhone (mobile data)<br/>Swiftfin + Tailscale"]
        Dropbox[("Dropbox<br/>off-site backups")]
    end

    subgraph Home["Home network 192.168.0.0/24"]
        Hub["ISP router<br/>DHCP reservation<br/>no port forwarding"]
        PC["Windows PC<br/>SSH client"]
        subgraph Server["homelab (Acer Aspire 3, Ubuntu Server)"]
            UFW["UFW firewall"]
            SSH["OpenSSH :22<br/>key-only"]
            JF["Jellyfin container :8096<br/>/dev/dri → Quick Sync"]
            Media[("/srv/media<br/>read-only to Jellyfin")]
            Backup["backup-jellyfin.sh<br/>systemd timer 04:00"]
            TS["tailscale0"]
        end
    end

    PC -- "SSH (LAN)" --> Hub --> UFW
    UFW --> SSH
    UFW --> JF
    JF --> Media
    Phone4G -- "WireGuard tunnel" --> TS --> UFW
    Backup -- "rclone sync" --> Dropbox
```

**Firewall rules (Figure 2 – `sudo ufw status`)**

| Port | Allowed from | Purpose |
|---|---|---|
| 22/tcp | `192.168.0.0/24` (home LAN) | SSH |
| 8096/tcp | `192.168.0.0/24` (home LAN) | Jellyfin |
| 5353/udp | `192.168.0.0/24` (home LAN) | mDNS (`homelab.local`) |
| 22/tcp, 8096/tcp | `tailscale0` interface | SSH and Jellyfin over Tailscale |
| everything else | — | **denied** |

---

## 3. Hardware

| Component | Detail |
|---|---|
| Machine | Acer Aspire 3 (A315-53), manufactured 2018 |
| CPU / GPU | Intel Core i5-7200U (7th gen, Kaby Lake), Intel HD Graphics 620 (Gen 9.5) |
| RAM | 8 GB |
| Storage | ~1.8 TB internal drive (single disk, LVM, full capacity allocated) |
| Network | Wi-Fi (Qualcomm QCNFA435), gigabit Ethernet available |

Reusing an old laptop meant it cost nothing, it has a built-in battery (a mini UPS), and the integrated Intel GPU supports Quick Sync, which is exactly what a media server needs.

---

## 4. Stage 1 – Base server and hardening

**What I did**
- Installed **Ubuntu Server 26.04.1 LTS** from a USB stick made with Rufus, replacing Windows.
- During install, I expanded the LVM logical volume to use the **full 1.8 TB** (the installer only allocates ~100 GB by default).
- Applied all updates and confirmed `unattended-upgrades` is active for automatic security patches.
- Set up **SSH key authentication** (ed25519) from my Windows PC, then **disabled password and root login**.
- Enabled **UFW** with a default-deny policy and LAN-only rules.
- Gave the server a **DHCP reservation** on the router and installed **Avahi** so it can be reached as `homelab.local`.
- Stopped the laptop sleeping when the lid is closed and turned off Wi-Fi power saving (see the troubleshooting log).

**SSH hardening** – `/etc/ssh/sshd_config.d/00-hardening.conf`
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```
The `00-` prefix makes sure these settings load first, so they win over any defaults set in other files.

**How I verified it**
```
ssh -o PubkeyAuthentication=no user@homelab.local
→ Permission denied (publickey).     # passwords are rejected
```

**Lid close** – `/etc/systemd/logind.conf.d/lid.conf`
```
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

---

## 5. Stage 2 – Docker and Jellyfin with hardware transcoding

I installed Docker Engine and the Compose plugin from Docker's official apt repository, then ran Jellyfin with Docker Compose.

**`~/homelab/jellyfin/docker-compose.yml`**
```yaml
services:
  jellyfin:
    image: jellyfin/jellyfin:latest
    container_name: jellyfin
    user: "1000:1000"          # runs as my user, not root
    group_add:
      - "991"                  # host 'render' group, so it can use the GPU
    network_mode: host         # keeps UFW in control of the port
    volumes:
      - ./config:/config
      - ./cache:/cache
      - /srv/media:/media:ro   # read-only: Jellyfin can't modify or delete media
    devices:
      - /dev/dri:/dev/dri      # passes the Intel GPU into the container
    restart: unless-stopped
```

**Design decisions**
- **`network_mode: host`** – Docker's normal port publishing writes its own firewall rules and **bypasses UFW**. Host networking means my UFW rules still apply to Jellyfin.
- **Read-only media mount** – the media server only needs to read files, so it gets no write access.
- **Non-root user** – the container runs as my normal user rather than root.
- **`restart: unless-stopped`** – Jellyfin comes back automatically after reboots and updates (verified after a kernel update reboot).

**Hardware transcoding (Intel Quick Sync)**

In Jellyfin → Dashboard → Playback → Transcoding, I enabled **Intel QuickSync (QSV)** on `/dev/dri/renderD128`, with hardware decoding for H.264, HEVC (incl. 10-bit), VP8/VP9 (incl. 10-bit), MPEG-2 and VC-1. I left AV1 and the low-power encoders off because this GPU generation doesn't support them without extra firmware.

**How I verified it**
- Forced a transcode by lowering playback quality. Jellyfin reported transcoding at **579 fps**, roughly **24× real-time**. A software encode on this CPU would manage only a fraction of that.
- `intel_gpu_top` showed the GPU's **Video engine ~73% busy** and **Render ~81%**, with the work attributed to Jellyfin's `ffmpeg` process. This confirms the GPU, not the CPU, was doing the transcoding.


---

## 6. Stage 3 – Secure remote access with Tailscale

I wanted to watch my library away from home **without opening any ports on my router**. Port forwarding would expose the server to constant scanning from the whole internet.

**What I did**
- Installed Tailscale on the server and my iPhone, signed in to the same account.
- Added UFW rules allowing SSH and Jellyfin only on the `tailscale0` interface.
- **Disabled key expiry** for the server so it doesn't drop off the network every 180 days.

```
sudo ufw allow in on tailscale0 to any port 8096 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp
```

**How I verified it:** turned off Wi-Fi on my iPhone, connected over mobile data, and streamed a film through Swiftfin using the server's Tailscale address. The router still has **zero forwarded ports**.

---

## 7. Stage 4 – Automated, off-site, tested backups

**What gets backed up:** the Jellyfin config folder (users, libraries, settings, watch history). The cache is excluded because it rebuilds itself. The media files themselves are stored separately.

**`/usr/local/bin/backup-jellyfin.sh`**
```bash
#!/bin/bash
set -euo pipefail

SRC=/home/<user>/homelab
DEST=/srv/backups/jellyfin
COMPOSE="$SRC/jellyfin/docker-compose.yml"
RCLONE_CONF=/home/<user>/.config/rclone/rclone.conf
STAMP=$(date +%F_%H%M)
KEEP=7

mkdir -p "$DEST"

# 1. Stop Jellyfin for a consistent copy (always restart it, even on failure)
docker compose -f "$COMPOSE" stop jellyfin
trap 'docker compose -f "$COMPOSE" start jellyfin' EXIT

# 2. Create the archive (cache skipped, it rebuilds itself)
tar --exclude='jellyfin/cache' -czf "$DEST/jellyfin-$STAMP.tar.gz" -C "$SRC" jellyfin

# 3. Start Jellyfin again straight away
docker compose -f "$COMPOSE" start jellyfin
trap - EXIT

# 4. Keep only the newest 7 local backups
ls -1t "$DEST"/jellyfin-*.tar.gz | tail -n +$((KEEP + 1)) | xargs -r rm --

# 5. Mirror to Dropbox (off-site copy)
rclone --config "$RCLONE_CONF" sync "$DEST" dropbox:homelab-backups/jellyfin --max-delete 3

echo "Backup complete: $DEST/jellyfin-$STAMP.tar.gz (uploaded to Dropbox)"
```

**Scheduling** – a systemd timer runs the script at 04:00 every night. `Persistent=true` catches up on a missed run if the server was off.

```ini
# /etc/systemd/system/jellyfin-backup.timer
[Timer]
OnCalendar=*-*-* 04:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

**Design decisions**
- **Consistency:** Jellyfin is stopped during the copy so its database isn't captured mid-write. Measured downtime is **about 4 seconds**.
- **Fail-safe:** the `trap` guarantees Jellyfin restarts even if the backup fails.
- **Retention:** the 7 newest copies are kept locally, and `rclone sync` mirrors the same retention to Dropbox.
- **Safety limit:** `--max-delete 3` stops a bug from wiping every off-site copy in one run.

**Restore test (13 Dec 2026)**

A backup that has never been restored is only a hope. I ran a disaster drill:
1. Stopped Jellyfin and moved the whole config folder aside (simulating total loss).
2. Extracted the newest archive and started the container.
3. Confirmed I could **log in with the same account**, all **libraries and posters** were present, and my **watch progress** was intact.

✅ **Result: full recovery from backup.**

---

## 8. Troubleshooting log

Real problems I hit, how I diagnosed them, and how I fixed them.

| # | Problem | Diagnosis | Fix |
|---|---|---|---|
| 1 | Installer froze with **"Block device probe failure"** | Dropped to the installer shell. `lsblk` showed the disk was detected and SATA mode was already AHCI; `blkid` showed a normal NTFS partition (no BitLocker). Likely leftover Windows state (Fast Startup) confusing the probe | Backed up data, cleared the old partition table with `wipefs -a /dev/sda`, rebooted and reinstalled cleanly |
| 2 | Installer only used ~100 GB of a 1.8 TB disk | Default Ubuntu LVM layout | Resized `ubuntu-lv` to the maximum during install |
| 3 | SSH from my PC **timed out**, but the server had internet | `ping` from the PC returned *Destination host unreachable* (no ARP reply). The server could reach the router fine | Laptop was suspending on lid close, and Wi-Fi **power saving** was dropping incoming traffic. Fixed with a logind drop-in and a systemd service running `iw dev wlp2s0 set power_save off` (installed the missing `iw` tool first) |
| 4 | Power-save service failed on first run | `systemctl status` showed the command exited with an error. `which iw` returned nothing | `sudo apt install iw` |
| 5 | Server's IP address changed after a reboot | No DHCP reservation yet | Installed **Avahi** for `homelab.local`, then added a **DHCP reservation** on the router |
| 6 | Ran client-side commands on the server by mistake | Prompt showed `user@homelab` not `PS C:\` | Learned to always check the prompt. Removed the stray key the mistake generated |
| 7 | iPhone couldn't reach Jellyfin, PC could | Intermittent, same pattern as #3 | Resolved itself. Long-term fix is wired Ethernet |

---

## 9. What I learned

- **Read the error, then narrow it down.** Most problems came down to asking "which side is failing?" (client or server, LAN or internet, app or network) and testing each half.
- **Docker and firewalls interact in non-obvious ways.** Published ports bypass UFW, which is why I chose host networking for Jellyfin.
- **Security in layers:** key-only SSH, a default-deny firewall, no open router ports, and least-privilege containers (non-root, read-only media).
- **Backups only count once you've restored from them.**
- **Laptops are not servers by default.** Lid behaviour and Wi-Fi power management have to be configured deliberately.

---

## 10. Next steps

- [ ] Move the server to wired Ethernet for reliability
- [ ] Monitoring: Uptime Kuma for service checks, then Prometheus + Grafana for metrics
- [ ] Network-wide ad blocking with Pi-hole
- [ ] Back up the media library itself (currently only the config is backed up)
- [ ] Deploy a small app to AWS or Azure free tier

---

### Repository layout (suggested)
```
homelab/
├── README.md
├── jellyfin/
│   └── docker-compose.yml
├── scripts/
│   └── backup-jellyfin.sh
├── systemd/
│   ├── jellyfin-backup.service
│   ├── jellyfin-backup.timer
│   └── wifi-powersave-off.service
└── config/
    ├── sshd_config.d/00-hardening.conf
    └── logind.conf.d/lid.conf
```

### Keeping secrets out of this repo

Nothing in this repository can be used to access my server or accounts. Credentials, keys and personal data stay on the server, and this `.gitignore` stops them being committed by accident:

```gitignore
# Credentials and keys – never commit
rclone.conf
*.pem
*.key
id_*
.env

# Jellyfin data (contains the user database and password hashes)
jellyfin/config/
jellyfin/cache/

# Backups
*.tar.gz
```
