# CAN protocol (draft)

| Msg | Dir | Period | Purpose |
|-----|-----|--------|---------|
| HEARTBEAT | hub->inv | TBD | liveness + hub state |
| SETPOINT | hub->inv | TBD | P/Q or current share command |
| STATUS | inv->hub | TBD | state, V, I, temp, faults |
| FAULT | inv->hub | event | fault code |

IDs and scaling to be filled in from Sol-Ark spec.
