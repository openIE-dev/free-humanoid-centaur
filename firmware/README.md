# firmware/

Firmware HAL, behaviors, MathGround safety supervisor, and comms for Free Humanoid Centaur.

This directory will hold:

- **HAL layer.** The same hardware-abstraction-layer contract as the bipedal and wheeled siblings — sensor reads, motor commands, safety hooks, perception subscriptions. The centaur morphology adds per-leg-joint command primitives, per-wheel-foot velocity / brake primitives, per-leg IMU subscriptions, per-foot F/T subscriptions, and a mode-transition state-machine primitive.
- **Behavior tree (OpenLoco SkillGraphRuntime).** The six modes from [descriptor/free-humanoid-centaur.udd.json](../descriptor/free-humanoid-centaur.udd.json): `safe_pose`, `wheel_mode_drive`, `leg_mode_walk`, `leg_mode_trot`, `manipulation_static`, `mode_transition`.
- **MathGround safety supervisor.** Inherits the bipedal sibling's invariant set verbatim, adds five quadruped-base invariants:
  - **Slope tilt limit:** soft 25° / hard 30°. Violation → leg joints latched in pose, wheel-foot brakes latched, upper body to low-COM safe pose.
  - **Foot-fall validation:** swing foot must report ≥ 5 N normal force at planned touchdown + 200 ms tolerance, else recovery stance.
  - **Balance-margin hard-stop:** COM projection must remain inside the support polygon by ≥ 50 mm during leg-mode swings.
  - **Leg-collision avoidance:** swing trajectory must clear other legs' current poses.
  - **Mode-transition gate:** wheel ↔ leg transitions pass through `mode_transition` state with body IMU pitch/roll < 5° verified before completion. **No blended modes accepted.**
  See [ARCHITECTURE §2.6](../ARCHITECTURE.md#26-safety-supervisor) for the full statement.
- **Comms.** ROS 2 + CAN-FD + WiFi 6 + 5G + WebRTC + JANUS-receiver. Inherited from the wheeled sibling. See [ARCHITECTURE §2.11](../ARCHITECTURE.md#211-comms).
- **shoal-integration shim (dock-A).** Cartridge-swap protocol state machine; waste-hopper retrieval state machine; biology-reservoir handshake parser. Protocol-identical to the wheeled sibling's dock-B shim; deployment context is dock-A wetlands. See [ARCHITECTURE §2.9](../ARCHITECTURE.md#29-mission-integration-with-shoal-dock-a).

## Cross-references

- Architectural argument: [ARCHITECTURE §2.6 Safety supervisor](../ARCHITECTURE.md#26-safety-supervisor), [§2.8 Locomotion control](../ARCHITECTURE.md#28-locomotion-control--dual-mode), [§2.9 Mission integration](../ARCHITECTURE.md#29-mission-integration-with-shoal-dock-a), [§2.11 Comms](../ARCHITECTURE.md#211-comms)
- Inherited from bipedal sibling: [free-humanoid-platform/firmware/](../../free-humanoid-platform/firmware/)
- Inherited from wheeled sibling (shoal protocol shim, comms additions): [free-humanoid-wheeled/firmware/](../../free-humanoid-wheeled/firmware/)
- shoal protocol surface: [clean_fish/ARCHITECTURE.md §3.2 dock-A, §4 The protocols](../../clean_fish/ARCHITECTURE.md)
- Corpus shielding: [prior-art/INDEX.md Subsystem 6](../prior-art/INDEX.md#subsystem-6--safety-supervisor-with-quadruped-specific-invariants), [Subsystem 9](../prior-art/INDEX.md#subsystem-9--mission-integration-with-shoal-dock-a), [Subsystem 10](../prior-art/INDEX.md#subsystem-10--mode-transition-gate-centaur-specific)

## Open-tooling buildability

All firmware must build with open toolchains (GCC / Clang / cargo / etc.).

## Status

v0.1 scaffold. The MathGround integration shim with the five quadruped invariants and the shoal dock-A integration protocol stack are Phase 1 / Phase 2 deliverables. The mode-transition gate supervisor invariant is the highest-priority centaur-specific safety work.
