# Twinkle's Umbrel App Store

An [Umbrel](https://umbrel.com) community app store that installs
[evcc](https://evcc.io) — the open source energy management system that charges
your electric car with your own solar surplus.

## Install

1. In umbrelOS, open the **App Store**.
2. Click the **⋮** menu in the top right → **Community App Stores**.
3. Paste this URL and click **Add**:

   ```
   https://github.com/twinkle1968/umbrel_evcc
   ```

4. Open **Twinkle's App Store** and install **evcc**.
5. Open evcc, set an admin password, and add your devices (wallbox, meters,
   inverter, battery, vehicle) from the browser UI.

evcc is reachable at `http://umbrel.local:7070` — or whatever your Umbrel's
hostname or IP is.

## Contents

```
umbrel-app-store.yml      store id ("twinkle") + display name
twinkle-evcc/
  umbrel-app.yml          app listing shown in the umbrelOS App Store
  docker-compose.yml      the evcc container
```

The app id `twinkle-evcc` must keep the store id as its prefix; umbrelOS rejects
apps that don't.

## Notes on this packaging

**Host networking, no app proxy.** evcc has to talk to hardware on your LAN:
mDNS discovery (5353/udp), SMA Speedwire multicast (9522/udp), KEBA broadcasts
(7090/udp), EEBus (4712/tcp). None of that survives Docker's bridge network, so
the container uses `network_mode: host` and serves port 7070 itself. Umbrel's
`app_proxy` (and with it Umbrel's login screen) is therefore not in front of
evcc, exactly like Umbrel's own Home Assistant app. **Set a strong evcc admin
password on first start**, and don't forward port 7070 from your router.

If you'd rather have Umbrel's login proxy and don't need discovery or
SMA/KEBA/EEBus — for example everything you own speaks Modbus/TCP or HTTP —
replace `docker-compose.yml` with:

```yaml
version: "3.7"

services:
  app_proxy:
    environment:
      APP_HOST: twinkle-evcc_server_1
      APP_PORT: 7070

  server:
    image: evcc/evcc:0.312.1@sha256:380cd375dff3159b65789f97218da09a168d0a355a164e31e9e2b278261b7a9a
    restart: on-failure
    environment:
      TZ: ${TZ:-Europe/Berlin}
    volumes:
      - ${APP_DATA_DIR}/data:/root/.evcc
```

**No config file needed.** Started without `/etc/evcc.yaml`, evcc runs in
database-only mode and is configured entirely in the browser, storing everything
in `~/umbrel/app-data/twinkle-evcc/data/evcc.db`. To use a YAML config instead,
create `~/umbrel/app-data/twinkle-evcc/evcc.yaml` **before** uncommenting the
matching volume line in `docker-compose.yml` — if the file doesn't exist, Docker
creates a directory in its place. Both methods can also run in parallel; devices
from each are merged.

**Timezone.** The evcc image defaults to `Europe/Berlin`. Charging plans and
dynamic tariff windows depend on this, so edit `TZ` in `docker-compose.yml` if
you're elsewhere.

**Sponsorship.** Dynamic tariffs, vehicle manufacturer APIs and some cloud
plugins need a sponsorship token — see
[docs.evcc.io/en/sponsorship](https://docs.evcc.io/en/sponsorship). Everything
else works without one.

## Updating evcc

Bump both the `image:` tag and digest in `twinkle-evcc/docker-compose.yml` and
`version:` in `twinkle-evcc/umbrel-app.yml`, then push. umbrelOS picks up the new
version the next time it refreshes the store.

Get the digest for a new release with:

```sh
docker buildx imagetools inspect evcc/evcc:<version>
```

## Links

- evcc: <https://evcc.io> · docs <https://docs.evcc.io> · source
  <https://github.com/evcc-io/evcc>
- Umbrel community app stores:
  <https://github.com/getumbrel/umbrel-community-app-store>

evcc is developed by the evcc project (MIT licensed); this repository only
packages it for Umbrel.
