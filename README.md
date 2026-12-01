# Nori A3 Description

A URDF/xacro description of the **Nori A3** mobile manipulator, for simulation
and visualisation. Loads in Isaac Sim, MuJoCo, Gazebo, or anything that reads
URDF.

- Try it in a browser, nothing to install: <https://lab.norirobotics.com/nori/model>
- Docs: <https://docs.norirobotics.com/guide/a3>


## Layout

```
urdf/              the model (xacro; nori.urdf.xacro is the top level)
config/            per-link mass
meshes/visual/     simplified visual meshes
ros2_control/      hardware interface description
launch/  rviz/     visualisation
```

Expand it with `xacro urdf/nori.urdf.xacro`.

## Before you build on it

Read `NOTICE`. It states plainly what is measured and what is not — kinematics
are verified against hardware, masses are weighed and their total matches the
weighed robot, centres of mass and inertia come from CAD, and the lift's joint
limit is an operating ceiling rather than its stroke.

Three joints use `mimic` (the lift's middle stage and both geared grippers) and
are the most common import casualty. If the lift's middle section does not move
at half the top's rate, or a gripper's second finger stays still while the first
closes, the mimic did not survive the import.

## What changed in v0.2.0

The current A3 hardware revision (November 2026).

- Visual meshes are the production CAD, with hidden internal geometry removed
  (no visible difference; about 25% smaller).
- Arm segment lengths, shoulder spacing, casters and sensor mounts follow the
  new parts. The drive base (wheels and track) is unchanged.
- Per-link masses are weighed; centres of mass and inertia now come from CAD.
  The modelled total (22.9 kg) matches the weighed robot.

## License

CC BY-NC-SA 4.0 — free for research and simulation, share-alike, **not for
commercial use**. See `LICENSE`. Commercial enquiries: info@norirobotics.com
