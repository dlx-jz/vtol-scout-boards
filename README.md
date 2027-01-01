# VTOL Scout Boards

Open circuit boards for a solar-assisted VTOL drone: a Raspberry Pi CM5 computer board, a solar battery charger and an ArduPilot flight controller. They are being designed for the [VTOL Scout](https://github.com/dlx-jz/vtol-scout) airframe, a 3D-printed aircraft of about 15 kg that takes off vertically and cruises on a wing.

[![The VTOL Scout airframe turning through 360 degrees](docs/media/airframe-360.gif)](https://github.com/dlx-jz/vtol-scout)

<sub>The aircraft these boards are for: [VTOL Scout](https://github.com/dlx-jz/vtol-scout) rev G. Computer render.</sub>

> **Status: draft spec, nothing built yet.** There are no schematics or board files here so far. Parts, sizes and currents may change. Nothing here is tested or safe to fly.

## How it fits together

```mermaid
flowchart LR
  S[42 solar cells, about 24 V] --> B2[Board 2: solar charger]
  B2 <--> P[Battery packs, 12S, about 50 V]
  P --> M[Fuses and disconnect] --> E[Speed controllers and 5 motors]
  P --> B1[Board 1: CM5 computer]
  P --> R[Separate regulator] --> B3[Board 3: flight controller]
  B1 <-->|routes and flight data| B3
  B1 --- C[Network camera]
  B1 --- W[4G and Wi-Fi to home server]
  B3 --- G[GPS, compass, airspeed, 900 MHz backup radio]
  B3 -->|control signals| E
  B3 --> T[Wing, tail and rudder servos]
```

The boards are separate on purpose. The flight controller has its own processor and its own power, so a crash on the computer board should not stop the aircraft balancing or flying its stored route.

## The boards

| Board | Main parts | Target size | Status |
|---|---|---|---|
| **1. Computer** | Raspberry Pi CM5, 4G modem slot (Quectel EM06-A planned), SSD and AI module slots, camera network port and 12 V supply | 128 x 119 mm | Draft design done, not built |
| **2. Solar charger** | Step-up solar charger (24 V panels to a 50 V battery), fuses, battery monitor | 90 x 60 mm | Spec |
| **3. Flight controller** | STM32H743 processor, two motion sensors, barometer, motor and servo outputs, running [ArduPilot](https://ardupilot.org/) | 60 x 45 mm | Spec |

Motor power stays off these boards. The four lift motors and one pusher need bought fuses, a main disconnect and heavy wire, sized once the motors are chosen.

## Plan

- [ ] Agree the spec
- [ ] Board 1: schematic, layout, first boards, bench test
- [ ] Board 2: schematic, layout, review by someone experienced with lithium packs, bench test
- [ ] Board 3: schematic, layout, ArduPilot board definition, bench test
- [ ] Simulation, then tethered hover

First flights are planned on a proven, bought ArduPilot controller, not on board 3.

## Safety

- Lithium batteries can catch fire if charged wrongly. Do not build the charger from an untested design.
- A power or controller fault in hover means a crash. Bench-test with propellers off.
- Check your local drone rules before flying anything, and check that your carrier allows cellular use in the air.

## Help wanted

Spotted a mistake, or built something similar? Open an issue. Advice on 12S solar charging, CM5 carrier boards and custom ArduPilot hardware is especially welcome. A star helps others find it.

## Support

MIT licensed and free to use — no paywalls or sponsor-only parts. If this project helps you, [sponsor dlx-jz](https://github.com/sponsors/dlx-jz) to help cover filament, test hardware and maintenance time (when the Sponsor button is active). A star or a build report helps too.

## Licence

[MIT](LICENSE)
