# ROS 2 Colcon Build System -- Beginner Guide (VS Code Workflow)

This guide introduces the **ROS 2 Colcon build system** using a simple
Python example.

You will:

-   Create a ROS 2 workspace\
-   Create a Python package (`ament_python`)\
-   Write a simple ROS 2 node\
-   Build using `colcon`\
-   Run the node\
-   Use **VS Code only for editing and viewing files**

All building and execution is done in the **terminal**.

------------------------------------------------------------------------

# 1. What is Colcon?

`colcon` is the official build tool for ROS 2.

It:

-   Builds multiple packages in one workspace
-   Handles dependencies automatically
-   Works with Python (`ament_python`) and C++ (`ament_cmake`)
-   Creates the folders: `build/`, `install/`, and `log/`

In ROS 2, we use:

``` bash
colcon build
```

------------------------------------------------------------------------

# 2. Install VS Code (Ubuntu 24.04)

``` bash
sudo snap install code --classic
```

Verify installation:

``` bash
code --version
```

------------------------------------------------------------------------

# 3. Create a ROS 2 Workspace

``` bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws
colcon build
```

This creates:

    ros2_ws/
     ├── src/
     ├── build/
     ├── install/
     └── log/

Activate workspace:

``` bash
source install/setup.bash
```

------------------------------------------------------------------------

# 4. Open Workspace in VS Code

``` bash
source /opt/ros/humble/setup.bash
cd ~/ros2_ws
code .
```

------------------------------------------------------------------------

# 5. Create a Python Package

``` bash
cd ~/ros2_ws/src
ros2 pkg create my_first_pkg --build-type ament_python --dependencies rclpy
```

------------------------------------------------------------------------

# 6. Create a Simple ROS 2 Node

Create file:

    src/my_first_pkg/my_first_pkg/simple_node.py

Paste:

``` python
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

------------------------------------------------------------------------

# 7. Register Executable (setup.py)

Ensure:

``` python
entry_points={
    'console_scripts': [
        'simple_node = my_first_pkg.simple_node:main',
    ],
},
```

------------------------------------------------------------------------

# 8. Build and Run

``` bash
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
ros2 run my_first_pkg simple_node
```

Expected output:

    [INFO] [simple_node]: Hello from ROS 2!

------------------------------------------------------------------------

# 9. Useful Commands

Clean build:

``` bash
rm -rf build install log
colcon build
```

List packages:

``` bash
colcon list
```

------------------------------------------------------------------------

# Summary

You now understand:

-   ROS 2 workspace structure
-   How Colcon builds packages
-   How `ament_python` works
-   How to register executables
-   How to use VS Code for editing ROS 2 projects

This forms the foundation for scalable robotic system development 
