# descriptor/

The OpenLoco UDD descriptor is the source of truth for this morphology. Everything else — URDF for ROS 2, MJCF for MuJoCo, STL meshes, BOM, assembly instructions — falls out of [`free-humanoid-centaur.udd.json`](free-humanoid-centaur.udd.json) through the OpenLoco compiler.

## Structure

The descriptor at v0.1 contains:

- **`meta`**: morphology family is `humanoid_quadruped`, with `alias: centaur`. Parallel naming with the siblings (`humanoid_bipedal`, `humanoid_wheeled`) is the canonical machine-readable form; the human-facing name is the mythological anchor `centaur`. See [ARCHITECTURE §3](../ARCHITECTURE.md#3-the-descriptor) for the naming-choice argument. `corpus_anchors` enumerates the 23 corpus entries that shield the platform's load-bearing decisions. `siblings` cross-references the bipedal and wheeled sibling descriptors and the shoal architecture document.
- **`robot.links`**: 21 base links (chassis + 3 battery modules + 4 legs × 4 links per leg) + 21 upper-body links inherited verbatim from the bipedal sibling. Each upper-body link carries an `_metadata.inherited_from: "free-humanoid-platform"` tag so the inheritance is traceable.
- **`robot.joints`**: 12 base leg joints (4 legs × {hip_yaw, hip_pitch, knee_pitch}) + 4 wheel-foot continuous joints + 3 battery-module fixed joints + 1 chassis-to-pelvis fixed joint, plus 23 upper-body joints inherited verbatim. The bipedal `pelvis` becomes the child of `CHASSIS_to_pelvis` rather than a free root link.
- **`robot.actuator_slots`**: 16 base slots (12 cycloidal-reducer leg joints + 4 QDD wheel-feet) + 19 upper-body slots inherited.
- **`robot.modes`**: 6 modes — `safe_pose`, `wheel_mode_drive`, `leg_mode_walk`, `leg_mode_trot`, `manipulation_static`, `mode_transition`. Each annotated with corpus citations and shoal-integration cross-references where applicable.

## Compiling through OpenLoco

```sh
# from an OpenLoco checkout
cargo run -- validate /path/to/free-humanoid-centaur.udd.json
cargo run -- generate /path/to/free-humanoid-centaur.udd.json --all --output-dir out/
cargo run -- bake /path/to/free-humanoid-centaur.udd.json --output-dir out/meshes/
```

## Status

Mass and inertia values are scaffold placeholders. Iterating to physical-build accuracy is gated on the architectural-call resolution (cycloidal vs. harmonic-drive at the leg joints, wheel-foot diameter, per-leg battery distribution — see [ARCHITECTURE §2.2](../ARCHITECTURE.md#22-quadruped-base--the-morphology-distinguishing-subsystem)).

The descriptor is licensed CC0 1.0 — see [../LICENSE-DATA](../LICENSE-DATA).
