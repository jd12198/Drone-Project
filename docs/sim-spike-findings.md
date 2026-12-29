# Simulation spike findings: PX4 SITL

- Assignment: `handoffs/inbound-001.md` (r001)
- Test date: 2026-12-29 (UTC, from PX4 log names)
- Result: **PASS.** PX4 v1.18.0 SITL completed a scripted arm / takeoff / hover / land cycle twice in a row with no manual input during flight.
- Simulator tested: SIH, the simulator built into PX4. Gazebo was not tested.

Labels: **SOURCED** means observed in this test or stated in the cited document. **ESTIMATE** means judgement, not measured. Lengths are in mm.

## Verified facts

Everything in this section is SOURCED. The owner ran the commands on the test host and returned the terminal output, which this section is based on.

### Environment

| Item | Value |
| --- | --- |
| Host OS | Ubuntu 26.04.1 LTS, x86_64, kernel 7.0.0-48-generic |
| Host hardware | Intel Core i7-12700, 20 threads, 45 GiB RAM |
| Docker | 29.1.3 |
| PX4 | 1.18.0, confirmed over MAVLink (`AUTOPILOT_VERSION`) |
| PX4 image | `px4io/px4-sitl:v1.18.0`, digest `sha256:2d6aedd3dd89f238b08afc64bcbbcba9150e579549f342e405a8279a4a175c13` |
| Vehicle model | `sihsim_quadx` (quadrotor X, `SYS_AUTOSTART=10040`) |
| Test client | Python 3.12.16, pymavlink 2.4.50, in `python:3.12-slim`, digest `sha256:df5f432ededef71dda688441d1e57f631b2427541ac6cce5cf65da41745d3f76` |

### Install method

Official pre-built container, following the PX4 "Pre-built SITL Packages" page [1]. PX4 was not built from source and not installed natively. No paid component was needed.

### Commands

```sh
sudo docker pull px4io/px4-sitl:v1.18.0

sudo docker run -dit --name px4-spike --cpus 4 --memory 4g \
  -e PX4_SIM_MODEL=sihsim_quadx px4io/px4-sitl:v1.18.0

# Repeated for runs 1 and 2. cycle.py is a throwaway test script, not committed.
sudo docker run --rm --network container:px4-spike -v ~/px4-spike:/w:ro \
  python:3.12-slim sh -c "pip install -q --root-user-action=ignore pymavlink && python /w/cycle.py"
```

The script listened on UDP 14540, sent ground-station heartbeats, and issued these MAVLink commands: `DO_SET_MODE` (hold), `COMPONENT_ARM_DISARM`, `NAV_TAKEOFF` (10000 mm above start), `NAV_LAND`. PX4 accepted all of them, then disarmed itself after landing. A run passed only if the hover stayed within +/-1000 mm of target for 20 s and landing and disarm were both reported.

### Results

| Measure | Run 1 | Run 2 |
| --- | --- | --- |
| Result | PASS | PASS |
| Takeoff command to within 500 mm of target | 11.5 s | 10.9 s |
| Hover height over 20 s (target 10000 mm) | 9796 to 9974 mm | 9738 to 9989 mm |
| Maximum horizontal drift in hover | 593 mm | 492 mm |
| Land command to landing detected | 18.3 s | 16.7 s |
| Reported height after landing | -317 mm | +523 mm |
| Horizontal offset from start | 419 mm | 353 mm |
| Script time | 60.2 s | 58.4 s |

Positions are PX4's own estimates (`LOCAL_POSITION_NED`), not simulator ground truth.

### Resource use

| Item | Value |
| --- | --- |
| CPU, vehicle on the ground | 16 to 18% of one core |
| Memory, vehicle on the ground | 4.4 to 6.8 MiB |
| PX4 image size reported by Docker | 44778629 bytes |
| PX4 flight logs | 19.0 MB (run 1), 12.9 MB (run 2) |

CPU and memory are single snapshots. Use during flight was not measured.

### Friction points

- The Windows workstation first considered had no WSL2, and the Windows features it needs were disabled. The test moved to the Ubuntu host instead.
- PX4 documentation lists Ubuntu 24.04 and 22.04 as supported and says 26.04 is not yet supported [2]. The container ran on a 26.04 host without changes.
- The host account needs `sudo` for Docker.
- The first `px4-spike` container was no longer present when the first flight was attempted, so that attempt ended before the script started. The cause was not confirmed; a manual cleanup command is likely. A new container was started and both flights then passed. No PX4 fix was needed.
- PX4 logged `Preflight Fail: no heading reference` at startup, followed directly by `Ready for takeoff!`. It did not prevent arming.

### Compatibility notes

- MAVLink 2 commands and telemetry worked through pymavlink on the onboard/offboard API link (PX4 port 14580 to client port 14540).
- PX4 also opened a ground-station link (18570 to 14550). It was not tested.
- MAVLink is limited to localhost by default. Network access needs `MAV_{i}_BROADCAST = 1` [1].
- PX4 started its uXRCE-DDS client for ROS 2 (port 8888). No agent was connected and ROS 2 was not tested.
- SIH does not use the Simulator MAVLink API; its physics run inside PX4 [3].

## Proposals

These are recommendations for owner decision. All are ESTIMATE unless marked.

1. **Adopt PX4 SITL with SIH as the first simulation environment** for flight logic, MAVLink interfaces and scripted regression checks.
2. **Pin the container by version and digest** so results can be reproduced.
3. **Do not use the default model for performance claims.** `sihsim_quadx` is a generic quadrotor. Its `SIH_*` parameters, and the matching `CA_*` geometry, would need to be set from approved aircraft data first.
4. **Plan for about 2 cores, 1 GB RAM and 5 GB disk** per SIH instance including logs. This is a deliberate margin over the values above, not a measured requirement.

**Alternatives (not evaluated).** SOURCED from PX4 documentation [3]: Gazebo is the other simulator supported by the PX4 core team for new projects, and it adds 3D rendering, custom worlds and models, and camera and LiDAR simulation, at the cost of extra dependencies and a container of about 2 GB [1]. Gazebo Classic is being moved to community support and is not recommended for new work. ESTIMATE: Gazebo becomes worth evaluating if the project needs vision, obstacle or custom-airframe simulation that SIH cannot provide.

## Unresolved questions

1. **Baseline inputs are missing.** The links for platform requirements r002, first flight plan r002, and the mass and energy budget summary are still placeholders in `inbound-001.md`. Compatibility with the project's own requirements was therefore not checked.
2. **Height after landing was off by -317 mm and +523 mm.** This may be estimator drift from simulated sensor noise, but it was not investigated. Comparing against simulator ground truth would settle it.
3. **Which vehicle type is the aircraft?** PX4 marks only the SIH quadrotor as stable; its other vehicle types are experimental [4].
4. **Are camera, LiDAR or custom-world simulations required?** If so, SIH alone is not enough.
5. **Will the target stack use ROS 2, or MAVLink only?** Only MAVLink was tested.
6. **Not tested:** wind, sensor failures, missions, loss of link, faster-than-real-time running, multiple vehicles, QGroundControl, and flight controller hardware.

## Sources

PX4 documentation, `main` branch, read 2026-12-28. It may differ from the v1.18.0 documentation.

1. [Pre-built SITL Packages](https://github.com/PX4/PX4-Autopilot/blob/main/docs/en/simulation/px4_sitl_prebuilt_packages.md)
2. [Ubuntu Development Environment](https://github.com/PX4/PX4-Autopilot/blob/main/docs/en/dev_setup/dev_env_linux_ubuntu.md)
3. [Simulation](https://github.com/PX4/PX4-Autopilot/blob/main/docs/en/simulation/index.md)
4. [SIH Simulation](https://github.com/PX4/PX4-Autopilot/blob/main/docs/en/sim_sih/index.md)

Chain head — 79bf87ed07ef39da29c3d8e80f71469b87c0b2f5
