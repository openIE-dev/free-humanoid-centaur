# electronics/

PCB pointers, power tree, and Joule SOM integration for Free Humanoid Centaur.

This directory will hold:

- **Power tree.** 3 kWh primary battery (three 1 kWh hot-swap modules at 48 V nominal) feeding a quadruped-base power-distribution PCB; 24 V and 12 V DC-DC rails for compute and sensors; isolated UPS bus (0.3 kWh, 24 V) for the safety supervisor and compute domains.
- **Joule SOM integration board.** Same as the bipedal and wheeled siblings — abstract-HAL-conforming carrier for Joule SOM as recommended-default. Alternatives (Jetson Orin, Pi 5 + Coral, Intel NUC) swap in at the same physical interface.
- **Drive controllers.** mjbots Moteus n1 per leg joint (12 controllers for the 12 leg joints) + per wheel-foot (4 controllers for the 4 wheel-feet) = 16 Moteus controllers on a single chassis CAN-FD bus, plus the upper-body CAN-FD bus inherited from the bipedal sibling.
- **Sensor breakouts.** Head-mounted lidar (IP67) mount + power, GPS module, 5G modem (mPCIe or M.2), JANUS acoustic-receiver, body tilt sensor, per-leg IMUs (4), per-foot 6-axis F/T sensors (4).
- **Charging interface.** 48 V DC charging input, locking connector. **No shore-power umbilical at dock-A** — the centaur charges from a transport vehicle, a portable solar / generator setup, or a sister dock-B at a municipal facility before mission deployment. See [ARCHITECTURE §2.10](../ARCHITECTURE.md#210-power).

## Cross-references

- Architectural argument: [ARCHITECTURE §2.5 Compute](../ARCHITECTURE.md#25-compute), [§2.10 Power](../ARCHITECTURE.md#210-power), [§2.11 Comms](../ARCHITECTURE.md#211-comms)
- Inherited from bipedal sibling: [free-humanoid-platform/electronics/](../../free-humanoid-platform/electronics/)
- Inherited from wheeled sibling (hot-swap commons interface): [free-humanoid-wheeled/electronics/](../../free-humanoid-wheeled/electronics/)
- Corpus shielding: [prior-art/INDEX.md Subsystems 5, 8](../prior-art/INDEX.md#subsystem-5--sensing)

## Open-tooling buildability

Per [CONTRIBUTING.md](../CONTRIBUTING.md): all PCB layouts must be readable in KiCad. Closed-tool-only contributions do not meet the open-everything principle.

## Status

v0.1 scaffold. Detailed PCB layouts are Phase 1 / Phase 2 deliverables.
