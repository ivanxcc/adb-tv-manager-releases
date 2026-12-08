# ADB TV Manager — Releases

Releases of **ADB TV Manager**, a self-hosted dashboard that monitors and controls Fire OS (Insignia / Fire TV)
kiosk displays running Fully Kiosk Browser over ADB. It runs entirely on your intranet.

![Fleet overview](docs/fleet.jpg)

- **Image:** `ghcr.io/ivanxcc/adb-tv-manager` (tags `latest`, `X.Y.Z`, `X.Y`, `X`; linux/amd64)
- **Changelog:** see [Releases](../../releases)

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

Open `http://<docker-host>/` and create the admin account. Then go to **Settings → General** and set the *Dashboard host* to the
address the TVs use to reach this server. TVs validate Wi-Fi against `http://<host>/generate_204`.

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

The compose file includes [Watchtower (nickfedor/watchtower)](https://github.com/nicholas-fedor/watchtower), the maintained
fork; the original `containrrr/watchtower` is deprecated. It checks every 15 minutes, applies new releases automatically, and
removes old images. Only containers labelled `com.centurylinklabs.watchtower.enable=true` are touched. All data,
including the ADB key the TVs have authorized, lives in the `tv-manager-data` volume. Keep and back up that volume.

To update by hand:

```bash
docker compose pull && docker compose up -d
```

For updates to work, the Docker host must reach `ghcr.io` and `registry-1.docker.io`, or a registry mirror.
