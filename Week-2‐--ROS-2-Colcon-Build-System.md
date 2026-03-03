# ROS 2 Colcon Build System – Beginner Guide (VS Code Workflow)

This page introduces the **ROS 2 Colcon build system** using a simple **Python (`ament_python`)** example.

**VS Code is used only for editing and viewing files.**  
All building and running is done in the **terminal**.

---

## Contents
- [1. What is Colcon?](#1-what-is-colcon)
- [2. Install VS Code (Ubuntu 24.04)](#2-install-vs-code-ubuntu-2404)
- [3. Create a ROS 2 Workspace](#3-create-a-ros-2-workspace)
- [4. Auto-source ROS 2 and the Workspace (Every Terminal)](#4-auto-source-ros-2-and-the-workspace-every-terminal)
- [5. Open Workspace in VS Code](#5-open-workspace-in-vs-code)
- [6. Create a Python Package (ament_python)](#6-create-a-python-package-ament_python)
- [7. Create a Simple ROS 2 Node (Python)](#7-create-a-simple-ros-2-node-python)
- [8. Code Explanation (Line-by-line Sections)](#8-code-explanation-line-by-line-sections)
- [9. Register the Node as an Executable (setup.py)](#9-register-the-node-as-an-executable-setuppy)
- [10. Build and Run](#10-build-and-run)
- [11. Useful Colcon Commands](#11-useful-colcon-commands)
- [12. VS Code Extensions for Python + ROS 2](#12-vs-code-extensions-for-python--ros-2)

---

# 1. What is Colcon?

**Colcon** (`colcon`) is the standard build tool for **ROS 2**. It builds packages in a workspace and generates:
- `build/` (build artifacts)
- `install/` (installed environment)
- `log/` (build logs)

**Why it matters:** After building, you must **source** the workspace (`install/setup.bash`) so that `ros2 run` can find your packages.

Build command:

```bash
colcon build
```

---

# 2. Install VS Code (Ubuntu 24.04)

Install VS Code using Snap:

```bash
sudo snap install code --classic
```

Verify installation:

```bash
code --version
```

**Explanation:** This installs VS Code on Ubuntu. We will use VS Code only to **edit and view** ROS 2 files (not to build).

---

# 3. Create a ROS 2 Workspace

Create a workspace folder and `src` folder:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
```

**Explanation:**  
- `~/ros2_ws` is the workspace root.  
- `src/` holds your ROS 2 packages (source code).

Build the (empty) workspace:

```bash
colcon build
```

**Explanation:** Even with no packages, this creates the standard structure:

```
ros2_ws/
 ├── src/
 ├── build/
 ├── install/
 └── log/
```

Source the workspace:

```bash
source install/setup.bash
```

**Explanation:** Sourcing updates your environment so ROS 2 can discover packages built in this workspace.

---

# 4. Auto-source ROS 2 and the Workspace (Every Terminal)

To avoid typing `source ...` every time, you can add sourcing commands to `~/.bashrc`.

## 4.1 Add ROS 2 auto-source

> Replace `jazzy` with your ROS 2 distro name if different.

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

**Explanation:** Every new terminal will automatically load ROS 2 tools like `ros2` and `colcon`.

## 4.2 Add workspace auto-source

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

**Explanation:** Every new terminal will automatically load your workspace packages.

## 4.3 Apply changes now

```bash
source ~/.bashrc
```

**Explanation:** Activates the new `.bashrc` settings in your current terminal immediately.

> **Tip (multiple workspaces):** If you use multiple workspaces, auto-sourcing all of them can cause conflicts. In that case, only auto-source ROS 2, and source the active workspace manually.

---

# 5. Open Workspace in VS Code

Open the workspace folder in VS Code:

```bash
cd ~/ros2_ws
code .
```

**Explanation:** VS Code will show your workspace folder tree, so you can edit files easily.

**Recommended:** open VS Code from a terminal where ROS 2 is already sourced (especially if you use the integrated terminal).

---

# 6. Create a Python Package (ament_python)

Go to `src/` and create a Python package:

```bash
cd ~/ros2_ws/src
ros2 pkg create my_first_pkg --build-type ament_python --dependencies rclpy
```

**Explanation:**  
- `my_first_pkg` is the package name.  
- `--build-type ament_python` creates a Python ROS 2 package structure.  
- `--dependencies rclpy` declares you will use ROS 2 Python APIs.

You should see:

```
my_first_pkg/
 ├── package.xml
 ├── setup.py
 ├── setup.cfg
 └── my_first_pkg/
```

**What these files do:**
- `package.xml` — package metadata + dependencies
- `setup.py` — installs Python module and registers executables
- `setup.cfg` — packaging configuration
- `my_first_pkg/` — your Python code module directory

---

# 7. Create a Simple ROS 2 Node (Python)

In VS Code, create the file:

```
src/my_first_pkg/my_first_pkg/simple_node.py
```

Paste this code:

```python
import rclpy
from rclpy.node import Node

class SimpleNode(Node):

    def __init__(self):
        super().__init__('simple_node')
        self.get_logger().info("Hello from ROS 2!")

def main(args=None):
    rclpy.init(args=args)
    node = SimpleNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

**Explanation:** This creates a minimal ROS 2 node that prints a log message and stays alive (spins).

---

# 8. Code Explanation (Line-by-line Sections)

## 8.1 Imports

```python
import rclpy
from rclpy.node import Node
```

- `rclpy` is ROS 2’s Python client library.
- `Node` is the base class for all ROS 2 nodes.

## 8.2 Node class

```python
class SimpleNode(Node):
```

Defines a new node type by inheriting from `Node`.

## 8.3 Constructor

```python
def __init__(self):
    super().__init__('simple_node')
    self.get_logger().info("Hello from ROS 2!")
```

- `super().__init__('simple_node')` registers the node with the ROS graph using the name `simple_node`.
- `get_logger().info(...)` prints a ROS-formatted message (preferred over `print`).

## 8.4 main() lifecycle

```python
def main(args=None):
    rclpy.init(args=args)
    node = SimpleNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()
```

- `rclpy.init()` starts ROS 2 communications.
- `SimpleNode()` creates the node.
- `rclpy.spin(node)` keeps it alive and processes callbacks.
- `destroy_node()` and `shutdown()` cleanly close resources.

## 8.5 Python entry point

```python
if __name__ == '__main__':
    main()
```

Runs `main()` only when the file is executed directly.

---

# 9. Register the Node as an Executable (setup.py)

Open in VS Code:

```
src/my_first_pkg/setup.py
```

Ensure the `entry_points` includes:

```python
entry_points={
    'console_scripts': [
        'simple_node = my_first_pkg.simple_node:main',
    ],
},
```

**Explanation:**  
This creates a command called `simple_node` that runs the `main()` function in `my_first_pkg/simple_node.py`.  
It enables:

```bash
ros2 run my_first_pkg simple_node
```

---

# 10. Build and Run

Go back to workspace root and build:

```bash
cd ~/ros2_ws
colcon build --symlink-install
```

**Explanation:**  
- `--symlink-install` is recommended for Python development so changes are picked up more easily.

Source the workspace:

```bash
source install/setup.bash
```

**Explanation:** Updates your terminal environment so ROS 2 can find your newly-built package.

Run the node:

```bash
ros2 run my_first_pkg simple_node
```

Expected output:

```
[INFO] [simple_node]: Hello from ROS 2!
```

---

# 11. Useful Colcon Commands

## 11.1 Build only one package

```bash
colcon build --packages-select my_first_pkg
```

**Explanation:** Speeds up development in large workspaces.

## 11.2 Clean build (start fresh)

```bash
rm -rf build install log
colcon build
```

**Explanation:** Removes generated folders and rebuilds everything.

## 11.3 List packages in the workspace

```bash
colcon list
```

**Explanation:** Shows packages found in `src/`.

## 11.4 More verbose build output

```bash
colcon build --event-handlers console_direct+
```

**Explanation:** Prints more detailed build messages in the terminal.

---

# 12. VS Code Extensions for Python + ROS 2

Install these VS Code extensions (Extensions panel in VS Code):

## 12.1 Required for Python editing
- **Python** (by Microsoft)  
  **Why:** Syntax highlighting, linting, formatting, IntelliSense, and running Python scripts.
- **Pylance** (by Microsoft)  
  **Why:** Fast type checking and better IntelliSense for Python.

## 12.2 Recommended for ROS 2 projects
- **ROS** (ms-iot.vscode-ros)  
  **Why:** ROS package helpers, launch file support, and ROS-focused tooling integration.

## 12.3 Optional (useful later)
- **C/C++** (by Microsoft)  
  **Why:** Helpful if you add `ament_cmake` / C++ packages in the same workspace.

**Note:** Extensions improve editing and navigation. Building is still done in terminal using `colcon build`.

---

## End
You now have a working ROS 2 Python package built with Colcon, and a VS Code workflow suitable for teaching and GitHub Wiki documentation.
