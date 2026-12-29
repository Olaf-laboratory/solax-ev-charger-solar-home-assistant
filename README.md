# SolaX EV charger (X3-HAC) – smart solar & off-peak charging for Home Assistant

Charge your EV **from solar surplus**, **in the cheap off-peak tariff**, or **right now** – with a
**SolaX X3-HAC** charger, a **SolaX hybrid inverter with a home battery** and Home Assistant.
No cloud, no extra hardware: three importable **blueprints** + one helper **package**.
Running at my home since November 2026 (Škoda Enyaq, SolaX X3-HAC-11P, SolaX hybrid inverter + 11.5 kWh battery).

> ⚠️ **Charging from solar surplus (export) is not tested yet.** The system was installed in November – since then
> there was never a real PV surplus. Off-peak charging, "Now", targets, alerts and the power split logic run daily;
> the solar part (Green mode) will be confirmed / fixed in spring. Feedback from sunny countries welcome!

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* **5 modes:** Manual · Solar only · Off-peak only · Solar + off-peak top-up · Now (full power)
* **3 targets:** the car's own limit · target % (written into the car if it has a limit entity) · target kWh
* **Home battery first:** solar charging starts only above a home-battery SoC and pauses below another one
  (hysteresis), so the car never empties the house battery
* **Night + daytime off-peak** windows (e.g. Czech HDO D25d/D56d); in the daytime window the car charges from the
  sun when there is real surplus (PV − house load without the charger), otherwise from the grid
* **Split power home battery + EV** (optional): when the battery charges from the grid in off-peak, it gets only
  the current it needs to be full by the end of the window – the rest goes to the car, so the charger's main
  breaker limit does not stop the car
* **Test mode:** with *control by HA (live)* OFF everything only writes **what it would do and why** – switch it on
  when you are happy
* **Problem alerts:** charger fault, charger did not accept the mode, morning reminder of a locked cable –
  never at night
* Each automation is the **only writer** of its entity (charger mode / battery current) – no fighting automations


## What it looks like
![Dashboard card – illustration](docs/ha-card.png)
*Illustration of the included dashboard card with example values: one tap to override the charger mode, plus the
chosen mode, output and the human-readable reason why.*

![Real night off-peak charge](docs/ha-night-charge.png)
*Real data from my installation, 23 December, controlled by my own automation – the one these blueprints were
ported from (same decision logic, verified on 16 scenarios; the blueprints themselves are not tested in a live run yet).
At off-peak start the charger went to **Fast**, the car charged 72 → 80 % and went back to **Stop** at the car
limit. The home battery was charging from the grid at the same time and the charger power dropped to ~7 kW.*
## Requirements
* SolaX **X3-HAC** (G2) charger in Home Assistant via **[solax_modbus](https://github.com/wills106/homeassistant-solax-modbus)**
  (plugin *solax_ev_charger*, Modbus TCP, port 502) – entities `select …_charger_use_mode`, `sensor …_run_mode`,
  `…_charge_power_total`, `…_charge_added`, `…_fault_code`
* SolaX hybrid inverter in HA (solax_modbus): PV power, house load, battery SoC
  (+ `number …_battery_charge_max_current` for the power split)
* An **off-peak entity** that is ON during the cheap tariff (HDO signal, schedule helper, input_boolean…)
* Optional: car integration with battery SoC, charge limit, charging state

## Wiring – inverter ⇄ charger (RS485)
![RS485 wiring](docs/rs485-wiring.png)

* Straight cable **pin 4 ↔ 4, pin 5 ↔ 5** (one twisted pair) between the inverter **COM** port and the charger **COM1**.
* On the **inverter display** (not in the app – the app returned "Setting failed" for me):
  Advanced → Modbus → **Function Control = EV Charger**, **Baud = 9600** (mine was 19200 and nothing worked),
  **EV Charger Address = 70**.
* The charger then switches its meter setting to **External Meter** by itself. Check in HA that
  `…_ev_charger_communication_state` (inverter) = *Connected* and the charger's grid power matches the inverter.
* Set **Main Breaker Limit** (your main breaker, e.g. 25 A) in the SolaX app – the charger did not keep a value
  written over Modbus.

## Installation
1. **Helpers:** copy [`packages/ev_charging.yaml`](packages/ev_charging.yaml) to `/config/packages/` and add to
   `configuration.yaml` (if not there yet):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
   Restart Home Assistant. Set the start/pause home battery % (e.g. 90 / 80).
2. **Blueprints** – import with one click:

   | Blueprint | Import |
   |---|---|
   | Smart charging (main) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant/main/blueprints/automation/olaf/ev_charging_control.yaml) |
   | Problem alerts | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant/main/blueprints/automation/olaf/ev_charging_alerts.yaml) |
   | Split power battery + EV (optional) | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant/main/blueprints/automation/olaf/ev_battery_power_split.yaml) |

3. Create an automation from each blueprint and pick your entities.
4. Add the [dashboard card](dashboard/ev-charging-card.yaml) (replace `charger_…` with your entity names).
5. Watch **"EV charging – output / reason"** for a day in test mode. When it decides right, switch
   **"EV charging – control by HA (live)"** ON.

## How the decision works
| Situation | Charger mode |
|---|---|
| Mode *Manual* | not touched |
| Car not connected | Stop |
| Target reached (%, kWh) | Stop – or keeps Fast/Green while the car finishes by **its own** limit (see below) |
| *Now* | Fast |
| Night off-peak (*Off-peak only*, *Solar + off-peak*) | Fast |
| Daytime off-peak (if allowed) | Green when surplus ≥ start W and home battery ≥ start % (hold down to hold W / pause %), otherwise Fast |
| Sun up (*Solar only*, *Solar + off-peak*) | Green when home battery ≥ start %, keeps Green down to pause %, otherwise Stop |
| Otherwise | Stop (waiting for the sun / off-peak) |

In **Green** the charger itself follows the surplus measured by the inverter (it can also switch to 1 phase –
"Auto phase switching" in the app, works only in Green, from about 1.4 kW).

## Lessons learned (read this!)
* **Locked cable:** when the charger stops the session (Stop), some cars (my Enyaq) treat it as an *interrupted*
  charge and keep the cable **locked**. So the blueprint prefers to let the car stop by its **own charge limit**:
  it writes the target into the car (if you give it the limit entity) and, when the car is at the target and still
  finishing, it does not send Stop. Lowering the car limit *during* charging did **not** unlock the cable on my
  car – if the cable stays locked, unlock the car with the key (the alert blueprint reminds you in the morning).
* **Main breaker limit:** with the home battery charging from the grid (≈ 6 kW) + house load, the charger hit its
  25 A main breaker limit and stopped the car – that is what the split-power blueprint solves.
* **Daytime off-peak + "sun above horizon"** is not enough – on a grey afternoon the car charged in Green from
  262 W. The blueprint uses the **real surplus** instead.

## Not tested yet
* **Charging from solar surplus / export (Green mode) – not tested yet**, no real surplus since installation
  (November). Especially with the inverter export limit set to **0 W** (zero export) it is not clear whether the
  charger sees any surplus at all. Will be updated after the first sunny days.
* Whether the inverter's *Force Charge* respects a lowered *battery charge max current* (split power) – the
  calculation is verified, the inverter reaction not yet.

## Troubleshooting
* **Output changes but the charger does not follow** – check *control by HA (live)*, and that the charger accepts
  Modbus writes (alert "did not accept the mode" after 5 min).
* **Charger stops shortly when a big load starts** – that is the main breaker limit working; it resumes by itself.
* **Car not connected although it is** – check the run-mode states of your charger firmware
  (`Available` = nothing plugged in).

## ⚠️ Safety & disclaimer
* The charger and inverter are on **400 V / 230 V** – RS485 wiring only with everything switched off, by a
  qualified person.
* Automations can start charging at times you do not expect – test in test mode first. **At your own risk.**
* Not affiliated with SolaX Power. "SolaX" is a trademark of its owner, used only to describe compatibility.

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [beko-freezer-panel-esphome](https://github.com/Olaf-laboratory/beko-freezer-panel-esphome) – Beko freezer – display panel sniffer + door contact
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [gas-meter-pulse-counter-esphome](https://github.com/Olaf-laboratory/gas-meter-pulse-counter-esphome) – Gas meter pulse counter, reading stored in flash
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
