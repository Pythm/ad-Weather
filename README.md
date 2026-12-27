
# ad-Weather  
**An AppDaemon app that centralises all outdoor weather data and publishes a single `WEATHER_CHANGE` event that can be consumed by any other AppDaemon apps.**  

> 🤖 **Set up with an AI assistant:** [LLM.md](LLM.md) describes the configuration of this app, and the [LLM guide](https://github.com/Pythm/Pythm_AppdaemonApps/blob/master/LLM_GUIDE.md) finds your own entity ids in Home Assistant. The assistant asks you how each sensor is used.

> ☕ **Free to use, not free to make.** If this app is useful to you, a small [donation](https://github.com/sponsors/Pythm) helps cover the costs and keeps me maintaining and developing it.

---

## 🌍 Features  
- **Publishes `WEATHER_CHANGE` event**: Updates other AppDaemon apps with weather data (e.g., temperature, rain, wind, lux) when sensors change.  
- **Multi‑sensor support**: Up to two temperature and lux sensors for accurate outdoor temperature and lux tracking.
- **Home Assistant or MQTT sensors**: For lux and temperature you can use a combination of HA and MQTT sensors.
- **Fallback to a weather entity**: Automatically detects a `weather` entity from Home Assistant (for example Met.no) if no explicit `weather` is provided.
- **Stale‑sensor handling**: A sensor that has not reported for 20 minutes (temp/rain/wind) or 15 minutes (lux) is ignored, and the next source is used.
- **Weather condition and optional hourly forecast**: The event carries the condition of the weather entity (`sunny`, `cloudy`, ...) and, with `forecast_hours`, the hourly forecast for the next hours, so other apps can plan ahead for sun and temperature.
- **Namespace flexibility**: Configurable `HASS_namespace` and `MQTT_namespace` for compatibility with custom setups.  
---

## 📱 Supported Platforms  
This app is designed for use with:  
- **[Home Assistant](https://www.home-assistant.io/)**: A popular open-source home automation platform.  
- **[AppDaemon](https://github.com/AppDaemon/appdaemon)**: A Python execution environment for writing automation apps.  
---

## 🛠️ Installation  
> Install by cloning the repository. Other apps (for example [Lightwand](https://github.com/Pythm/ad-Lightwand) and [ClimateCommander](https://github.com/Pythm/ad-ClimateCommander)) are separate repositories that listen to the event; they do not need `dependencies` in the YAML for that.

1. **Clone the repository** into your AppDaemon `apps` directory:

   ```bash
   git clone https://github.com/Pythm/ad-Weather.git /path/to/appdaemon/apps/Weather
   ```  

2. **Add to your AppDaemon configuration** (`apps.yaml` or `apps.toml`)

```yaml
   weather:
     module: weather
     class: Weather
     weather: weather.forecast_home
     outside_temperature: sensor.outtemp
     outside_temperature_2: sensor.outtemp2
     outside_temperature_MQTT: zigbee2mqtt/outdoor_hue_lux
     outside_temperature_MQTT_2: zigbee2mqtt/outdoor_hue_lux_2
     OutLux_sensor: sensor.outdoor_hue_lux_illuminance
     OutLux_sensor_2: sensor.outdoor_hue_lux_illuminance_2
     OutLuxMQTT: zigbee2mqtt/outdoor_hue_lux
     OutLuxMQTT_2: zigbee2mqtt/outdoor_hue_lux_2
     rain_sensor: sensor.rain
     anemometer: sensor.wind
     forecast_hours: 6
     HASS_namespace: default
     MQTT_namespace: mqtt
```  
---

## 🔄 How It Works  
This app acts as a **"helper"** to other apps by listening to weather sensor updates and publishing a `WEATHER_CHANGE` event with the latest data.  

To listen for weather updates in your AppDaemon app:  
```python
self.ADapi.listen_event(self.weather_event, 'WEATHER_CHANGE', namespace=self.HASS_namespace)
```  
---

## 🔧 Configuration Parameters

| Key | Type | Default | Description |
| --- | ---- | ------- | ----------- |
| `weather` | string | *None* | HA `weather` entity (e.g. `weather.forecast_home`). If omitted, the first `weather.*` entity with a temperature is used. The chosen entity is logged at startup. It is the fallback when no sensor reports. |
| `outside_temperature` | string | *None* | Primary outdoor temperature sensor (HA). |
| `outside_temperature_2` | string | *None* | Secondary outdoor temperature sensor. The **lowest** fresh value is used. |
| `outside_temperature_MQTT` | string | *None* | MQTT topic with temperature. A JSON payload **must** contain the key `temperature`, otherwise the message is ignored. |
| `outside_temperature_MQTT_2` | string | *None* | Secondary MQTT temperature topic. |
| `OutLux_sensor` | string | *None* | HA lux sensor (e.g. `sensor.outdoor_lux`). |
| `OutLux_sensor_2` | string | *None* | Secondary lux sensor. The **highest** fresh value is used. |
| `OutLuxMQTT` | string | *None* | MQTT topic with lux (`illuminance` for Zigbee, `value` for Z-Wave, or a plain number). |
| `OutLuxMQTT_2` | string | *None* | Secondary MQTT lux topic. |
| `rain_sensor` | string | *None* | Rain sensor. |
| `anemometer` | string | *None* | Wind speed sensor. Its `unit_of_measurement` sets the wind unit of the event. |
| `estimate_lux` | bool | `false` | Estimate lux from sun elevation and cloud cover when **no** lux sensor is configured. A rough estimate. |
| `sun_entity` | string | `sun.sun` | Sun entity used by `estimate_lux`. |
| `forecast_hours` | int | `6` | Hours of hourly forecast in the event, `0` to `48`. `0` turns the forecast off. Needs a weather entity that supports the hourly forecast type, see [Hourly forecast](#-hourly-forecast-optional). |
| `HASS_namespace` | string | `"default"` | Home Assistant namespace. |
| `MQTT_namespace` | string | `"mqtt"` | MQTT namespace. |

> **Tip** - For any sensor you only need to specify *one* source. A `_2` sensor is for **redundancy**: both are combined (lowest temperature, highest lux) and the other is used if one goes silent. A sensor on **another side of the house** should not be a `_2` here: configure it in the Lightwand room or ClimateCommander instead, see [Overriding lux per app](#-overriding-lux-per-app).

---

## 📤 The `WEATHER_CHANGE` event

Fired on the `HASS_namespace` when the data changed, at most once every 3 minutes. A change inside that window is sent when the window ends, so no change is lost. The event is **not** sent at startup: MQTT sensors only send data when they change, so the first event is sent when the first data is known.

| Key | Type | Description |
| --- | ---- | ----------- |
| `temp` | float or `None` | Outdoor temperature. |
| `rain` | float or `None` | Rain amount from the sensor. From the weather entity it is `1.0` when it rains or snows, otherwise `0.0`. |
| `wind` | float or `None` | Wind speed in `wind_unit`. |
| `wind_unit` | string | Unit of an `anemometer` sensor (`m/s`, `km/h`, `mph`, `kn`, `ft/s`). `km/h` if there is no anemometer. Weather entity wind speed is converted to this unit. |
| `lux` | float or `None` | Outdoor lux. |
| `cloud_cover` | int or `None` | Cloud coverage in percent, from the weather entity. |
| `condition` | string or `None` | State of the weather entity, for example `sunny`, `clear-night`, `partlycloudy`, `cloudy`, `rainy`, `snowy`, `fog`. `None` when the entity is `unknown`/`unavailable` or there is no weather entity. |
| `forecast` | list | Hourly forecast, see below. An empty list `[]` when `forecast_hours` is `0` or no forecast is known. |

**`None` means the value is not available** (no sensor and no weather entity provides it), it does not mean zero. Apps listening to the event must handle `None`.

```python
def weather_event(self, event_name, data, kwargs):
    if data.get('temp') is not None:
        ...
    for hour in data.get('forecast', []):
        ...
```

---

## 🌤️ Hourly forecast (optional)

The hourly forecast is on by default (`forecast_hours: 6`). Set `forecast_hours: 0` to turn it off, or a larger number for a longer forecast. The app reads it from the weather entity with the Home Assistant action `weather.get_forecasts` (type `hourly`) 10 seconds after startup and then every 30 minutes.

- The weather integration must support the **hourly** forecast type. [Met.no](https://www.home-assistant.io/integrations/met/) does. If it does not, a WARNING is logged once and the event has `forecast: []`.
- If reading the forecast fails, the last forecast is kept for up to 3 hours and then dropped (`forecast: []`).
- The list holds the hour that contains now up to now + `forecast_hours`, ordered by time, at most 48 items.
- A new event is only sent when the forecast content changed, so a refresh with the same forecast sends nothing.

Each item in `forecast`:

| Key | Type | Description |
| --- | ---- | ----------- |
| `time` | string | Start of the hour, ISO-8601 with offset in the AppDaemon time zone, e.g. `2026-11-22T14:00:00+01:00`. |
| `temp` | float or `None` | Forecast temperature, in the unit of the weather entity. |
| `condition` | string or `None` | Forecast condition, same values as `condition`. |
| `cloud_cover` | int or `None` | Cloud coverage in percent. |
| `rain` | float or `None` | Precipitation amount if the forecast has it, else `1.0` for a rain or snow condition and `0.0` otherwise. `None` if both are missing. |
| `wind` | float or `None` | Wind speed in `wind_unit`. |

---

## ⏱️ Sensor staleness and how values are chosen

| Value | Timeout | Used |
| ----- | ------- | ---- |
| Temperature | 20 min | **Lowest** of the fresh sensors |
| Lux | 15 min | **Highest** of the fresh sensors |
| Rain / Wind | 20 min | The sensor |

- The result is calculated from the stored value of every sensor each time, so it follows a sensor both up and down and does not depend on which sensor reported last.
- A Home Assistant sensor is fresh as long as `last_reported` (or `last_updated`) is within the timeout, so a sensor that holds the same value is **not** treated as stale. MQTT sources are fresh when a message arrived within the timeout.
- When no temperature, rain or wind sensor is fresh, the weather entity is used. Lux has no weather entity fallback: the last value is kept until a sensor reports, or `estimate_lux` is used if no lux sensor is configured.
- Missing `wind_speed` or `cloud_coverage` on the weather entity only leaves that value `None`.

---

## 🔀 Overriding lux per app

[Lightwand](https://github.com/Pythm/ad-Lightwand) rooms and [ClimateCommander](https://github.com/Pythm/ad-ClimateCommander) can have their own outdoor lux sensors, for example for a room on another side of the house. They use those while they report and fall back to the lux from this app after 20 minutes of silence. Configure your main lux sensor here and the other side's sensor in the room.

---

## ⬆️ Upgrading to 0.3.0

Nothing to change in your configuration. What is new:

- The event has two new keys: `condition` (state of the weather entity) and `forecast` (a list, empty when `forecast_hours` is `0`, no weather entity exists or no forecast could be read). All other keys are unchanged.
- New optional key `forecast_hours` (default `6`, `0` = off) adds the hourly forecast, see [Hourly forecast](#-hourly-forecast-optional).
- A change of the weather condition now also sends an event.

---

## ⬆️ Upgrading to 0.2.0

Nothing to change in your configuration. Behaviour that is different:

- Values the app does not have are sent as `None` instead of `10.0` (temp) or `0.0` (rain, wind, lux). Apps that read the event must handle `None`. Current versions of Lightwand and ClimateCommander do.
- The event contains a new key `wind_unit`. Wind from the weather entity is converted to the unit of your `anemometer` (else km/h).
- No event is sent until the first value is known (the first one comes within about a minute of startup).
- MQTT temperature payloads without a `temperature` key are ignored (before, the first number in the payload was used).
- Temperature and lux are calculated from all stored sensor values every time, so the result follows a sensor in both directions.
- New optional keys `estimate_lux` and `sun_entity`.

---

## 🤖 Setting it up with an AI assistant

[LLM.md](LLM.md) describes the configuration for an AI assistant. The entity discovery workflow is in the [Pythm_AppdaemonApps LLM guide](https://github.com/Pythm/Pythm_AppdaemonApps/blob/master/LLM_GUIDE.md).

---

## 📌 License  
[MIT License](https://github.com/Pythm/ad-Weather/blob/master/LICENSE)  

---

## 🤝 Contributing

Feel free to open issues or pull requests.  
Pull‑request guidelines:

1. Fork the repo and create a branch for your feature/bug‑fix.
2. Write or update tests (if applicable).
3. Ensure the README stays up‑to‑date.
4. Submit a pull request.

---

**ad‑Weather** by [Pythm](https://github.com/Pythm)  
[GitHub repository](https://github.com/Pythm/ad-Weather) |  
[Issues & PRs](https://github.com/Pythm/ad-Weather/issues)

---
