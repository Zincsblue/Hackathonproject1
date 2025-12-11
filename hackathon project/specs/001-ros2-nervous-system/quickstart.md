# Quickstart: Practical Exercises

This document outlines the practical exercises and example workflows for the ROS 2 Nervous System module. The goal is to provide hands-on experience with the concepts covered.

## Exercise 1: Setting up Your ROS 2 Environment

-   **Goal**: Install ROS 2 and set up a workspace.
-   **Steps**:
    1.  Follow the official ROS 2 Humble installation guide for Ubuntu 22.04.
    2.  Create a `colcon` workspace directory (e.g., `ros2_ws/src`).
    3.  Source the ROS 2 setup file.
-   **Validation**: Run `ros2 topic list` and see the default topics.

## Exercise 2: Running a Simple Publisher/Subscriber

-   **Goal**: Understand basic node communication over a topic.
-   **Steps**:
    1.  Create a simple Python publisher node that sends `std_msgs/String` messages.
    2.  Create a Python subscriber node that listens to those messages and prints them.
    3.  Use `colcon build` to build the package.
    4.  Run the two nodes and observe the communication.
-   **Validation**: The subscriber node prints the messages sent by the publisher.

## Exercise 3: Visualizing the Humanoid URDF

-   **Goal**: Load and view the provided URDF model.
-   **Steps**:
    1.  Create a ROS 2 launch file.
    2.  The launch file will start the `robot_state_publisher` and `joint_state_publisher` nodes.
    3.  The launch file will also open RViz with a configuration to display the robot model.
    4.  Run the launch file using `ros2 launch`.
-   **Validation**: The humanoid robot model appears in the RViz window. The `joint_state_publisher` GUI can be used to move the robot's joints.

## Exercise 4: Bridging an "AI Agent" to Control the Robot

-   **Goal**: Send commands from a Python script to move the robot in simulation.
-   **Steps**:
    1.  The Python "agent" will be a simple script that publishes `sensor_msgs/JointState` messages.
    2.  These messages will set the target positions for the robot's joints.
    3.  Run the launch file from Exercise 3.
    4.  Run the agent script and observe the robot model in RViz moving its joints to the commanded positions.
-   **Validation**: The robot model in RViz moves according to the commands sent by the Python script.
