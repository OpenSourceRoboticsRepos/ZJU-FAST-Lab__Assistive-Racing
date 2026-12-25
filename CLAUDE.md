# CLAUDE.md

## What this is

Assistive-Racing (Zhong, Zhao, Wang, Xu, Xu, Gao, "A Trajectory-based Flight Assistive System for Novice Pilots in
Drone Racing Scenario", ICRA 2024): shared control for drone racing. The pilot's stick commands are followed only as
far as a corridor and a time-optimal reference trajectory allow. ROS 1 Noetic, C++14, CPU only. Includes a quadrotor
simulator, so no hardware is needed except a joystick.

## Layout (`src/` is a catkin workspace source folder)

- `map_generator/` - `offline_map` (`src/offline_generator.cpp`): reads `plan_manage/pcd/globalmap.pcd` and
  `plan_manage/config/gate.yaml`, optimises the reference trajectory (MINCO, limits in `config/global_params.yaml`),
  builds the corridors (DecompROS) and writes four `.bin` files to `plan_manage/offlines/`.
- `plan_manage/` - `plan_manage` (`src/plan_manage.cpp`): 20 Hz replanning of position, progress along the reference
  and yaw; `fake_circle_node`: publishes the next gate on `/circle_odom`. Parameters in `config/planner_params.yaml`,
  course in `config/gate.yaml` (17 way-points; `special_gate_index` marks the ones that are not real gates).
- `traj_opt/` - optimisers: `global_traj_opt.cc` (offline), `uniform_minco_progress.cc` (online, intention + progress +
  corridor), `lc_yaw_traj_opt_varied.cc` (yaw), `uniform_minco_emergency.cc` (stop after the finish).
- `plan_assist/` - RC channels to velocity command (`RC.cpp`), corridor queries, polynomial tools.
- `uav_simulator/` - quadrotor and SO(3) controller nodelets, `joy_to_mavros` (`/joy` to RC channels, one YAML per
  joystick), `odom_visualization`.
- `uav_utils/` - messages, `traj_server` (samples the trajectory into `/position_cmd`), DecompROS, RViz plugins.

## Build / run (upstream)

```bash
catkin_make                                         # in the repository root
mkdir -p src/plan_manage/offlines                   # not in the repository, and not created by the generator
roslaunch map_generator offline_generate.launch     # stop it after "Finish writing map clouds to binary"
roslaunch plan_manage test.launch                   # RViz, needs a joystick; channel 5 starts the flight
```

`rhoTup` (`traj_opt/include/traj_opt/config.hpp`) is used by the online optimiser but is in no YAML file and has no
default. Set it (`<param name="rhoTup" value="0.0"/>` in the `plan_manage` node); otherwise the planner aborts in part
of the starts. Undeclared dependency: octomap (`ros-noetic-octomap`).

## Docker (replication)

- `Dockerfile` (`osrf/ros:noetic-desktop-focal`): installs the dependencies from packages.ros.org, builds the
  workspace in `/catkin_ws`, runs as user `racer`.
- `docker/run_demo.sh` (default command): offline step, flights, evaluation.
- `docker/flight_headless.launch`: `test.launch` without RViz, `odom_visualization` and `joy_node`, plus
  `rhoTup` = 0; `assist:=false`
  sets the corridor and progress weights to zero (our ablation, not an option of the authors).
- `docker/sim_pilot.py`: **stand-in** for joystick and person. Steers straight at the next gate with delay and noise.
- `docker/evaluate.py`: checks the offline files and the recorded flights, prints each criterion; the exit code covers only the working parts (`STRICT=1`: all). Default pilots: 1 and 5.

```bash
docker build -t osrr/zju-fast-lab__assistive-racing:demo .
docker run --rm --cpus=2 osrr/zju-fast-lab__assistive-racing:demo
docker run --rm --cpus=2 -v <out>:/out -e RACING_OUT=/out -e PILOTS="1 3" osrr/zju-fast-lab__assistive-racing:demo
```
