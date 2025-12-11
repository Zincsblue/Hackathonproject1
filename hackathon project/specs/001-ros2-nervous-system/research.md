# Phase 0: Research & Clarifications

This document resolves the "NEEDS CLARIFICATION" items identified in `plan.md`.

## 1. Python Agent Integration Detail

-   **Decision**: Provide full, working Python scripts for `rclpy` nodes.
-   **Rationale**: The feature spec's success criteria require that "All provided example code runs without errors". User Story 2 requires the user to "run the provided example code to send commands". This necessitates complete, functional scripts rather than conceptual snippets.
-   **Alternatives considered**:
    -   *Conceptual pseudo-code*: Rejected because it does not meet the "Reproducibility" principle from the constitution or the specific user story acceptance criteria.

## 2. Depth of URDF Examples

-   **Decision**: Provide a basic URDF with links and joints, but explicitly exclude advanced sensors and dynamics.
-   **Rationale**: This aligns with the "Create a basic URDF" success criterion and User Story 3. The `spec.md` explicitly states that "Advanced physics simulation" is out of scope for this module. Including complex sensors and dynamics would bleed into that out-of-scope topic.
-   **Alternatives considered**:
    -   *URDF with full sensors/dynamics*: Rejected as it goes beyond the specified scope of the module.

## 3. Target Audience Assumptions

-   **Decision**: Target intermediate robotics students.
-   **Rationale**: The constitution defines the audience as "intermediate/advanced AI learners". The `spec.md` mentions "Students and practitioners". Targeting an intermediate level provides a good balance, assuming some basic programming knowledge but not deep robotics expertise. This allows the content to be accessible while still being valuable.
-   **Alternatives considered**:
    -   *Beginner audience*: Rejected because it might make the content too simplistic for practitioners or advanced learners, failing the "Clarity" and accessibility goal for the specified audience.
    -   *Advanced audience*: Rejected because it might exclude students who are the primary audience mentioned in the spec.

## 4. Format of Diagrams and Visualizations

-   **Decision**: Use both schematic diagrams and flowcharts.
-   **Rationale**:
    -   **Schematics** (e.g., showing nodes, topics, and connections) are excellent for visualizing the static architecture of the ROS 2 system, directly addressing the "Architecture sketch" requirement.
    -   **Flowcharts** are better for explaining dynamic processes, such as the message flow in a request/response cycle or the steps in an example workflow.
    -   Combining both provides comprehensive visual aids that enhance "Clarity" and "Reproducibility".
-   **Alternatives considered**:
    -   *Schematics only*: Rejected because it would not effectively illustrate the step-by-step logic of the code examples.
    -   *Flowcharts only*: Rejected because it would not provide a clear, high-level overview of the system's static structure.
