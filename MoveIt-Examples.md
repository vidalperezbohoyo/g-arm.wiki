# Examples
### Drawing trajectories
The example ```trajectory``` follows a sequence of points to draw some trajectories: Square, Circle, Hearth and Triangle.  
You can execute this example by:  

First, run the robot driver if you have built the real robot (it is not mandatory):
```
ros2 run g_arm driver.py
```
Secondly, start a Rviz instance with all the MoveIt essential nodes:
```
ros2 run g_arm_moveit2 show_end_effector_travel.launch.py
```
Active the link travel:
![](documentation/wiki_images/rviz_show_trail.png)

Then, execute the behaviour code:
```
ros2 run g_arm_python_examples trajectory.py
```