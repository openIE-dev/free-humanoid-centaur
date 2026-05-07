# sim/

MuJoCo, Gazebo, and Drake simulation model pointers for Free Humanoid Centaur.

This directory will hold:

- **MuJoCo / MJX model.** Compiled from [descriptor/free-humanoid-centaur.udd.json](../descriptor/free-humanoid-centaur.udd.json) by the OpenLoco compiler. The reference simulation environment for both wheel-mode skid-steer MPC and leg-mode model-based MPC + RL perceptive policy development.
- **Gazebo model.** For ROS 2 stack integration and lidar / GPS / 5G simulation. Compiled from the same UDD descriptor.
- **Drake model.** For higher-fidelity contact and manipulation simulation, particularly for cartridge-swap and waste-hopper retrieval.
- **Test scenes.** Mock dock-A fiducial layouts (autonomous benthic dock in a simulated wetland), curb-edge environments, slope-tilt scenarios, simulated stair / rough-terrain scenes, mode-transition test rigs, simulated shoal-fleet work-order streams.
- **Wetland-substrate simulation models.** Sinkage models for representative wetland soils, shielded by domain literature; novel original engineering as part of the Phase 1 → Phase 2 bridge.

## Cross-references

- Architectural argument: [ARCHITECTURE §3 The descriptor](../ARCHITECTURE.md#3-the-descriptor), [§6 Roadmap Phase 1](../ARCHITECTURE.md#6-roadmap)
- Inherited from bipedal sibling: [free-humanoid-platform/sim/](../../free-humanoid-platform/sim/)
- Inherited from wheeled sibling (dock-mock scene pattern): [free-humanoid-wheeled/sim/](../../free-humanoid-wheeled/sim/)

## Compiling models from the descriptor

```sh
cargo run -- generate /path/to/free-humanoid-centaur.udd.json --all --output-dir out/
# produces:
#   out/free-humanoid-centaur.urdf  (ROS 2 / Gazebo)
#   out/free-humanoid-centaur.xml   (MJCF for MuJoCo / MJX)
#   out/meshes/*.stl                (one per unique mesh hash)
```

## Status

v0.1 scaffold. MuJoCo model with wheel-mode and leg-mode controllers + dock-A mock scene + wetland-substrate models are Phase 1 deliverables.
