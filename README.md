
# Falling Sand Simulation

[![CI](https://github.com/hesenbeyy/SandSim/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/hesenbeyy/SandSim/actions/workflows/ci.yml)

A real-time 2D cellular automaton built with **C++** and **SFML**. This project simulates the behavior of sand particles, allowing users to draw, erase, and observe physics-like interactions in a grid-based environment.


## 📺 Demo video



https://github.com/user-attachments/assets/73c39e74-cd17-4a0f-bc61-0b1aecafc2bc



## 🚀 Features

* **Particle Physics**: Sand falls vertically and piles up realistically by sliding diagonally when the path below is blocked.
* **Interactive Drawing**: Use your mouse to "pour" sand into the simulation or erase it.
* **Dynamic Coloring**: Particles change color based on their vertical position, creating a vibrant gradient effect.
* **Grid Management**: Efficiently handles a grid of $80 \times 60$ (or custom) cells using a 2D vector system.

---

## 🎮 Controls

| Key/Mouse | Action |
| --- | --- |
| **Left Click (Hold)** | Spawn sand at mouse position |
| **Right Click (Hold)** | Erase sand (Vacuum tool) |
| **R Key** | Reset/Clear the entire grid |
| **E Key** | Randomly initialize the grid with sand |
| **Esc Key** | Close the application |

---

## 🛠️ Logic Breakdown

The simulation operates on a simple set of rules for each particle at position $(x, y)$:

1. **Vertical Fall**: If the cell below (x, y+1) is empty, move the particle down.
2. **Diagonal Slide**: If the cell below is occupied, check the bottom-left (x-1, y+1) and bottom-right (x+1, y+1) cells randomly to simulate natural sliding.
3. **Optimization**: The simulation iterates from the bottom up to ensure particles move correctly within a single frame update.

---

## 📦 Prerequisites

* A C++20 compiler
* CMake 3.15 or newer
* SFML 2.6.x development files (2.6.1 or newer on Windows). SFML 3 uses a different API.

## 🔨 Building and Running

```bash
git clone https://github.com/hesenbeyy/SandSim.git
cd SandSim
```

Run the commands below from the repository root. The CMake project is in `sand_sim/`.

### 🪟 Windows (Visual Studio)

Install the Desktop development with C++ workload and a matching x64 build of SFML. In PowerShell, replace the example path with the directory containing `SFMLConfig.cmake`.

```powershell
cmake -S sand_sim -B build -A x64 -DSFML_DIR="C:/SFML-2.6.2/lib/cmake/SFML"
cmake --build build --config Release
.\build\Release\SandSimulation.exe
```

For a shared SFML build, copy the required DLLs from the SFML `bin` directory into `build/Release` before running.

### 🍎 macOS and 🐧 Linux

Install SFML 2.6.x and the build tools above. If your Ubuntu or Debian release provides SFML 2.6.x, you can use `sudo apt install libsfml-dev cmake g++`.

```bash
cmake -S sand_sim -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/SandSimulation
```

If CMake cannot locate SFML, add `-DSFML_DIR=/path/to/sfml/lib/cmake/SFML` to the first command.

---

## 📝 Project Structure

Inside `sand_sim/`:

* `main.cpp`: Entry point and SFML window loop.
* `macros.hpp`: Configuration constants (Width, Height, Cell Size) and the `Sand` class definition.
* `funcs.cpp`: Implementation of drawing logic and cellular automaton rules.
* `CMakeLists.txt`: Build configuration file.
