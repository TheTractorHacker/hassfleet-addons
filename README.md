# HassFleet Connector

The connector lets the person who looks after your Home Assistant see its
updates, Repairs and backups in their HassFleet dashboard, and install updates.
It connects outwards only, so you open no port.

Install it only if that person gave you a **connection key** (it starts with
`hfk1_`). Whoever holds the dashboard can do what is listed under
[What the connector can do](hassfleet-connector/DOCS.md#what-the-connector-can-do).

## Home Assistant OS or Supervised

[![Add this repository to your Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FTheTractorHacker%2Fhassfleet-addons)

1. Use the button, or go to **Settings › Apps › Install app › ⋮ ›
   Repositories** and add `https://github.com/TheTractorHacker/hassfleet-addons`.
2. Install **HassFleet Connector**.
3. Open its **Configuration** tab, paste the connection key, save, and start
   the app.

## Home Assistant Container

Create a long-lived access token (your profile › **Security**) with an
administrator account. Then put this in a `compose.yaml` in a new folder, fill
in the three values and run `docker compose up -d`:

```yaml
services:
  hassfleet-connector:
    image: ghcr.io/thetractorhacker/hassfleet-connector:latest
    restart: unless-stopped
    environment:
      HASSFLEET_KEY: "hfk1_paste-the-connection-key-here"
      HA_URL: "http://192.168.1.10:8123"
      HA_TOKEN: "paste-your-long-lived-token"
    volumes:
      - ./hassfleet-connector:/data
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    read_only: true
    mem_limit: 512m
    pids_limit: 100
```

Two things are off unless you add them under `environment`:
`HASSFLEET_BACKUP_COPIES: "true"` lets HassFleet keep copies of your backups,
and `HASSFLEET_ALLOW_OPENING: "true"` lets the people who manage your instance
open it through HassFleet.

## About

HassFleet is based on [HassFleet](https://github.com/BlameTheDNS/HassFleet) by
Mirano, under the [MIT license](LICENSE). See also the
[third-party notices](THIRD_PARTY_NOTICES.md). Not affiliated with Home
Assistant or Nabu Casa.
