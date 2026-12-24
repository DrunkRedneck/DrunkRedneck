# Firmware

Hub firmware. Structure (planned):
- src/can/ - per-inverter CAN driver and protocol
- src/sync/ - master/slave sync and current-sharing logic
- src/safety/ - watchdog, link-loss, fault handling
- test/ - host-side unit tests (portable C, no hardware)
