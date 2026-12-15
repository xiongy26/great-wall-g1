# Third-Party Notices

This project (the Great Wall / Badaling page code and scene built for it)
is distributed under the MIT License — see [LICENSE](LICENSE).
The components below are included, embedded, or loaded at runtime under
their own licenses. Full license texts for the redistributed components
are in [licenses/](licenses/).

## Embedded / redistributed in this repository

| Component | What is used here | License | License file |
|---|---|---|---|
| G1 locomotion policy weights (`model_33800`, exported ONNX actor) from [aidana-burabayeva/g1-humanoid-locomotion](https://github.com/aidana-burabayeva/g1-humanoid-locomotion) | Actor weights embedded (base64) in `index.html` (`POLICY_B64`); observation normalizer statistics and architecture (283→512→256→128→29 MLP) come from the same export | Apache License 2.0 | [licenses/Apache-2.0-aidana.txt](licenses/Apache-2.0-aidana.txt) |
| Unitree G1 robot model files (STL meshes in `meshes/`, decimated from the originals; joint/link structure) from Unitree Robotics (`unitree_mujoco` / `unitree_rl_mjlab`) | Robot appearance meshes; link inertials and joint definitions used to assemble the MuJoCo model in `index.html` | BSD 3-Clause License | [licenses/Unitree-BSD-3-Clause.txt](licenses/Unitree-BSD-3-Clause.txt) |

## Robot model configuration

- The G1 MJCF assembly (capsule collision geoms, foot capsules,
  actuator stiffness/damping/armature/effort values) follows the
  Unitree G1 configuration of [MuJoCo Lab (mjlab)](https://github.com/mujocolab/mjlab)
  / `unitree_rl_mjlab` (Apache License 2.0), pinned to the values in the
  policy's `deploy_cfg` where applicable.
- One deliberate deviation: robot self-collision is disabled
  (`contype=0` on robot collision geoms, mjlab's
  `FULL_COLLISION_WITHOUT_SELF` preset), because in classic MuJoCo the
  capsule self-contacts destabilize this policy's gait (see README).

## Loaded at runtime from CDN (not redistributed here)

| Component | How it is used | License |
|---|---|---|
| [Three.js](https://threejs.org/) 0.160.0 | Scene rendering, via jsDelivr ES module | MIT |
| [MuJoCo](https://mujoco.org/) WebAssembly (`@mujoco/mujoco` 4.1.0) | Rigid-body physics in the browser, via jsDelivr ES module | Apache License 2.0 |

## Notes

- The policy checkpoint is a *simulation-only* research artifact: its
  authors state it has not been run on a physical G1 robot. Use the
  same caution in this page — results shown are simulation results.
- Unitree name/logo watermarks visible on robot meshes are part of the
  original model files and fall under the BSD license terms above.
