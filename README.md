# ESPuino Home Assistant Integration

<img src="image/icon.png" alt="" width="150"/>


---

Fully integrate your [ESPuino](https://github.com/biologist79/ESPuino) RFID audio player into Home Assistant!  
This custom integration lets you control ESPuino via MQTT and monitor its status directly from Home Assistant.

---

[![Static Badge](https://img.shields.io/badge/HACS-Custom-41BDF5?style=for-the-badge&logo=homeassistantcommunitystore&logoColor=white)](https://github.com/hacs/integration) 
![GitHub Downloads (all assets, all releases)](https://img.shields.io/github/downloads/DexXxter007/ESPuino_HA_Integration/total?style=for-the-badge)
![GitHub Issues or Pull Requests](https://img.shields.io/github/issues/DexXxter007/ESPuino_HA_Integration?style=for-the-badge)

![GitHub Release Date](https://img.shields.io/github/release-date-pre/DexXxter007/ESPuino_HA_Integration?style=for-the-badge&label=Latest%20Beta%20Release) [![GitHub Release](https://img.shields.io/github/v/release/DexXxter007/ESPuino_HA_Integration?include_prereleases&style=for-the-badge)](https://github.com/DexXxter007/ESPuino_HA_Integration/releases)

![GitHub Release Date](https://img.shields.io/github/release-date/DexXxter007/ESPuino_HA_Integration?style=for-the-badge&label=Latest%20Release) [![GitHub Release](https://img.shields.io/github/v/release/DexXxter007/ESPuino_HA_Integration?style=for-the-badge)](https://github.com/DexXxter007/ESPuino_HA_Integration/releases)


---
[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=DexXxter007&repository=ESPuino_HA_Integration&category=Integration)


## 🔧 Features

- Media control (play, pause, next/previous track, volume)
- Play URLs, text-to-speech and Home Assistant media on the ESPuino (`media_player.play_media`), also as a player in Music Assistant
- Display current track information via MQTT
- Control lock, sleep timer, and other functions
- UI integration via Config Flow

---

## 📦 Requirements

- A running MQTT broker
- A properly configured [ESPuino](https://github.com/biologist79/ESPuino) device with MQTT enabled
- Home Assistant with MQTT integration set up
- For `play_media`: Home Assistant must reach the web server of the ESPuino (port 80), and the ESPuino must be switched on. URLs can have up to 254 characters

---

## 🚀 Installation

### Home Assistant Marketplace (2026.11 and later)

1. Open **Settings → Marketplace** and select **Add from link**. Connect GitHub if prompted.
2. Paste `https://github.com/DexXxter007/ESPuino_HA_Integration` and select **Add**.
3. Install **ESPuino**, then restart Home Assistant and follow the setup steps below.

### Via HACS (older installations)

1. Open HACS → **Integrations** → Three-dot menu → **Custom repositories**
2. Add the repository: `https://github.com/DexXxter007/ESPuino_HA_Integration`
3. Category: `Integration`
4. After adding, search for `ESPuino` in HACS and install it
5. Restart Home Assistant

### Manual Installation

1. Download **Source code (zip)** from the [latest release](https://github.com/DexXxter007/ESPuino_HA_Integration/releases/latest)
2. Extract the archive and copy only the contents of `custom_components/espuino/` into
   `<config>/custom_components/espuino/`
3. Restart Home Assistant

---

## ⚙️ Setup

After restarting Home Assistant:

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **ESPuino**
3. Enter a Name manually (check your device-id in the webserver), 
4. You're done – entities will be created automatically

<img src="image/1.png" alt="Default Config" width="300"/>


## 📡 Required ESPuino MQTT Configuration

For this integration to work correctly, your have to configure mqtt in the webserver of the ESPuino (MQTT-Tab).

Note: By default there is no topic prefix — topics are in the form `<device_id>/<state>` for state updates and `<device_id>/<command>/set` for commands. If you prefer a prefixed structure you can set `topic_prefix` to something like `home/media`, which will result in `home/media/<device_id>/<state>` and `home/media/<device_id>/<command>/set`.

You can change the `topic_prefix` after installation from Home Assistant: go to Settings → Devices & Services → ESPuino → Configure and edit the Topic Prefix option.
For example (default, no prefix):
```
// Commands:
ESPuino-AABBCCDDEEFF/sleep/set
ESPuino-AABBCCDDEEFF/rfid/set
// States:
ESPuino-AABBCCDDEEFF/sleep
ESPuino-AABBCCDDEEFF/rfid
ESPuino-AABBCCDDEEFF/track
```

For example (with `topic_prefix = "home/media"`):
```
// Commands:
home/media/ESPuino-AABBCCDDEEFF/sleep/set
home/media/ESPuino-AABBCCDDEEFF/rfid/set
// States:
home/media/ESPuino-AABBCCDDEEFF/sleep
home/media/ESPuino-AABBCCDDEEFF/rfid
home/media/ESPuino-AABBCCDDEEFF/track
```
```


---

## 🧪 Example Entities

Once set up, the following entities will be available:

- `media_player.espuino`
- `sensor.espuino_track`
- `switch.espuino_sleep`
- `button.espuino_play_next`
- `number.espuino_volume`

---

## 🛠️ Troubleshooting

- **Integration not found:** Make sure `custom_components/espuino` exists in your config folder
- **MQTT not working:** Check your MQTT topics and broker connection
- **HACS warning:** Ensure you're using a [tagged release](https://github.com/DexXxter007/ESPuino_HA_Integration/releases) (`v1.0.0`, etc.)

---

## 🗒️ Changelog

### v2.0.1
- Added Marketplace installation metadata, a local icon, and automated validation.
- Updated setup translations and installation instructions.

### v1.0.0
- Initial release with media player support and MQTT integration

---

## 👤 Credits

- [DexXxter007](https://github.com/DexXxter007) – Development
- [biologist79](https://github.com/biologist79/ESPuino) – ESPuino project (hardware & firmware)

---

## 🪪 License

MIT License – free to use, modify, and distribute.
