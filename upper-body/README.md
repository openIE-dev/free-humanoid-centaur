# upper-body/

Upper-body subsystems for Free Humanoid Centaur. **Inherits verbatim from [free-humanoid-platform](../../free-humanoid-platform/)**, the bipedal sibling. This directory exists to (a) document the inheritance, (b) hold any centaur-morphology-specific deviations from the bipedal upper body (currently: head-mounted lidar addition only), and (c) cross-reference the bipedal sibling's authoritative documentation.

## What's inherited

| Subsystem | Bipedal sibling location | What we take |
|---|---|---|
| Torso, arms, hands, head | [`free-humanoid-platform/chassis/`](../../free-humanoid-platform/chassis/) | The 21-DoF upper body kinematic topology and structural design |
| Actuators | [`free-humanoid-platform/actuators/`](../../free-humanoid-platform/actuators/) | Hybrid distribution: harmonic-drive at shoulder/elbow, tendon at wrist/hand, QDD at neck/waist |
| Hand | [`free-humanoid-platform/chassis/hand-v0.1-*`](../../free-humanoid-platform/chassis/) | Underactuated 5-finger synergy hand with v0.1 vendor-pinned BOM |
| Sensing (head, IMUs, F/T, GelSight) | [`free-humanoid-platform/electronics/`](../../free-humanoid-platform/electronics/) | Stereo camera, IMU at every link, force-torque at wrists, GelSight tactile fingertips |

## Centaur-morphology-specific deviations

**Head adds 16-channel rotating lidar (IP67).** The bipedal sibling's head carries stereo cameras only. The centaur's head additionally carries a Velodyne VLP-16-class or Ouster OS0-class 16-channel rotating lidar with an IP67 enclosure for outdoor / wetland deployment. The lidar mass (~1.0 kg) is added to the head link, raising the head mass from the bipedal's 3.5 kg to 4.5 kg.

**Upper-body environmental sealing.** All outdoor-deployed components on the upper body are bumped from the bipedal's indoor-rated enclosures to IP67-rated outdoor variants. Approximate mass impact: +5 kg distributed across torso, arms, head. This is the source of the upper-body mass increase from the bipedal's 50 kg to the centaur's 60 kg.

**Ruggedized cabling at the chassis-to-pelvis interface.** No DoF impact; mechanical interface only. The cable bundle from the chassis's compute and power buses to the upper body must tolerate the dynamic loading of leg-mode locomotion (more vibration than the bipedal sibling's static-stand-during-manipulation envelope).

## Cross-references

- Architectural argument (this morphology): [ARCHITECTURE §2.3 Upper body](../ARCHITECTURE.md#23-upper-body), [§2.4 Sensing additions](../ARCHITECTURE.md#24-sensing-additions-over-the-bipedal-sibling)
- Architectural argument (canonical bipedal statement): [free-humanoid-platform/ARCHITECTURE.md §2.4–§2.10](../../free-humanoid-platform/ARCHITECTURE.md#24-actuators)
- Corpus shielding: [prior-art/INDEX.md Subsystems 3, 4, 5](../prior-art/INDEX.md#subsystem-3--upper-body-kinematic-topology)
- Descriptor encoding: [descriptor/free-humanoid-centaur.udd.json](../descriptor/free-humanoid-centaur.udd.json) — every upper-body link and joint carries `_metadata.inherited_from: "free-humanoid-platform"`.

## Status

v0.1 scaffold. The inheritance-by-reference approach means this subsystem's status tracks the bipedal sibling's; see [free-humanoid-platform/README.md](../../free-humanoid-platform/README.md) for current state. The IP67 outdoor-sealing variant of the upper body is centaur-specific original engineering for Phase 2 / Phase 3.
