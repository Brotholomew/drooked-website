---
title: "Spoolman"
tags:
  - guides
  - spoolman
  - filament
  - inventory
  - docker
  - self-hosted
  - snapmaker-u1
---

To access the Spoolman project, click [here](https://github.com/Donkie/Spoolman). The official documentation is split across the [installation wiki](https://github.com/Donkie/Spoolman/wiki/Installation), [API reference](https://donkie.github.io/Spoolman/) and [security page](https://github.com/Donkie/Spoolman/wiki/Security).

Spoolman is a free, open-source (MIT) self-hosted web service for keeping track of 3D-printer filament. It stores manufacturers, filament types and individual spools in one database, exposes a REST API and live WebSocket updates, and integrates with Klipper/Moonraker, OctoPrint, Home Assistant, OctoEverywhere and the Snapmaker U1 extended firmware. SQLite is built in and is enough for most users; PostgreSQL, MySQL and CockroachDB are optional.

## Install and host with Docker

Docker is the recommended installation method. Run it on an always-on Linux box, NAS, mini PC or Raspberry Pi on the same network as the printer. Spoolman is lightweight, but it is a separate service — do not try to install it on the printer itself.

You need Docker Engine with the Compose plugin on Linux, or Docker Desktop on macOS or Windows.

1. Create the data directory:

   ```bash
   mkdir -p ~/spoolman/data
   cd ~/spoolman
   ```

   On Linux, give the container's user (UID 1000) ownership of the data directory:

   ```bash
   sudo chown -R 1000:1000 data
   ```

2. Create `docker-compose.yml` in `~/spoolman`:

   ```yaml
   services:
     spoolman:
       image: ghcr.io/donkie/spoolman:latest
       restart: unless-stopped
       volumes:
         - ./data:/home/app/.local/share/spoolman
       ports:
         - "7912:8000"
       environment:
         - TZ=Europe/Berlin
   ```

   The image is also published on Docker Hub as `donkieyo/spoolman:latest`. The container listens on port 8000; mapping it to 7912 on the host matches the examples used by Moonraker, Fluidd, Mainsail and the U1 firmware. Change `TZ` to your timezone.

3. Start it:

   ```bash
   docker compose up -d
   docker compose logs -f spoolman
   ```

4. Open `http://<server-ip>:7912` in a browser.

5. Confirm that `~/spoolman/data/spoolman.db` exists. If the database is not inside the bind mount, it lives only inside the container and every image update will wipe your inventory.

> [!warning] Do not skip the data volume
> The `./data:/home/app/.local/share/spoolman` mount is what makes the setup persistent. Back up the whole `data` directory, or at least `spoolman.db`, before updating. See the [backup and restore wiki](https://github.com/Donkie/Spoolman/wiki/Backup-and-Restore).

To update later:

```bash
cd ~/spoolman
docker compose pull
docker compose up -d
```

A standalone Linux installer is also available in the [installation wiki](https://github.com/Donkie/Spoolman/wiki/Installation), but Docker is more portable and easier to update.

## Hosting and security

Spoolman has **no authentication**. Anyone who can reach the web UI or API can read and change the entire inventory. That is deliberate: it is designed to sit on a trusted home network next to the printers, where Moonraker and OctoPrint need to call it without a login.

- Keep it on the local network, or reach it remotely through a VPN such as Tailscale or WireGuard.
- If you must expose it through a reverse proxy, put authentication in front of it — Authelia, Authentik, or the proxy's own basic auth. Do not forward a port straight to Spoolman.
- If a reverse proxy serves it on a real domain, set `SPOOLMAN_ALLOWED_HOSTS` to that hostname. If a browser UI on a different origin needs to call the API, set `SPOOLMAN_CORS_ORIGIN` to that exact origin, including the scheme and port.
- The [security wiki](https://github.com/Donkie/Spoolman/wiki/Security) explains the origin checks, DNS-rebinding protection and reverse-proxy headers.

A small Compose file with those optional settings looks like this:

```yaml
services:
  spoolman:
    image: ghcr.io/donkie/spoolman:latest
    restart: unless-stopped
    volumes:
      - ./data:/home/app/.local/share/spoolman
    ports:
      - "7912:8000"
    environment:
      - TZ=Europe/Berlin
      # - SPOOLMAN_ALLOWED_HOSTS=spoolman.example.com
      # - SPOOLMAN_CORS_ORIGIN=https://fluidd.example.com
```

Keep the database and the Compose file in the same backup routine. The API is useful for dashboards and scripts, but it inherits the same lack of authentication.

## What Spoolman lets you do

Spoolman is built around three levels: a **vendor** makes a **filament**, and a **filament** is consumed by one or more physical **spools**. Once that model clicks, the rest of the app is mostly bookkeeping that saves you from guessing.

### Keep a real inventory

- Record vendors and filament definitions: material, variant, colour, diameter, density, print and bed temperatures, price and custom fields.
- Track each physical spool separately with its own initial weight, empty-spool weight, remaining weight, location, lot number, purchase date, price and notes.
- Search, filter and group the inventory by manufacturer, material, location or any custom field, so "what PETG do I have in the dry box?" is a query rather than a shelf search.
- Archive empty spools and keep the history instead of deleting it.

### Deduct filament automatically

When Spoolman is connected to Moonraker or OctoPrint, it can track the active spool and subtract filament as a print runs. That gives you a remaining-weight figure that reflects actual use rather than a guess.

- Moonraker integration works with Fluidd, Mainsail, KlipperScreen and the U1's Klipper stack.
- Multiple printers can report to the same Spoolman instance, so one inventory covers the whole shop.
- On the U1, the paxx12 extended firmware adds a Spoolman integration and SpoolLink support, including RFID tag lookup and live spool tracking.

### Identify spools physically

- Design and print QR labels from Spoolman's label designer. Scanning the code opens the right spool.
- Write NFC tags in the OpenSpool format with [[SpoolKid]] on iOS or SpoolPainter on Android. SpoolLink and PaxxMaker can also link tags to Spoolman spools.
- Attach a tag to each side of a spool so it is read regardless of orientation, and let the U1's RFID readers resolve the tag to a spool when the filament is loaded.

### Fill in data from SpoolmanDB

[SpoolmanDB](https://github.com/Donkie/SpoolmanDB) is a community catalogue of manufacturers and filaments. Instead of typing temperatures and densities for every roll, import the definition and create a spool from it. This is also what SpoolKid and SpoolPainter use for their catalogues.

### See usage and cost

Spoolman stores prices and remaining weights, so other tools can answer "what did this print cost?" and "how much filament is left?". [[PaxxMaker App]] uses Spoolman prices to calculate the filament and electricity cost of a print. For longer-term analysis, Spoolman can expose Prometheus metrics and [filament usage history](https://github.com/Donkie/Spoolman/wiki/Filament-Usage-History); there is also a [Home Assistant integration](https://github.com/Disane87/spoolman-homeassistant).

### Integrate instead of replace

Spoolman is not a slicer and not a print manager. It does not store G-code, slice models or replace Fluidd, Mainsail, OctoPrint or KlipperScreen. It is the inventory and usage database those tools read from and write to, with a [REST API](https://donkie.github.io/Spoolman/) for anything else. The usual workflow is:

1. Add a vendor, a filament and a spool in Spoolman.
2. Stick a QR label or NFC tag on the spool.
3. Configure Moonraker or OctoPrint to talk to Spoolman.
4. Select the spool before printing, or let an NFC tag select it.
5. Watch the remaining weight fall as the print runs, and use the history to decide what to buy next.

## Connect the Snapmaker U1

The paxx12 Extended Firmware includes a Spoolman integration:

1. Enable it in the firmware web interface under **Settings → Snapmaker Components → Spoolman Integration**.
2. Enter the URL including the scheme and port, for example `http://192.168.1.50:7912`. The printer must be able to reach that address over the LAN.
3. Use the same Spoolman instance in SpoolLink, [[SpoolKid]], SpoolPainter or [[PaxxMaker App]].

See the [U1 Spoolman integration documentation](https://snapmakeru1-extended-firmware.pages.dev/spoolman) for the current setup details and limitations.

## See also

- [[SpoolKid]] — iOS inventory and NFC tag app, plus the SpoolPainter Android alternative
- [[PaxxMaker App]] — iOS printer monitor with Spoolman spool tracking and cost per print
- [[paxx12 Extended Firmware]] — the U1 firmware with Spoolman and SpoolLink support
