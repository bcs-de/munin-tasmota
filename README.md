# munin-tasmota

Universal Munin multigraph plugin and `cmd://` node wrapper for **Tasmota devices (ESP8266 & ESP32)** using only the Python 3 standard library.

## Auto-Detected Graphs

* **`tasmota_uptime`** – Device uptime in days (`UptimeSec`, 64-bit safe)
* **`tasmota_wifi`** – Wi-Fi signal strength (`RSSI` in dBm)
* **`tasmota_relay`** – Relay outputs (`POWER` / `POWER1..n`)
* **`tasmota_switch`** – Input switches (`Switch1..n`)
* **`tasmota_shutter`** – Shutter positions (`Shutter1..n` in %)
* **`tasmota_dali`** – DALI dimmer level and power state (`DALI`)
* **`tasmota_temp`** – Temperature sensors (`ANALOG`, `DS18B20`, etc.)
* **`tasmota_power`** – Active (`W`) and apparent (`VA`) power
* **`tasmota_energy`** – Average power consumption (`DERIVE` from `ENERGY.Total`)
* **`tasmota_voltage`** / **`tasmota_current`** – Mains voltage (`V`) and current (`A`)

## Installation

1. Copy `munin-tasmota` to `/usr/local/bin/munin-tasmota` and run `chmod +x /usr/local/bin/munin-tasmota`.
2. Add your Tasmota hosts to `/etc/munin/munin-conf.d/tasmota.conf`:

```
    [rollo-eg-bad.fritz.box]
        address cmd:///usr/local/bin/munin-tasmota rollo-eg-bad.fritz.box
        use_node_name yes
```

3. Optional configuration in `/etc/munin/plugin-conf.d/tasmota` (`de` is default, `en` optional):

```
    [tasmota*]
        env.tasmota_lang de
        env.tasmota_timeout 12
```

## License

GNU General Public License v2 (GPLv2)
