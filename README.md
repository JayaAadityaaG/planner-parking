# Safe Planning & Parking for Wheeled Robots

**Carnegie Mellon University** *Course 16-782: Planning and Decision-Making in Robotics*

## Project Overview
This repository implements a complete navigation stack for non-holonomic robots operating in unstructured environments. The system was designed to handle dynamic replanning and identify safe parking configurations on demand.

**Validation:** The planner was validated successfully in both simulation and on physical hardware.
[▶️ **Watch the Hardware Demo**](https://youtu.be/1tmVH_gJtGY)

## Key Technical Features
* **State Lattice Planner:** Constructs a graph dynamically using Dubins path primitives to ensure all trajectories respect the robot's kinematic constraints (min. turning radius).
* **Weighted A* Search:** Implements a graph search algorithm to find optimal paths through the generated lattice.
* **User-Triggered Safety Parking:** Includes a specialized replanning mode that identifies and navigates to the nearest safe parking configuration, executable via explicit user command during adversarial scenarios.
* **Custom Heuristics:** Utilizes a **Backward Dijkstra** heuristic for global guidance during routine navigation, combined with a custom "Parking Feasibility" heuristic derived from Dubins path lengths for safety maneuvers.

## My Technical Focus
This system was **co-developed** by a team of 4 engineers. My technical focus for the repository included:

* **Dynamic Lattice Generation:** State lattice construction using Dubins path primitives.
* **Heuristic Design:** Custom heuristics for Dubins path costs and parking feasibility.
* **Search Implementation:** Weighted A* logic in C++.
