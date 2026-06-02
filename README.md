# **Surgical Suction Autonomy — ROS 2 Workspace**  
*A ROS 2 workspace implementing autonomous suction behaviour for robot‑assisted surgery, designed to interface with a modified CRESSim Unity simulation.*

## **Overview**
This repository contains the **ROS 2 side** of an autonomous surgical suction system.  
It provides:

- Perception (blood detection, pooling estimation)  
- Suction behaviour and decision‑making  
- Motion planning for the suction tool  
- Communication with Unity/CRESSim via ROS–TCP Endpoint  

This repo **does not** contain the Unity simulation.  
The simulation environment lives in a separate repository:

**Modified CRESSim (Unity project):**  
`https://github.com/el22mf/CRESSimModifiedForSuction` [(github.com in Bing)](https://www.bing.com/search?q="https%3A%2F%2Fgithub.com%2Fel22mf%2FCRESSimModifiedForSuction")

This ROS 2 workspace connects to that Unity project to perform closed‑loop autonomous suction.

---

## **System Architecture**
The system is split across two repositories:

### **This repository (ROS 2)**
- Perception node  
- Suction controller  
- Motion planner  
- ROS–Unity bridge  
- Launch files and configuration  

### **Other repository (Unity/CRESSim)**
- Modified CRESSim environment  
- Blood pooling simulation  
- Suction tool behaviour  
- Unity scene and assets  
- ROS–TCP Endpoint component  

The two communicate over TCP using the ROS–TCP Endpoint package.

---

## **Repository Structure**
```
src/
  fleshbox_vision/        # Blood detection, segmentation & stereo depth handling
  my_ros2_node/           # Motion planning
  ROS-TCP-Endpoint/       # ROS–Unity communication
```

---

## **Requirements**

### Software
- ROS 2 Humble or Iron  
- Python 3  
- Unity 2022+ (for the simulation repo)  
- Modified CRESSim (separate repo)

### ROS 2 Dependencies
Install using:
```
rosdep install --from-paths src -y --ignore-src
```

---

## **Setup**

### 1. Clone this workspace
```
git clone https://github.com/el22mf/ros2-autonomous-suction
cd ros2-autonomous-suction
```

### 2. Build
```
colcon build
source install/setup.bash
```

### 3. Set up the Unity simulation  
Clone and open the modified CRESSim project:

```
https://github.com/el22mf/CRESSim-autonomous-suction
```

Inside Unity:

- Open the CRESSim project  
- Load the suction simulation scene  
- Ensure ROS–TCP Endpoint is configured for ROS 2  
- Press Play  

---

## **Running the System**

### Terminal (ROS 2)
```
source install/setup.bash
ros2 run ros_tcp_endpoint default_server_endpoint    # Runs ROS-Unity bridge
ros2 run fleshbox_vision blood_detection             # Runs blood detection (or other executable as needed)
ros2 run my_ro2_node node                            # Runs motion planning
```

### Unity
- Press **Play**  
- Blood pooling and suction events stream into ROS 2  
- The suction tool moves autonomously based on ROS 2 decisions  

---

## **Features**
- Autonomous suction behaviour  
- Blood pooling perception  
- ROS 2 motion planning  
- Real‑time Unity–ROS communication  
- Modular architecture for research and extension  

---

## **Related Repositories**
- Modified CRESSim for suction (Unity project):  
  [https://github.com/el22mf/CRESSim-autonomous-suction](https://github.com/el22mf/CRESSim-autonomous-suction)  
- Original CRESSim:  
  [https://github.com/tbs-ualberta/CRESSim](https://github.com/tbs-ualberta/CRESSim)  
- ROS–TCP Endpoint:  
  [https://github.com/Unity-Technologies/ROS-TCP-Endpoin](https://www.bing.com/search?q="https%3A%2F%2Fgithub.com%2FUnity-Technologies%2FROS-TCP-Endpoint")  

---

## **Author**
**Matthew Foster**  
MEng Mechatronics & Robotics Engineering  
University of Leeds 
- the README for your modified CRESSim repo  
- a diagram showing the separation between the two repos  
- a polished project description for your CV
