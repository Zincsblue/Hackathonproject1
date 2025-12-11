# Data Models: ROS 2 Nervous System

This document defines the key data entities and structures for the ROS 2 module, as outlined in `plan.md`.

## 1. URDF (Unified Robot Description Format)

-   **Description**: An XML-based format used to model a robot's physical structure. It defines the robot's links (body parts), joints (connections between links), and their kinematic and dynamic properties.
-   **Structure**:
    -   `<robot name="humanoid">`: The root element.
    -   `<link name="...">`: Represents a rigid part of the robot.
    -   `<joint name="..." type="...">`: Connects two links. Key types include `revolute`, `continuous`, `prismatic`, and `fixed`.
    -   `<visual>`: Defines the 3D mesh or geometry for visualization.
    -   `<collision>`: Defines the geometry for collision detection.
-   **Example Snippet**:
    ```xml
    <robot name="simple_humanoid">
      <link name="torso"/>
      <joint name="shoulder" type="revolute">
        <parent link="torso"/>
        <child link="upper_arm"/>
        <axis xyz="0 1 0"/>
      </joint>
      <link name="upper_arm"/>
    </robot>
    ```

## 2. ROS 2 Message Types

-   **Description**: Strongly-typed data structures defined in `.msg` files used for communication over ROS 2 topics. ROS 2 provides many standard messages (like `std_msgs`, `sensor_msgs`, `geometry_msgs`), and custom ones can be defined.
-   **Key Standard Messages for this Module**:
    -   `std_msgs/String`: For simple text-based commands or feedback.
    -   `sensor_msgs/JointState`: To publish the current state (position, velocity) of all robot joints.
    -   `geometry_msgs/Twist`: To send velocity commands (linear and angular) to a robot's base.
-   **Custom Message Example (`.msg` file)**:
    ```
    # LegCommand.msg
    string leg_id  # "left" or "right"
    float64 hip_angle
    float64 knee_angle
    float64 ankle_angle
    ```

## 3. ROS 2 Service Types

-   **Description**: Defines the request and response structure for ROS 2 services in `.srv` files. The request and response parts are separated by `---`.
-   **Example (`.srv` file)**:
    ```
    # MoveToPose.srv
    geometry_msgs/Pose target_pose
    float64 duration
    ---
    bool success
    string status_message
    ```

These models form the basis of the robot's representation (URDF) and its communication contracts (messages and services).
