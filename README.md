# SLAM Visualization Prototype

## Overview
This repository contains an OpenGL-based prototype for visualizing SLAM (Simultaneous Localization and Mapping) data. The code is centered around a single C++ entry point that sets up a GLUT window, renders debug geometry, and polls external Python helpers for LiDAR and GPS samples.

## Repository layout
| Path | Purpose |
| --- | --- |
| `initial.cpp` | Main application source that wires OpenGL/GLUT rendering with Boost.Python data ingestion. |
| `README.md` | Project documentation (this file). |
| `_config.yml` | Configuration used when publishing the documentation site via Jekyll. |
| `LICENSE` | Project licensing information. |

## Build prerequisites
Install the following native dependencies before compiling:
- **GLEW** – modern OpenGL extension loading.
- **FreeGLUT** – GLUT-compatible windowing/event loop implementation.
- **Boost (C++ libraries)** – primarily for Boost.Python embedding.
- **OpenMP** – optional parallelism used by the prototype.
- **Python 2.7 headers & libs** – required by the current Boost.Python integration.

> **Tip:** On Linux you can install these packages via your system package manager. On Windows, Visual Studio's vcpkg or NuGet feeds provide prebuilt binaries.

### Include order
The legacy fixed-function pipeline used in this prototype requires including the headers in the following order to ensure correct symbol resolution:
```cpp
#include "GL/glew.h"
#include "GL/freeglut.h"
```

## Building the application
The original development environment used the following compile/link command:
```bash
export CPLUS_INCLUDE_PATH="$CPLUS_INCLUDE_PATH:/usr/include/python2.7/"
g++ initial.cpp -o slam_viewer \
    -lGL -lglut -lglfw -lGLEW -lGLU \
    -std=c++11 \
    -lboost_python -lpython2.7 -lboost_system -lboost_thread -lpthread
```
Adjust library names as needed for your platform (for example, `-lpython27` on Windows or `-lpython3.10` if you modernize the Python dependency).

## Code tour (`initial.cpp`)
- **Global state & configuration:** The file maintains globals for rover pose, camera parameters, rendering flags, and history buffers that cache incoming sensor samples.
- **Window management:** Utility callbacks such as `changeSize` and `setProjection` configure the main viewport and an auxiliary top-down subwindow.
- **Scene helpers:** Drawing helpers (`drawRadCircle`, `drawCubeObject`, `drawPoint`, etc.) render the ground grid, reference shapes, and sensor overlays.
- **Sensor ingestion loop:** `renderSceneAll` periodically executes embedded Python snippets (via Boost.Python) to fetch LiDAR/GPS updates, serialize the data, and convert it into renderable buffers.
- **Camera & rover motion:** Keyboard callbacks map arrow keys to rover movement, while helper functions (`computePos`, `computeDir`) update the viewing frustum.
- **Program entry point:** `main` initializes GLUT, creates both windows, boots the embedded Python interpreter, and starts the GLUT main loop.

## Suggested next steps for contributors
1. **Modernize the rendering stack:** Migrate away from fixed-function OpenGL to vertex/fragment shaders and vertex buffer objects for performance and portability.
2. **Refine the sensor pipeline:** Replace the text-file intermediates with structured IPC (e.g., ZeroMQ, shared memory, or sockets with binary messages) and add error handling around the Boost.Python calls.
3. **Introduce unit & integration tests:** Factor computation-heavy logic out of GLUT callbacks so that it can be tested without a graphics context.
4. **Document the data formats:** Specify the layout of incoming LiDAR and GPS data to help contributors plug in real hardware or replay logs.
5. **Evaluate SLAM algorithms:** Integrate a lightweight SLAM library or implement a baseline algorithm to convert the visualization prototype into an end-to-end mapping demo.

## Hardware notes
The prototype was originally evaluated on NVIDIA Jetson TX2 hardware with CUDA tooling installed. While not required to run the visualization, keeping embedded GPU constraints in mind will help when optimizing the rendering and sensor-processing pipeline.
