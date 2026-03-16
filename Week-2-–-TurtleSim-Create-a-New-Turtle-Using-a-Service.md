# Week 2 – TurtleSim Create a New Turtle Using a Service

## Aim

In this tutorial, you will create a **ROS 2 Python node** that calls a **service** to create a new turtle in TurtleSim.

The node will:

- create a service client for `/spawn`
- send a request with `x`, `y`, `theta`, and `name`
- wait for the service response
- print the name of the new turtle

This is a good exercise for understanding **ROS 2 services** and how a node can request an operation from another node.

---

## Learning Outcomes

By the end of this tutorial, you should be able to:

- create a ROS 2 Python package
- create a service client in ROS 2
- call the TurtleSim `/spawn` service
- understand request and response in a service call
- create a new turtle at a selected pose

---

## Before You Start

Make sure:

- ROS 2 Jazzy is installed
- `turtlesim` is installed
- your workspace has already been created

Source ROS 2:

```bash
source /opt/ros/jazzy/setup.bash
```

If your workspace has already been built, also source it:

```bash
source ~/ros2_ws/install/setup.bash
```

---

## Step 1 – Start TurtleSim

Open a terminal and run:

```bash
ros2 run turtlesim turtlesim_node
```

A TurtleSim window should appear with the default turtle named `turtle1`.

---

## Step 2 – Check the Spawn Service

Open a new terminal and run:

```bash
ros2 service list | grep spawn
```

You should see:

```bash
/spawn
```

To check the service type, run:

```bash
ros2 service type /spawn
```

You should see:

```bash
turtlesim/srv/Spawn
```

To inspect the request and response fields, run:

```bash
ros2 interface show turtlesim/srv/Spawn
```

You should see a request with:

- `x`
- `y`
- `theta`
- `name`

and a response with:

- `name`

---

## Step 3 – Create a Python Package

Go to the `src` folder in your workspace:

```bash
cd ~/ros2_ws/src
```

Create a new Python package:

```bash
ros2 pkg create --build-type ament_python turtlesim_spawn_service --dependencies rclpy turtlesim
```

This creates a package named `turtlesim_spawn_service`.

---

## Step 4 – Create the Python Node

Go to the Python package folder:

```bash
cd ~/ros2_ws/src/turtlesim_spawn_service/turtlesim_spawn_service
```

Create a file called:

```text
spawn_new_turtle.py
```

Open the file in VS Code or another editor and add the following code.

---

## Step 5 – Python Code

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from turtlesim.srv import Spawn


class SpawnTurtleClient(Node):

    def __init__(self):
        super().__init__('spawn_turtle_client')

        self.client = self.create_client(Spawn, '/spawn')

        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('Waiting for /spawn service...')

    def send_request(self, x, y, theta, name):

        request = Spawn.Request()
        request.x = x
        request.y = y
        request.theta = theta
        request.name = name

        future = self.client.call_async(request)
        rclpy.spin_until_future_complete(self, future)

        return future.result()


def main(args=None):

    rclpy.init(args=args)

    node = SpawnTurtleClient()

    # Set the new turtle pose and name here
    x = 5.0
    y = 2.0
    theta = 0.0
    name = 'turtle2'

    response = node.send_request(x, y, theta, name)

    if response is not None:
        node.get_logger().info(f'New turtle created: {response.name}')
    else:
        node.get_logger().error('Service call failed')

    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## Step 6 – Update `setup.py`

Open:

```text
~/ros2_ws/src/turtlesim_spawn_service/setup.py
```

Update the `entry_points` section so it includes:

```python
entry_points={
    'console_scripts': [
        'spawn_new_turtle = turtlesim_spawn_service.spawn_new_turtle:main',
    ],
},
```

---

## Step 7 – Build the Package

Go back to the workspace root:

```bash
cd ~/ros2_ws
```

Build the package:

```bash
colcon build --packages-select turtlesim_spawn_service
```

Source the workspace:

```bash
source install/setup.bash
```

---

## Step 8 – Run the Node

Make sure TurtleSim is still running, then open another terminal and run:

```bash
ros2 run turtlesim_spawn_service spawn_new_turtle
```

If the service call is successful, a new turtle should appear in the TurtleSim window.

---

## Step 9 – Change the Spawn Position

In the `main()` function, the new turtle pose is set here:

```python
x = 5.0
y = 2.0
theta = 0.0
name = 'turtle2'
```

You can change these values.

Example:

```python
x = 8.0
y = 8.0
theta = 1.57
name = 'turtle3'
```

This creates a turtle near the top-right area of the window with an orientation of about **90 degrees**.

---

## Code Explanation

### 1. Import Required Modules

```python
import rclpy
from rclpy.node import Node
from turtlesim.srv import Spawn
```

- `rclpy` is the Python client library for ROS 2
- `Node` is used to create a ROS 2 node
- `Spawn` is the TurtleSim service definition used to create a new turtle

---

### 2. Create the Node Class

```python
class SpawnTurtleClient(Node):
```

This defines a ROS 2 node class named `SpawnTurtleClient`.

This node acts as a **service client**.

---

### 3. Create a Service Client

```python
self.client = self.create_client(Spawn, '/spawn')
```

This creates a client for the `/spawn` service.

- service type: `turtlesim/srv/Spawn`
- service name: `/spawn`

---

### 4. Wait for the Service

```python
while not self.client.wait_for_service(timeout_sec=1.0):
    self.get_logger().info('Waiting for /spawn service...')
```

This checks whether the `/spawn` service is available.

If TurtleSim is not running yet, the node keeps waiting.

---

### 5. Create the Request

```python
request = Spawn.Request()
request.x = x
request.y = y
request.theta = theta
request.name = name
```

This creates the service request and fills in the fields.

- `x` = x position
- `y` = y position
- `theta` = orientation in radians
- `name` = name of the new turtle

---

### 6. Call the Service

```python
future = self.client.call_async(request)
rclpy.spin_until_future_complete(self, future)
```

The request is sent asynchronously.

`spin_until_future_complete()` waits until the service response is received.

---

### 7. Read the Response

```python
return future.result()
```

If the service call is successful, the response contains the name of the newly created turtle.

---

### 8. Set the Spawn Values in `main()`

```python
x = 5.0
y = 2.0
theta = 0.0
name = 'turtle2'
```

These values define where the new turtle will appear.

Students can easily modify them to test different positions.

---

## Useful CLI Test

You can also create a new turtle directly from the terminal without writing code:

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 2.0, y: 2.0, theta: 0.2, name: 'turtle2'}"
```

This is useful for testing the service before writing your Python node.

---

## Summary

In this tutorial, you learned how to:

1. create a service client
2. connect to the TurtleSim `/spawn` service
3. send a request with position and name
4. receive the service response
5. create a new turtle in TurtleSim
