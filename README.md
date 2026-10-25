# matterjs-solar-inverter

A [matter.js](https://github.com/project-chip/matter.js) simulator of a solar inverter with a PV string and a home battery, for developing energy managers. It publishes **Device Energy Management** forecasts for solar generation and for battery charging and discharging. Solar output, battery charge and house load can be changed from the UI.

It is one of four simulators that also include [matterjs-dishwasher](https://github.com/tomasmcguinness/matterjs-dishwasher), [matterjs-washing-machine](https://github.com/tomasmcguinness/matterjs-washing-machine) and [matterjs-heat-pump](https://github.com/tomasmcguinness/matterjs-heat-pump). They are built to work with [matter-js-energy-manager](https://github.com/tomasmcguinness/matter-js-energy-manager).

## Running

Requires Node.js 20.19+ or 22.13+ (required by matter.js).

```bash
npm install
npm run dev
```

Open the UI at `http://localhost:8001`. Every asset (Bootstrap, socket.io and the QR code renderer) is served from `node_modules`, so the UI works with no internet connection.

| Setting | Default | Environment variable |
|---|---|---|
| Web UI port | 8001 | `WEB_PORT` |
| Matter port | 5544 | `MATTER_PORT` |
| Storage | `./.matter-storage` | `MATTER_STORAGE_PATH` |
| Log level | `info` | `MATTER_LOG_LEVEL` |

`npm run build` compiles to `dist/`, and `npm start` runs the compiled build.

## Commissioning

| | |
|---|---|
| Manual pairing code | `3497-041-2336` |
| QR payload | `MT:4CT914QI14-C1648G00` |
| Passcode / discriminator | `20202024` / `3844` |
| Vendor / product ID | `0xFFF1` (test vendor) / `0x8004` |

The **Settings** tab shows the QR code and the fabrics the device belongs to. It has two actions:

- **Open commissioning window** opens a window so another controller can join.
- **Factory reset** erases all fabrics, Matter storage and simulator settings, then restarts the node uncommissioned.

## Conventions

- **Power sign:** Electrical Power Measurement `activePower` is positive when the device consumes power and negative when it produces it. Units are mW, mV and mA.
- **Time:** matter.js takes epoch-s values (forecast start/end and `requestedStartTime`) as **Unix seconds** and converts them to the Matter epoch on the wire. Controllers built on matter.js should send Unix seconds too.
- **Forecast size:** forecasts have at most 10 slots, the limit in the Matter specification.

## Endpoints

| Endpoint | Device types | Clusters |
|---|---|---|
| 1 | Solar Power (0x0017) + Power Source (0x0011) + Electrical Sensor (0x0510) + Device Energy Management (0x050D) | Identify, Power Source (Wired AC), Electrical Power Measurement (AC output, **negative** while generating), Electrical Energy Measurement (exported), Power Topology (Tree), Device Energy Management (PowerForecastReporting, `esaType` SolarPv), Device Energy Management Mode |
| 2, child of 1 | Electrical Sensor (0x0510), the PV string | Electrical Power Measurement (DC), Power Topology, User Label |
| 3, child of 1 | Battery Storage (0x0018) + Power Source (0x0011) + Electrical Sensor (0x0510) + Device Energy Management (0x050D) | Identify, Power Source (Battery, Rechargeable: `batPercentRemaining`, `batChargeState`, `batChargeLevel`), Electrical Power Measurement (**positive** while charging, **negative** while discharging), Electrical Energy Measurement (imported = charged, exported = discharged), Power Topology, Device Energy Management (PowerForecastReporting, `esaType` BatteryStorage), Device Energy Management Mode |

This matches the layout matter-esp32-home-energy-manager looks for: a Solar Power endpoint whose child with a Power Source is the battery, and whose other Electrical Sensor child is a PV string.

## Model

- **Array:** 5 kW peak. The clear-sky curve is `sin^1.5` between 07:00 and 19:00 local time.
- **Solar output:** follows the sun curve by default. Moving the *Solar generation* slider switches to manual output and records a **cloud factor** (manual ÷ clear sky), which then scales the forecast.
- **Battery:** 10 kWh with a 3 kW maximum rate. It charges from surplus solar and covers any deficit against the house load, staying between 5 % and 100 %. Its state of charge can be set with a slider.
- **House load:** a slider, 400 W by default. Grid power = house − solar + battery, where positive means import.
- **Simulation speed:** speeds up battery charging and discharging. Solar always follows the real time of day.

## Forecasts

Both forecasts cover 24 hours from the start of the current hour, merged to the 10-slot limit. They are republished with reason `InternalOptimization` when a slider changes, every hour and every 15 minutes.

- **Solar (endpoint 1):** hourly clear-sky generation × cloud factor, as negative power.
- **Battery (endpoint 3):** an hour-by-hour projection of the battery against the solar forecast and house load. Positive is charging, negative is discharging, and min/max is ±3 kW.

## UI

- **Main tab:**
  - an outline drawing of the sun, panel, inverter, battery, house and grid pylon: the sun's rays show while generating, the battery level fills to its charge, and dashes move along each line in the direction power flows;
  - sliders for solar output, battery charge and house load;
  - live power flows;
  - both forecasts.
- **Settings tab:** commissioning, simulation speed and factory reset.

## Project layout

```
src/
  main.ts               boots the simulator, Matter node and web server
  sim/solar.ts          sun curve, battery model, power flows and forecasts
  matter/device.ts      endpoints and the bridge from the model to Matter state
  shared/               forecast builder, energy clusters, commissioning, node setup, settings (shared with the sibling simulators)
  web/server.ts         Express and socket.io UI server
public/                 index.html (drawing and controls), app.js, common.js (Settings tab, charts), style.css
```
