# HassFleet Connector

Connects this Home Assistant to your HassFleet manager, so HassFleet can show
its updates, Repairs and backups and install updates when you ask.

## Setup

1. In HassFleet, click **Add instance** and choose **Home Assistant app**.
2. Copy the connection key it shows.
3. Paste it in the **Configuration** tab of this app, save, and start the app.

HassFleet shows the instance as connected within a few seconds.

## What the connector can do

The connector only answers a fixed set of requests:

- read the Home Assistant, OS and Supervisor versions, the type of
  installation and machine, the location name and time zone, the host name, and
  the number of integrations and entities
- read the addresses of this Home Assistant: external, local (also its network
  IP address) and Home Assistant Cloud
- read pending updates, Repairs, integrations that failed to start, the backup
  list, devices that do not respond, low batteries (all by name, with their
  page), disk, processor and memory use, and the warnings and errors in the
  system log
- read the name of the Home Assistant user it acts as, and the names of the
  `notify` services, which often include the names of phones
- install updates you selected in HassFleet, with a backup first if you chose that
- look for new versions, and skip a version
- accept Home Assistant's Marketplace warning, only when a person in HassFleet
  read it and agreed. It is accepted for the user the connector acts as; with
  the app that is the Supervisor's user, which other add-ons that use Home
  Assistant share. Switched off together with **Allow installing updates**
- say why an update did not install, in Home Assistant's words
- restart Home Assistant (also in safe mode) or reboot the machine
- make a backup now
- send a message with a `notify` service
- send a backup to HassFleet, only when you switch on **Allow backup copies**
  in the **Configuration** tab. Encrypted backups stay encrypted with this
  instance's backup key; HassFleet cannot open them.
- let people open this Home Assistant from HassFleet, only when you switch on
  **Allow opening from HassFleet** in the **Configuration** tab (see below)

It cannot control devices, change configuration, call other services or open
a shell. The connection goes out from this instance to HassFleet over TLS, and
the connector checks the manager's certificate against the key you pasted.

## The permissions the app asks for

- **Home Assistant API:** to read and act on the list above. The app gets
  administrator access to Home Assistant for this.
- **Supervisor API with the `homeassistant` role:** for the processor and
  memory use of Home Assistant. The Supervisor gives these only to that role
  or a higher one. The role would also allow changing, updating, stopping and
  rebuilding Home Assistant through the Supervisor; the connector asks the
  Supervisor for information only and calls none of those. Everything else it
  asks the Supervisor (versions, machine, host name, network addresses) needs
  no special role.

## Allow opening from HassFleet

People who may manage this instance in HassFleet can then open this Home
Assistant in their browser through HassFleet, also when it cannot be reached
from outside. They still need a login here; the connector never adds its own.
It is off until you switch it on, and HassFleet cannot do that for you.

- What they do here goes through HassFleet, their login included. Switch it on
  only for a HassFleet you trust.
- Home Assistant sees them come from the connector, so from the local network.
  Users who can only log in from the local network can log in this way too.
- If Home Assistant lets the connector in without a password
  (`trusted_networks`), the connector refuses to open it.
- With `ip_ban_enabled`, too many wrong passwords block the connector's own
  address. Remove it from `ip_bans.yaml` and restart Home Assistant.

## Moving to a new manager or key

Paste a new connection key (HassFleet: instance menu › **New connection key**)
and restart the app.

While HassFleet cannot be reached or cannot save, the connector keeps trying
with what it has. It stops with a message in its log when the connection key
is refused, or after HassFleet says its token is revoked.
