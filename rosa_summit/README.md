# Robotnik robot - Gazebo simulation

## ROSA Summit
Rosa Summit package from: https://github.com/RAP-2025-Project-Group-2/RAP-2025-Project-Group-2
This package provides a ROS2 interface for controlling a simulated Summit XL robot using a Large Language Model (LLM) through the ROSA framework.
It is intended to be used inside a Container running a specific ROS 2 image. (robopaas/rap-jazzy:cuda12.5.0)

## Repo / Dir Setup
mkdir my_robotnik
Clone this repo: https://github.com/zpigula/pp_2026.git to my_robotnik dir

### Docker Setup

1. **Set up API key:**
   ```bash
   cd my_robotnik/rosa_summit
   # Copy your cloud LLM provider API key to:
   nano api-key.txt
   or create empty file for Ollama offline use 
   ```

2. **Download and build docker container image:**
   ```
   docker build -t my-robotnik:1.0 .
   ```

3. ** Run **
```bash
docker run -it --rm \
    --gpus all \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -e NVIDIA_DRIVER_CAPABILITIES=all \
    -e DISPLAY=$DISPLAY \
    -e XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR \
    -e XAUTHORITY=$XAUTH \
    --device /dev/dri \
    --name robotcontrol \
    my-robotnik:1.0 \
    /bin/bash
```
