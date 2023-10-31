# Examples
### Drawing trajectories
![](https://github.com/vidalperezbohoyo/g-arm/blob/main/documentation/wiki_images/trajectories.png)
The example ```trajectory``` follows a sequence of points to draw some trajectories: **Square**, **Circle**, **Hearth** and **Triangle**.  
You can execute this example by:  

1. First, run the robot driver if you have built the real robot (it is not mandatory):
```
ros2 run g_arm driver.py
```
2. Secondly, start a Rviz instance with all the MoveIt essential nodes:
```
ros2 run g_arm_moveit2 show_end_effector_travel.launch.py
```
3. Activate the link trail:  

![](https://github.com/vidalperezbohoyo/g-arm/blob/main/documentation/wiki_images/rviz_show_trail.png)

4. Then, execute the behaviour code:
```
ros2 run g_arm_python_examples trajectory.py
```