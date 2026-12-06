# Aether Weather Card

Mood-first **Dashboard** (Lovelace) card for Home Assistant. Atmosphere follows the forecast feel on the locked Sunrise · Cloud Line · Cruising · Stratosphere palettes.

Companion to the Android app: [richx83-ux/aether-weather](https://github.com/richx83-ux/aether-weather).

## Install (Marketplace / HACS)

1. **Settings → Devices & services → Marketplace** (or HACS → Dashboard)
2. Add custom repository: `https://github.com/richx83-ux/aether-homeassistant`
3. Type: **Dashboard**
4. Download / Add, then reload the browser

## Use

```yaml
type: custom:aether-weather-card
entity: weather.home
```

| Option | Default | Description |
|--------|---------|-------------|
| `entity` | required | A `weather.*` entity |
| `name` | entity name | Optional label override |
| `show_forecast` | `true` | Show 10-day forecast control |
| `forecast_days` | `10` | Max days in the grid |
| `hourly_hours` | `12` | Hours on the Now page |

## Manual install

1. Copy `aether-card.js` (or `dist/aether-card.js`) to `config/www/`
2. Add Lovelace resource `/local/aether-card.js` as **JavaScript Module**
3. Add the card YAML above

## Features

- Animated sky (clear, partly, fog, rain, snow, blizzard, storm, night)
- Landing metrics + hourly strip
- Day chevrons and 10-day forecast grid
- Uses `weather/subscribe_forecast` (HA 2024.4+)

## Not included

Phone torch sync, shake-to-clear snow, and GPS Auto (use your HA weather entity / zone).
