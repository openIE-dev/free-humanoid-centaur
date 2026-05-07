# sim/

MuJoCo, Gazebo, and Drake simulation model pointers for Free Humanoid Centaur.

This directory will hold:

- **MuJoCo / MJX model.** Compiled from [descriptor/free-humanoid-centaur.udd.json](../descriptor/free-humanoid-centaur.udd.json) by the OpenLoco compiler. The reference simulation environment for both wheel-mode skid-steer MPC and leg-mode model-based MPC + RL perceptive policy development.
- **[Genesis](https://github.com/Genesis-Embodied-AI/Genesis) model.** Secondary GPU-parallelized simulator; the open-source unified-multi-physics engine (rigid + soft + MPM + FEM + fluid) released December 2024 by a CMU/Stanford/MIT/Tsinghua/Peking/ETH/UMD academic collaboration. Apache-2.0. 43M FPS rigid-body simulation on a single RTX 4090; differentiable simulation for gradient-based policy optimization. URDF/MJCF interoperable, so the same descriptor compiles in without modification. Particularly relevant here: Genesis's MPM and fluid backends model wetland-substrate sinkage and partially-submerged contact for dock-A mode-transition training in ways the rigid-body backends below cannot. Use for sim-to-real-at-scale RL training of leg-mode perceptive policies and wetland-substrate locomotion. Corpus citation: [`genesis-embodied-ai-simulator`](https://github.com/openIE-dev/free-humanoid-corpus/blob/main/contention_packets/control-sim-to-real.html).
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
