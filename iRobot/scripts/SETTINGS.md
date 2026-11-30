# Roomba Operational Settings & MQTT API Reference
Every configuration option available in the iRobot mobile app corresponds to an MQTT payload sent to the Roomba's local broker on port `8883`.


## 1. Quick CLI Management (`manage_roomba.py`)
All commands read credentials automatically from `CREDENTIALS.txt`.

### Inspect Current Configuration
```sh
./manage_roomba.py --get
```

### Configure Cleaning Preferences
```sh
# Cleaning Passes
./manage_roomba.py --passes 1
./manage_roomba.py --passes 2
./manage_roomba.py --passes auto

# Edge Cleaning
./manage_roomba.py --edge-clean on
./manage_roomba.py --edge-clean off

# Full Bin Behavior
./manage_roomba.py --bin-pause on    # Pause when full
./manage_roomba.py --bin-pause off   # Always finish

# Carpet Boost (for models with Carpet Boost hardware)
./manage_roomba.py --carpet-boost auto
./manage_roomba.py --carpet-boost performance
./manage_roomba.py --carpet-boost eco
```

### Operational Commands
```bash
./manage_roomba.py --cmd start   # Start cleaning
./manage_roomba.py --cmd pause   # Pause cleaning
./manage_roomba.py --cmd stop    # Stop cleaning
./manage_roomba.py --cmd dock    # Return to base
./manage_roomba.py --cmd find    # Play chime to locate
```

---

## 2. Raw MQTT Protocol Details

If publishing directly via MQTT client or home automation scripts:

* **Host:** `192.168.100.158:8883` (TLS)
* **Client ID:** `<BLID>` (e.g. `1234567890123456`)
* **Username:** `<BLID>`
* **Password:** `<Password>`
* **Cipher:** `AES128-SHA256` (TLS 1.2, SECLEVEL=0)
* **Clean Session:** `False`

### Preferences (Topic: `delta`)
Publish JSON with a root `state` object:

| Setting | Value | Payload |
| :--- | :--- | :--- |
| **Passes: 1 Pass** | Fixed 1 pass | `{"state": {"noAutoPasses": true, "twoPass": false}}` |
| **Passes: 2 Passes** | Fixed 2 passes | `{"state": {"noAutoPasses": true, "twoPass": true}}` |
| **Passes: Auto** | Roomba decides | `{"state": {"noAutoPasses": false, "twoPass": false}}` |
| **Edge Clean: ON** | Clean perimeter | `{"state": {"openOnly": false}}` |
| **Edge Clean: OFF** | Open areas only | `{"state": {"openOnly": true}}` |
| **Bin Pause: ON** | Pause if full | `{"state": {"binPause": true}}` |
| **Bin Pause: OFF** | Always finish | `{"state": {"binPause": false}}` |
| **Carpet Boost: Auto** | Auto boost | `{"state": {"carpetBoost": true, "vacHigh": false}}` |
| **Carpet Boost: High** | Max suction | `{"state": {"carpetBoost": false, "vacHigh": true}}` |
| **Carpet Boost: Eco** | Low suction | `{"state": {"carpetBoost": false, "vacHigh": false}}` |
| **Voice Language** | Index from `langs` | `{"state": {"language": 3}}` |

### Commands (Topic: `cmd`)
Publish JSON with command name, current unix epoch timestamp, and initiator:
```json
{
  "command": "start",
  "time": 1792601877,
  "initiator": "localApp"
}
```
Supported commands: `start`, `pause`, `stop`, `resume`, `dock`, `find`.

### State Feedback (Topic: `shadow/update`)
The robot publishes its live telemetry under `state.reported`:
- `batPct`: Battery percentage (integer 0–100)
- `bin.full`: Bin full status (`true`/`false`)
- `cleanMissionStatus.phase`: Mission phase (`charge`, `run`, `stop`, `stuck`, `hmUsrDock`)
- `cleanMissionStatus.cycle`: Cleaning cycle (`clean`, `quick`, `spot`, `none`)
- `cleanMissionStatus.error`: Numeric error code (0 = OK)
- `language`: Current voice language index
- `langs`: Installed languages as `[{"en-US": 0}, {"fr-FR": 1}, ...]`

---

## 3. Controlling from Home Assistant
Once added via the native **iRobot Roomba and Braava** integration:

1. **Standard Entities:**
   - `vacuum.roomba`: Start, Pause, Stop, Return to Base, Locate.
   - `sensor.roomba_battery`: Battery percentage.
   - `binary_sensor.roomba_bin_full`: Bin status.
2. **Sending Custom Commands via HA Service:**
   Use the `vacuum.send_command` service in Developer Tools or Automations:
   ```yaml
   action: vacuum.send_command
   target:
     entity_id: vacuum.roomba
   data:
     command: delta
     params:
       openOnly: false
   ```
