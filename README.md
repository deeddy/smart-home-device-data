# Smart-home device dataset

**Cite:** Domotics (2026), *Smart-Home Device Dataset*. https://www.domotics.info/data/

An open dataset of 217 smart-home devices: device type, protocol (Zigbee, Z-Wave, Thread, Wi-Fi...), whether each one works without the vendor cloud, and how well Home Assistant supports it.

Maintained at [domotics.info](https://www.domotics.info/), where the same data powers a sortable smart-home device comparison with daily US prices.

> **These files are a dated snapshot and may be out of date.** The current dataset lives at **[domotics.info/data/](https://www.domotics.info/data/)**. Download the latest there, or call the CORS-enabled endpoints below. Each file in `data/` carries its export date in the filename so you always know how old your copy is.

## What's inside

| File | Rows | What it is |
|------|------|------------|
| [`data/smart-home-2026-11-27.csv`](data/smart-home-2026-11-27.csv) | 217 | One flat row per device. |
| [`data/smart-home-2026-11-27.json`](data/smart-home-2026-11-27.json) | 217 | The same rows as JSON (mirror of the live API). |

Prices are not included.

## Quick start

The files in `data/` are ready to use as-is. If you'd rather hit a live endpoint (CORS-enabled, cached, no key, no rate limit):

```bash
# JSON: { source, license, attribution, count, smart-home: [...] }
curl -s https://www.domotics.info/data/smart-home.json | jq '.["smart-home"][0]'

# Flat CSV
curl -s https://www.domotics.info/data/smart-home.csv
```

## Columns

| Column | Meaning |
|--------|---------|
| `name` | Display name (brand + model). |
| `brand` | Manufacturer. |
| `model` | Model name. |
| `type` | Sensor, Hub, Plug, Camera, Bulb, Relay, Switch, Lock, Thermostat... |
| `protocol` | `Zigbee`, `Z-Wave`, `Thread`, `WiFi`, `Ethernet`, `Matter`, `ClearConnect`. |
| `works_without_the_cloud` | `1` if the device can be controlled locally without the vendor cloud, `0` if it needs the cloud. |
| `home_assistant` | `Supported`, `Partial`, or `Cloud only` (works with Home Assistant only through the vendor cloud). |
| `url` | The device's page on domotics.info, with details and price history. |

## Methodology

- **Device type and protocol** come from manufacturer spec sheets and product pages.
- **Local control and Home Assistant support** are compiled from public product and integration documentation. Integrations change, so check the current documentation for your exact model and firmware.
- **Zigbee compatibility** for part of the list comes from [zigbee.blakadder.com](https://zigbee.blakadder.com/) (MIT License).
- Where a fact couldn't be confirmed, it's left out rather than guessed.

## Licence & attribution

Licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); full text in [`LICENSE`](LICENSE).

- **You can:** copy, modify, redistribute and build on it, including commercially.
- **You must:** credit the source, e.g.
  ```
  Smart-home device data by domotics.info, CC BY 4.0
  ```

Home Assistant does not endorse this project; see [`NOTICE`](NOTICE).

## Corrections

Marked a device as local that needs the cloud in practice, or the other way round? Open an issue, or use the contact form at [domotics.info](https://www.domotics.info/).
