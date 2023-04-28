In order to create new states, you will have to update the ```/home/kimble/catkin_ws/src/gou01_dingo/gou01_dingo_moveit/config``` file.

To create a new state, follow this code structure:
```
<group_state name="[state_name]" group="[gripper/manipulator]">

    <joint name="[joint_name]" value="[radian_float_value]"/>
    ...

</group_state>
```

In order to get the radian values, you can use MoveIt! to obtain the degrees, then manually convert those degrees into radians.