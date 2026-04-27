# Project AirSim in WSL2 Ubuntu 24.04: Full Executable Setup Steps

This document is the WSL2-specific version of the setup guide.

Use this if:

- your main `ProjectAirSim` repo lives inside Ubuntu WSL2
- you want to run Python, autonomy, ML training, ROS 2, and optionally PX4 SITL from WSL2
- you want step-by-step commands you can execute in order

This guide assumes a repo path like:

```bash
~/ProjectAirSim
```

Adjust that path if yours is different.

## Recommended architecture

The most practical setup for your Windows + WSL2 machine is:

- `Windows host`
  - Unreal Engine / Blocks simulator
- `WSL2 Ubuntu 24.04`
  - Python client
  - autonomy scripts
  - ML training code
  - data collection
  - ROS 2 nodes
  - PX4 SITL if desired

This repo supports Linux-side sim libs and Python tooling, but for fastest progress the Unreal simulator should still be treated as the Windows-side process.

## Before you start

Open your Ubuntu WSL terminal and confirm the repo path:

```bash
cd ~/ProjectAirSim
pwd
ls
```

You should see folders like:

- `client`
- `core_sim`
- `docs`
- `vehicle_apis`
- `unreal`

## Phase 1: Base Ubuntu dependencies

### Step 1: Update APT and install system packages

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  cmake \
  ninja-build \
  make \
  pkg-config \
  git \
  curl \
  unzip \
  zip \
  python3-dev \
  python3-venv \
  python3-pip \
  libssl-dev \
  libffi-dev \
  libgl1 \
  libglib2.0-0
```

If you plan to use PX4 SITL later, also install:

```bash
sudo apt install -y protobuf-compiler
```

## Phase 2: Python environment for autonomy

## Why this matters

Ubuntu 24.04 normally gives you Python 3.12.

This repo's autonomy stack still expects an older dependency mix:

- `gym==0.18.3`
- `Pillow<=8.2.0`
- older-style autonomy examples

So for the autonomy environment, prefer Python `3.10` or `3.11`.

## Option A: You already have Python 3.10 installed

Check:

```bash
python3.10 --version
```

If that works:

```bash
python3.10 -m venv ~/venvs/projectairsim-autonomy
source ~/venvs/projectairsim-autonomy/bin/activate
python --version
```

## Option B: Use Miniforge if Python 3.10 is not available

Install Miniforge:

```bash
cd ~
wget https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
bash Miniforge3-Linux-x86_64.sh
source ~/.bashrc
```

Create the environment:

```bash
conda create -n projectairsim310 python=3.10 -y
conda activate projectairsim310
python --version
```

## Step 2: Upgrade packaging tools

With your environment activated:

```bash
python -m pip install --upgrade pip setuptools wheel cmake
```

## Phase 3: Install Project AirSim Python client

## Step 3: Install the client package in editable mode

From the repo root:

```bash
cd ~/ProjectAirSim
python -m pip install -e client/python/projectairsim
```

## Step 4: Verify the base client install

```bash
python -c "import projectairsim; print('projectairsim import ok')"
```

If this fails, do not continue yet. Fix the Python environment first.

## Phase 4: Install autonomy dependencies

## Step 5: Try the repo's autonomy extra

```bash
cd ~/ProjectAirSim
python -m pip install -e 'client/python/projectairsim[autonomy]'
```

This is the cleanest path if it succeeds.

## Step 6: Manual fallback if the autonomy extra fails

Install the core ML/runtime stack:

If you have NVIDIA GPU access in WSL:

```bash
python -m pip install torch torchvision scikit-image pydantic python-multipart fastapi uvicorn onnxruntime-gpu
```

If you do not have GPU access in WSL:

```bash
python -m pip install torch torchvision scikit-image pydantic python-multipart fastapi uvicorn onnxruntime
```

Install Pillow (gym 0.18.3 is incompatible with Python 3.10):

```bash
python -m pip install Pillow
```

## Step 7: Verify autonomy imports

```bash
python -c "from projectairsim.autonomy.perception import PosePredictor; print('autonomy import ok')"
python -c "import torch; print('torch version:', torch.__version__); print('cuda available:', torch.cuda.is_available())"
```

If `PosePredictor` imports successfully, the autonomy module is ready enough for experimentation.

## Phase 5: Optional data collection dependencies

If you want to generate datasets inside Project AirSim:

```bash
cd ~/ProjectAirSim
python -m pip install -e 'client/python/projectairsim[datacollection]'
python -m pip install -U albumentations --no-binary qudida,albumentations
```

Verify:

```bash
python -c "import albumentations; print('albumentations ok')"
```

## Phase 6: Build Linux-side sim libraries in WSL2

This does not build the full Unreal app.

It builds the Linux-side C++ sim libs that the repo supports on Linux.

## Step 8: Make scripts executable

```bash
cd ~/ProjectAirSim
chmod +x build.sh
chmod +x setup_linux_dev_tools.sh
```

## Step 9: Install repo Linux dev tools

```bash
./setup_linux_dev_tools.sh
```

## Step 10: Build sim libs

```bash
./build.sh simlibs_debug
```

If you want release:

```bash
./build.sh simlibs_release
```

If you want tests after build:

```bash
./build.sh test_simlibs_debug
```

## Important note

Do not treat this as the same thing as building the Windows Unreal simulator.

For your class workflow, the more practical path is:

- keep source in WSL2
- run Python + ML from WSL2
- run Unreal / Blocks on Windows

## Phase 7: First connection from WSL2 to the simulator

## Step 11: Start the simulator on Windows

Make sure Project AirSim / Blocks is already running on Windows before you test the Python scripts from WSL.

## Step 12: Run a basic client script from WSL

```bash
cd ~/ProjectAirSim/client/python/example_user_scripts
python hello_drone.py
```

If the simulator is listening on the default local ports, this should connect.

If it does not, verify:

- the Windows simulator is running
- the sim is in Play mode
- firewall rules are not blocking the ports

## Phase 8: First autonomy checks

## Step 13: Confirm the autonomy example scripts exist

```bash
cd ~/ProjectAirSim/client/python/example_user_scripts/autonomy
ls
```

You should see scripts like:

- `takeoff_landing_sync.py`
- `landingpad_predictor_offboard.py`
- `uam_demo.py`

## Step 14: Basic autonomy import check

```bash
cd ~/ProjectAirSim
python -c "from projectairsim.autonomy.perception import PosePredictor"
```

## Step 15: Read the best starter files

Start with these repo files:

- `client/python/projectairsim/src/projectairsim/autonomy/perception.py`
- `client/python/example_user_scripts/autonomy/takeoff_landing_sync.py`
- `client/python/example_user_scripts/autonomy/landingpad_predictor_offboard.py`
- `client/python/projectairsim/src/projectairsim/autonomy/gym_envs/projectairsim_visual_detectavoid_env.py`

## Phase 9: PX4 SITL in WSL2

Use this only after the normal Python client flow works.

## Step 16: On Windows, get the WSL adapter IP

In Windows PowerShell:

```powershell
ipconfig
```

Find the adapter named:

- `vEthernet (WSL)`

Copy its IPv4 address.

## Step 17: Export the PX4 sim host address in WSL2

Back in Ubuntu:

```bash
export PX4_SIM_HOST_ADDR=<WINDOWS_WSL_ADAPTER_IP>
```

You can also add that to your shell config later if needed.

## Step 18: Use the WSL2 PX4 robot config pattern

The repo's reference file is:

- `docs/controllers/px4/px4_sitl_wsl2.md`

The repo's sample config is:

- `client/python/example_user_scripts/sim_config/robot_quadrotor_px4_sitl.jsonc`

The key settings look like this:

```json
"px4-settings": {
  "lock-step": true,
  "use-serial": false,
  "use-tcp": true,
  "tcp-port": 4560,
  "local-host-ip": "<WINDOWS_WSL_ADAPTER_IP>",
  "control-ip-address": "remote",
  "control-port-remote": 14580
}
```

## Step 19: Allow Windows firewall rules

Allow:

- TCP `4560`
- UDP `14540`

## Step 20: Run PX4 SITL in WSL

The exact PX4 launch command depends on your PX4 checkout and target, but the critical piece for WSL2 is that `PX4_SIM_HOST_ADDR` must be set before launching PX4.

Wait for the connection message indicating the simulator has connected.

## Phase 10: Best AI/ML integration path for your class

## Recommended version 1

Do this first:

1. Run the simulator on Windows.
2. Run Python in WSL2.
3. Read camera images in Python.
4. Run your own model in Python.
5. Convert the model output to a velocity command.
6. Command the drone with `move_by_velocity_async(...)`.

This is the fastest perception-to-control loop to get working.

## Best perception injection point

Use Python first.

Study:

- `client/python/projectairsim/src/projectairsim/autonomy/perception.py`
- `client/python/example_user_scripts/autonomy/takeoff_landing_sync.py`

Pattern:

- camera image
- preprocessing
- model inference
- bounding box / pose / risk output
- control decision

## Best controls injection point

Use `simple-flight-api` first.

Study:

- `vehicle_apis/multirotor_api/src/simple_flight_api.cpp`

Your ML model should output:

- `v_north, v_east, v_down`
- and optionally yaw / yaw-rate

Then send that through:

- `move_by_velocity_async(...)`
- `move_by_velocity_body_frame_async(...)`
- `move_to_position_async(...)`

This is far easier than replacing the low-level controller.

## Best RL entry point

Use:

- `client/python/projectairsim/src/projectairsim/autonomy/gym_envs/projectairsim_visual_detectavoid_env.py`

This is the cleanest existing RL-oriented seam in the repo.

## Better phase 2 work

After the Python-side loop works, choose one:

- sim-side ONNX camera post-processing
- RL policy training through the gym env
- PX4 offboard learned controller
- ROS 2 integration

## Phase 11: One-session checklist

If you want the shortest practical execution path, run these in order.

## Minimal path

```bash
cd ~/ProjectAirSim
```

```bash
sudo apt update
sudo apt install -y build-essential cmake ninja-build make pkg-config git curl unzip zip python3-dev python3-venv python3-pip libgl1 libglib2.0-0
```

Activate your Python 3.10 or 3.11 environment, then:

```bash
python -m pip install --upgrade pip setuptools wheel cmake
```

```bash
python -m pip install -e client/python/projectairsim
```

```bash
python -m pip install torch torchvision scikit-image pydantic python-multipart fastapi uvicorn Pillow
```

```bash
python -c "from projectairsim.autonomy.perception import PosePredictor; print('autonomy ok')"
```

```bash
cd client/python/example_user_scripts
python hello_drone.py
```

If all of that works, you are ready to start the AI/ML project work.

## Suggested first class-project milestone

A strong first milestone would be:

1. Collect images from `DownCamera`.
2. Train a simple landing-pad or obstacle detector.
3. Run the model in WSL Python.
4. Convert predictions into `move_by_velocity_async(...)` commands.
5. Measure:
   - success rate
   - collision rate
   - final position error
   - time to completion

That is a very defensible graduate AI/ML simulation project starting point.
