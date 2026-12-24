# Architecture

## Roles
- Hub: CAN master. Sets power/current-share commands, owns system state machine.
- Inverters (1..N): slaves, one dedicated CAN link each.

## Open questions
- MCU part number and clock/peripherals
- CAN bit rate, framing (11/29-bit), heartbeat period
- Sync method: command-only vs. hub-distributed phase/timing reference
- Fault behavior on lost CAN link (fail-safe, droop fallback)
- Max inverter count (Sol-Ark 60K supports up to 10 in parallel)
