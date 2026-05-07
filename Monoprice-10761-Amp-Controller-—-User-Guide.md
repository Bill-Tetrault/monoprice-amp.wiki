# Monoprice 10761 Amp Controller — User Guide

## Table of Contents

1. [Overview](#overview)
2. [Accessing the App](#accessing-the-app)
3. [Dashboard Layout](#dashboard-layout)
4. [Controlling a Zone](#controlling-a-zone)
5. [Editing Zone Names \& Icons](#editing-zone-names--icons)
6. [Editing Source Names](#editing-source-names)
7. [Light / Dark Theme](#light--dark-theme)
8. [State Polling](#state-polling)
9. [API Reference](#api-reference)
10. [Troubleshooting](#troubleshooting)

***

## Overview

The Monoprice Amp Controller is a self-hosted web application running on a Raspberry Pi that provides a mobile-friendly interface for controlling all 6 zones of a Monoprice 10761 whole-home audio amplifier over RS-232. All configuration (zone names, source names, theme) is stored server-side in `config.json` on the Pi and is shared across every device that opens the app.

***

## Accessing the App

Open a browser on any device connected to your local network and navigate to:

```
http://<raspberry-pi-ip>:3000
```

To find your Pi's IP address:

```bash
hostname -I
```

> **Tip:** Set a static IP or DHCP reservation for your Pi so the address never changes. Bookmark `http://monoprice-01.local:3000` if your network supports mDNS.

***

## Dashboard Layout

```
┌─────────────────────────────────────────────┐
│  🎵 Monoprice Amp Controller   🌞  [Sources] │  ← Header
├──────────────┬──────────────┬───────────────┤
│  🍳 Kitchen  │  📺 Living   │  🌿 Patio     │
│  ⏻  [Spotify▼] Vol: ──●── 15│  ...          │  ← Zone Cards
├──────────────┼──────────────┼───────────────┤
│  🛏 Master   │  🎮 Game Rm  │  🚗 Garage    │
│  ...         │  ...         │  ...          │
└──────────────┴──────────────┴───────────────┘
```

The dashboard shows **6 zone cards**, one per amp zone. On mobile the cards stack to a single column; on tablet 2 columns; on desktop 3 columns.

***

## Controlling a Zone

### Power

Click the **⏻ power button** in the top-right of any zone card.


| Color | State |
| :-- | :-- |
| 🟢 Green | Zone is **ON** |
| ⚫ Gray | Zone is **OFF** |

The button sends a command to the amp immediately and the card updates to reflect the new state.

***

### Selecting a Source

Use the **source dropdown** on any zone card. The dropdown lists all 6 sources by their configured names (e.g. "Spotify", "Apple TV"). Selecting a source immediately switches the zone's input on the amp.

> The amp accepts source values **1–6** only. The dropdown will never show an out-of-range value.

***

### Adjusting Volume

Drag the **volume slider** on any zone card. The range is **0–38** (matching the amp's native scale).

- The slider is debounced — the command is sent **300ms after you stop dragging** to avoid flooding the serial port.
- The current volume value is displayed next to the slider in real time as you drag.

***

## Editing Zone Names \& Icons

1. **Click the zone name** (e.g. "Zone 1") on any card — it becomes an inline text input.
2. Type the new name (e.g. "Kitchen") and press **Enter** or click away.
3. The name saves immediately to `config.json` on the server.

To change the zone icon:

1. **Click the emoji icon** in the top-left of the card.
2. A picker opens showing ~30 common home/room emojis.
3. Click any emoji to set it as the zone icon.
4. The change saves to the server immediately.

> Zone names and icons are shared across all browsers — changing them on your phone updates the view on your desktop too.

***

## Editing Source Names

Source names are shared across all 6 zones.

1. Click **[Sources]** in the top-right of the header.
2. A modal opens with 6 text fields labeled **Source 1** through **Source 6**.
3. Edit any name (e.g. change "Source 1" to "Spotify").
4. Click **Save** — names update in `config.json` and all zone dropdowns refresh immediately.

**Example source layout:**


| Slot | Example Name |
| :-- | :-- |
| Source 1 | Spotify |
| Source 2 | Apple TV |
| Source 3 | AirPlay |
| Source 4 | Turntable |
| Source 5 | Radio |
| Source 6 | Aux |


***

## Light / Dark Theme

Click the **🌞 / 🌙 toggle** in the header to switch between light and dark mode. The preference is saved to `config.json` and applied to every device that loads the app.

***

## State Polling

The app automatically queries the amp for live state data:

- **On page load** — all 6 zones are queried sequentially (150ms stagger between requests) to populate power, source, and volume from the amp's actual state.
- **Every 30 seconds** — all zones are re-polled in the background to catch any out-of-band changes (e.g. changes made via physical controls or another RS-232 client).

> If the amp is off or the serial connection is lost, zone cards will show a ⚠️ error indicator and the last known state will be retained until polling recovers.

***

## API Reference

The backend exposes a minimal REST API. All endpoints return JSON.

### `GET /api/health`

Returns service health status.

```json
{ "ok": true }
```


***

### `GET /api/state?zone=N`

Returns current live state for zone N (1–6) queried directly from the amp.

```json
{
  "zone": 1,
  "power": true,
  "source": 2,
  "volume": 15
}
```


***

### `POST /api/zone/:zone/power`

Turn a zone on or off.

```json
// Request body:
{ "on": true }

// Response:
{ "ok": true, "zone": 1, "power": true }
```


***

### `POST /api/zone/:zone/source`

Set the input source for a zone.

```json
// Request body:
{ "source": 3 }

// Response:
{ "ok": true, "zone": 1, "source": 3 }
```


***

### `POST /api/zone/:zone/volume`

Set the volume for a zone (0–38).

```json
// Request body:
{ "volume": 20 }

// Response:
{ "ok": true, "zone": 1, "volume": 20 }
```


***

### `GET /api/config`

Returns the full server-side config (zone names, source names, theme).

```json
{
  "theme": "dark",
  "sourceNames": { "1": "Spotify", "2": "Apple TV", "3": "AirPlay", "4": "Radio", "5": "Turntable", "6": "Aux" },
  "zones": {
    "1": { "name": "Kitchen", "icon": "🍳" },
    "2": { "name": "Living Room", "icon": "📺" },
    "3": { "name": "Patio", "icon": "🌿" },
    "4": { "name": "Master", "icon": "🛏" },
    "5": { "name": "Game Room", "icon": "🎮" },
    "6": { "name": "Garage", "icon": "🚗" }
  }
}
```


***

### `PATCH /api/config`

Update any subset of the config. Send only the keys you want to change.

```json
// Request body (example — rename zone 1):
{
  "zones": {
    "1": { "name": "Kitchen", "icon": "🍳" }
  }
}

// Response:
{ "ok": true }
```


***

## Troubleshooting

### App won't load / blank page

```bash
# Check service status
sudo systemctl status monoprice-amp

# Watch live logs
journalctl -u monoprice-amp -f
```


***

### Zone cards show ⚠️ error / stale state

The amp is not responding to serial queries. Check:

1. **Serial device path** — confirm the adapter is present:

```bash
ls -la /dev/ttyUSB*
```

2. **Serial permissions** — your user must be in `dialout`:

```bash
groups | grep dialout
# If missing:
sudo usermod -aG dialout $USER
```

3. **Cable** — must be a **straight-through DB9** (pins 2/3/5 only). A null modem crossover cable will cause all queries to time out.
4. **Raw serial test** — bypass Node entirely:

```bash
screen /dev/ttyUSB0 9600
# Type: ?11
# Press Enter (do NOT manually type \r)
# Expected: >1100000000111111100401
```


***

### "Command Error." in screen / serial log

You are sending the wrong terminator. The 10761 accepts commands terminated with **`\r\n`** (CR+LF) only:

- `\r` alone → `Command Error.`
- `\n` alone → `Command Error.`
- `\r\n` → ✅ works

In `screen`, pressing **Enter** sends `\r\n` automatically — do not type `\r` manually before pressing Enter.

***

### Volume slider snaps back after dragging

The amp rejected the volume command. Volume must be in range **0–38**. Check the server logs:

```bash
journalctl -u monoprice-amp -f
```


***

### Changes to zone/source names not persisting

The server must have write access to `config.json`:

```bash
ls -la /opt/monoprice-amp/config.json
# Must be owned by the user running the service
sudo chown pi:pi /opt/monoprice-amp/config.json
```


***

### Restarting the service

```bash
sudo systemctl restart monoprice-amp
# Confirm it came back up:
sudo systemctl status monoprice-amp
```

