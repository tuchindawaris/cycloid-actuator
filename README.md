# 31:1 Cycloid Prototype

A compact cycloidal actuator for robot arms.

## Demos

| Proprioceptivity: stopping on a blueberry | Actuation: curling 3 gallons of water at 14.25 in, ~40 N·m |
|---|---|
| [![Actuator stopping on a blueberry](videos/blueberry.gif)](videos/blueberry.mp4) | [![Actuator curling 3 gallons of water](videos/water-curl.gif)](videos/water-curl.mp4) |

## Specifications

### Actuator

| Item | Value |
|---|---|
| Total mass | 1.6 kg |
| Size | Ø98 × 93 mm |
| Supply | 24 V |
| Peak torque tested | 49.5 N·m |
| Torque per amp | 2.4 N·m/A |
| No-load speed | 40 rpm @ 24 V |
| Breakaway | 0.21 A |
| Interface | EtherCAT, CiA 402 |
| Cable through-hole | Ø10 mm |

### Gearbox

| Item | Value |
|---|---|
| Type | Cycloid (tool steel) |
| Reduction ratio | 31:1 |
| Efficiency | 81% (lifting, 15–28 N·m) |
| Backlash | ~6 arcmin |
| Output encoder | MPS MA600, 0.33 arcmin resolution |

### Motor

| Item | Value |
|---|---|
| Type | Inrunner BLDC, KV85, 14 pole pairs |
| Phase R / L | 105.4 mΩ / 93.6 µH |
| Motor encoder | MPS MA600 |
| Temperature sensor | Integrated |
