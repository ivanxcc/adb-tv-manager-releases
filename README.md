# ADB TV Manager — Releases

Releases of **ADB TV Manager**, a self-hosted dashboard that monitors and controls Fire OS (Insignia / Fire TV)
displays over ADB: kiosk browsers (Fully Kiosk), TVs showing a PC or other HDMI input, Android apps, or plain monitors.
It runs entirely on your intranet, including sites without internet access.

![Fleet overview](docs/fleet.jpg)

- **Image:** `ghcr.io/ivanxcc/adb-tv-manager` (tags `latest`, `X.Y.Z`, `X.Y`, `X`; linux/amd64)
- **Changelog:** see [Releases](../../releases). Each release names its author.
- **Created by** Ivan Chen

## Install (Docker Compose, e.g. on a Proxmox VM or LXC)

```bash
mkdir -p /opt/adb-tv-manager && cd /opt/adb-tv-manager
```

```bash
curl -fsSLO https://github.com/ivanxcc/adb-tv-manager-releases/releases/latest/download/docker-compose.yml
```

```bash
docker compose up -d
```

Open `http://<docker-host>/` and create the admin account. Then, in **Settings → General**:

- Set the *Dashboard host* to the address the TVs use to reach this server. TVs then check their Wi-Fi against `http://<host>/generate_204`
  instead of the internet, so they reconnect after a reboot on networks without internet access. Run **Harden** on existing TVs to apply it.
- Choose the site's *Time zone* for schedules. Optionally add a local *NTP server*.

No internet on the Docker host? Download `docker-compose.yml` and the `adb-tv-manager-update-vX.Y.Z.tar` file of the [latest release](../../releases/latest) elsewhere,
copy both to the host, and load the image before starting:

```bash
tar -xOf adb-tv-manager-update-vX.Y.Z.tar image.tar.gz | docker load
```

### Resources

| | Minimum | Recommended |
|---|---|---|
| vCPU | 1 | 2 |
| RAM, dashboard container | 256 MB | 512 MB (the compose file sets this limit) |
| RAM, whole VM / LXC | 768 MB | 1–2 GB |
| Disk | 2 GB | 4–8 GB |
| Ports | inbound TCP 80 from the TV subnet and admins; outbound TCP 5555 to the TVs | |

An LXC needs `nesting=1,keyctl=1`. These figures cover about 150 TVs at a 20 s poll interval.

### Updates

- **Sites without internet:** download `adb-tv-manager-update-vX.Y.Z.tar` from the release and upload it in **Settings → Updates**. The file is
  signature-checked, and a failed update rolls back to the previous version by itself. This needs the Docker socket line in the compose file.
- **Sites with internet:** updates install automatically (below), or click *Check online → Install* in Settings → Updates.

Upgrading from v1.0.0: download the new `docker-compose.yml` (it adds the Docker socket mount for UI updates) and run `docker compose up -d`.
Without internet, run the `docker load` command above first.

The compose file includes [Watchtower (nickfedor/watchtower)](https://github.com/nicholas-fedor/watchtower), the maintained
fork; the original `containrrr/watchtower` is deprecated. It checks every 15 minutes, applies new releases automatically, and
removes old images. Only containers labelled `com.centurylinklabs.watchtower.enable=true` are touched. All data,
including the ADB key the TVs have authorized, lives in the `tv-manager-data` volume. Keep and back up that volume.

To update by hand:

```bash
docker compose pull && docker compose up -d
```

For automatic updates, the Docker host must reach `ghcr.io` and `registry-1.docker.io`, or a registry mirror.

---

© 2026 Ivan Chen
