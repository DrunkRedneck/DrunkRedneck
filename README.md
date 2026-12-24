# Parallel Inverter Hub

Multi-inverter hub for Sol-Ark 60K-class inverters. The hub is the CAN master; each inverter is a slave on its own CAN link.

## Layout
- firmware/ - hub firmware (MCU target TBD)
- hardware/ - schematics, PCB, BOM
- sim/ - converter / paralleling simulations
- docs/ - architecture, CAN protocol, test plans
- .buildkite/ - CI pipeline

> Keep this repo private. Sol-Ark CAN data and firmware details are proprietary.
