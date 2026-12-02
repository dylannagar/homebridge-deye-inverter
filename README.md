# homebridge-deye-inverter

Homebridge plugin that shows your **Deye / Sunsynk hybrid inverter and battery** in HomeKit. It can read the data two ways:

- **Cloud**: the Deye / Sunsynk portal, the same API as the Home Assistant [SunSynk_HA_Integration](https://github.com/MarcinG81/SunSynk_HA_Integration).
- **Local**: straight from the inverter's Wi-Fi dongle on your network (Solarman V5, port 8899). No internet needed, so it keeps working during outages, and it can poll every few seconds.

The accessories follow the style of [homebridge-fronius-inverter-lights](https://github.com/longzheng/homebridge-fronius-inverter-lights).

## Accessories

| Accessory | Type | Meaning |
| --- | --- | --- |
| PV | light sensor | Solar generation, **lux = watts** |
| Load | light sensor | House consumption, lux = watts |
| Grid Import | light sensor | Power drawn from the grid, lux = watts |
| Battery Charging | light sensor | Charge rate, lux = watts |
| Battery Discharging | light sensor | Discharge rate, lux = watts |
| **Battery** | humidity sensor + battery | State of charge as a "64%" tile, with the HomeKit battery level, charging state and low-battery status |
| **Grid Down** | contact sensor | Opens when grid voltage drops below `gridDownVoltage` (default 100 V) |
| **Battery Low** | contact sensor | Opens when SOC drops below `batteryLowPercent` (default 20 %), with 2 % hysteresis |

Light sensors show a real number in the Home app and work as automation triggers ("when PV is above 3000 lux"). A zero reading is shown as the sensor minimum, 0.0001 lux. The two alert sensors suit notifications and automations ("when Grid Down opens, notify me / turn on the lamps"). There is no export accessory, as the system never feeds in.

If you prefer the old look, set `exposeAs` to `lightbulb` and the power values become lightbulbs whose brightness is a percentage of the matching `*MaxPower` setting. The battery tile does not change.

## Which mode?

| | Cloud | Local |
| --- | --- | --- |
| Needs | Portal e-mail, password, inverter serial | Dongle IP, dongle serial, inverter type |
| Refresh | About every 5 minutes | Every 30 s by default (minimum 10 s) |
| During a power or internet outage | Stale, as the cloud is unreachable | Keeps working while the dongle is powered |
| Grid Down sensor | Delayed by up to ~5 minutes | Near-immediate |

For the Grid Down sensor, **local mode is strongly recommended**.

### Cloud setup

Portal account with **MFA off**, `region` `inteless` for Deye or `sunsynk` for Sunsynk, and the inverter serial from the portal. The login token is cached in Homebridge's `persist` folder (token only, never the password, owner-readable), so restarts do not trigger a fresh login.

### Local setup

1. Find the dongle's IP in your router and give it a fixed address (DHCP reservation).
2. Read the dongle serial (digits) from its label. **Dongles whose serial starts with 26 refuse local connections**; use cloud mode for those.
3. Set `inverterModel`: `singlePhase` (SG01LP1, SG02LP1, SG03LP1, SG05LP1) or `threePhase` (SG04LP3).

Only one local client should talk to the dongle at a time, so do not run another local integration against it at the same time.

## Install on Homebridge in Docker (Sonoff iHost)

Copy `homebridge-deye-inverter-0.3.0.tgz` to the iHost, then:

```bash
docker cp homebridge-deye-inverter-0.3.0.tgz homebridge:/tmp/
docker exec -it homebridge sh -c "cd /homebridge && npm install --omit=dev /tmp/homebridge-deye-inverter-0.3.0.tgz"
docker restart homebridge
```

Replace `homebridge` with your container name from `docker ps`. The plugin then appears under **Plugins** in the Homebridge UI, with a settings form. For local mode the container must reach the dongle on your LAN; for cloud mode it needs outbound HTTPS to the portal.

## Configuration

Use the UI form, or `config.json`:

```json
{
  "platform": "DeyeInverter",
  "name": "Deye Inverter",
  "mode": "local",
  "host": "192.168.1.50",
  "loggerSerial": "2712345678",
  "inverterModel": "singlePhase",
  "exposeAs": "lightSensor",
  "battery": true,
  "batteryLowPercent": 20,
  "gridDownVoltage": 100
}
```

Cloud mode instead uses `"mode": "cloud"`, `"region"`, `"username"`, `"password"` and `"serial"`.

| Option | Default | Notes |
| --- | --- | --- |
| `exposeAs` | `lightSensor` | or `lightbulb`; only lightbulb mode uses `pvMaxPower`, `loadMaxPower`, `gridMaxPower` and `batteryMaxPower` (default 5000 W each) |
| `pollInterval` | 300 cloud / 30 local | Seconds. Minimums 60 / 10 |
| `batteryPowerSign` | `auto` | Cloud: positive = charging. Local: positive = discharging. Override if charge and discharge look swapped |
| `debug` | `false` | Logs the raw readings, useful when a value looks wrong |
| `port`, `slaveId` | 8899, 1 | Local mode, rarely need changing |

## Troubleshooting

- **Local: "Timed out" or "Connection closed"**: wrong IP, a dongle serial starting with 26, or another app holding the dongle's single connection.
- **Local: values wrong or zero**: check `inverterModel`, turn on `debug`, and compare the logged registers with your inverter's display. Some firmware reports power ten times too small.
- **Cloud: "Invalid login interface request"**: the portal changed its login signing; the fix lives in `login()` in `src/sources/cloud.ts`.
- **Grid Down sensor never changes in cloud mode**: the log warns once if the portal returns no grid voltage. Turn on `debug` to see the response.
- **Charge and discharge swapped**: set `batteryPowerSign`.

## Development

```bash
npm install
npm run lint
npm run build
npm test      # unit tests plus a mock dongle and mock cloud portal
npm pack
```

## Notes

The cloud API is unofficial and may change without notice. The local register maps follow the Home Assistant Solarman definitions for Deye hybrids. Your portal password lives in Homebridge's `config.json` in plain text, like any Homebridge plugin, so consider a dedicated portal account.
