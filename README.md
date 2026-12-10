# Mira Simulator

A fully containerized underwater robotics simulator for the BlueROV2 based on **Gazebo Harmonic** and **ArduPilot SITL**.

![Mira Simulator with QGroundControl](./Screenshot%20from%202026-08-31%2017-43-31.png)

## Overview

Mira combines Gazebo Harmonic, ArduPilot SITL, and the BlueROV2 model into a complete simulation environment. Everything runs in Docker—no ROS installation needed on your host.

**Key Features:**
- Real-time 3D physics with multiple underwater worlds
- MAVLink integration with QGroundControl
- Auto-detected GPU rendering (NVIDIA/Intel iGPU/software fallback)
- Persistent containers for interrupted session recovery

## Requirements

- **Docker & Docker Compose** (v2.0+)
- **X11 server** (for GUI; use `ssh -X` if remote)
- **4+ CPU cores, 8GB RAM** minimum
- **Linux** (tested on Ubuntu 22.04+)
- Optional: **QGroundControl** (download from [qgroundcontrol.com](https://qgroundcontrol.com))
- Optional: **NVIDIA GPU + NVIDIA Container Toolkit** (auto-detected if present)

## Quick Start

```bash
# Clone and initialize submodules
git clone <repo-url> && cd mira_sim
git submodule update --init --recursive

# Terminal 1: Start ArduPilot SITL (autopilot)
make sitl

# Terminal 2: Start Gazebo simulator
make simulator-tacc-gz

# Terminal 3: Launch QGroundControl on your host
qgroundcontrol  # or download from qgroundcontrol.com
```

**That's it!** QGC auto-connects to the simulator on `127.0.0.1:14550` (UDP).

## Available Worlds

```bash
make simulator-tacc-gz   # TACC pipeline world
make simulator-sauvc-gz  # SAUVC competition world
```

## Container Management

```bash
# Restart containers (surviving Ctrl-C)
make shell              # Attach shell to Gazebo container
docker compose stop     # Stop all services
docker compose down     # Stop and remove containers
docker compose build    # Rebuild images locally
```

**Services:**
- `ardupilot-sitl` — Autopilot (listening on 14550/UDP)
- `mira_sim` — Gazebo simulator (auto-detects GPU)
- `mira-sim-gpu` — Explicit NVIDIA GPU variant

Force GPU selection:
```bash
MIRA_GPU=1 make simulator-tacc-gz    # Force NVIDIA
MIRA_GPU=0 make simulator-tacc-gz    # Force software rendering
```

## Competition Bringup

Tmux sessions with persistent containers:

```bash
make bringup-tacc    # TACC world
make bringup-sauvc   # SAUVC world (with ros_gz_bridge)
make bringdown       # Stop all bringup containers (-t 0)

# Skip ArduPilot SITL container:
NO_ARDUPILOT=1 make bringup-tacc
NO_ARDUPILOT=1 make bringup-sauvc

tmux attach -t mira-tacc    # Attach to session
tmux kill-session -t mira-tacc  # Kill session
```

## Troubleshooting

For detailed troubleshooting steps (X11 issues, QGC connection, performance tuning, etc.), see [docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md).

## Structure

```
mira_sim/
├── docker-compose.yml            # Service definitions
├── docker/                        # Dockerfiles & startup scripts
├── worlds/                        # Custom Gazebo world files
├── ardupilot/                     # SITL config directory
├── src/
│   ├── bluerov2_gz/              # BlueROV2 model (submodule)
│   ├── ardupilot_gazebo/         # FDM bridge (submodule)
│   └── sauvc_sim/                # SAUVC models (submodule)
├── Makefile
├── GAZEBO_NOTES.md               # Technical integration notes
└── docs/
    └── TROUBLESHOOTING.md        # Detailed debugging guide
```

## Rebuilding the Docker Images

Running the sim does **not** need this; `make sitl` and `make simulator-*-gz` pull ready-made images.
Only rebuild if you yourself edited a Dockerfile or the code baked into the images:

```bash
docker compose build
docker compose up --build --no-recreate -d
```

First build takes 30-45 minutes (ArduPilot compilation).

## Native Build (without Docker)

Optional. Only needed if you want to build the ROS packages directly on your machine
(e.g. to edit `mira2_rov` or the Gazebo plugin). Requires ROS 2 Jazzy installed natively.

```bash
# One-time rosdep setup (skip the init if it says "already initialized")
sudo rosdep init
rosdep update

# Install dependencies (rosdep + Python venv), init submodules, and build
make setup
# or step by step, wtv is fine:
make install-deps
make build
```

> Run `make install-deps` (or `make setup`) **before** `make build`, otherwise system
> libraries like `rapidjson-dev` are missing and `ardupilot_gazebo` fails to configure.
>
> Clone `mira_sim` only once, and not from inside an existing `mira_sim` folder. A nested
> copy makes `colcon` fail with "Duplicate package names not supported".


## Learn More

- [GAZEBO_NOTES.md](./GAZEBO_NOTES.md) — Technical background on Gazebo Harmonic migration & known fixes
- [docs/TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md) — Debugging guide
- [Gazebo Docs](https://gazebosim.org)
- [ArduPilot Docs](https://ardupilot.org)
- [ArduSub Manual](https://www.ardusub.com)

## License

Apache License 2.0. See [LICENSE](./LICENSE).
