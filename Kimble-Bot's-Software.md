# Important Notes
While it may be fun to start looking at the documentation and trying out all the commands--that is not safe practice. You may copy+paste something you did not mean to. Or you may be copying+pasting commands only privileged users can run.
In order to help you differentiate, there is some syntax that you should know about.

At any point where there is a command, it will always be prefaced by either ```$``` or ```#```.

When you see ```$```, that means a regular user can use this code.

When you see ```#```, only privileged users can run the code. This also means that this is an _extremely_ important command that could alter Kimble's code. Privileged commands are necessary in order to get Kimble up and running--but make sure you understand what you are doing before running the command.
When you run privileged commands, you will either do this by running the ```sudo``` command, or manually entering the ```root``` user.

When you copy commands in this Wiki, ```$``` and  ```#``` will always appear in the front. Blindly copying+pasting the command will result in an error since there are no standalone commands that are ```$``` and ```#```.

The purpose is to act as a safety measure to prevent code being blindly ran. It also alerts the user what mode (standard or privileged) they should be in before attempting to run code. There are also OS-level preventative measures, but the user is always responsible for the code that is run... unless Kimble becomes self aware and is trying to alter its own code.

It should also be noted that you will be using SSH to access Kimble Bot's computer, as well as the local PC workstation. Certain commands only work when they are ran on their respective sessions. To denote code that should be run on Kimble Bot, I use ```[KimbleBot]```. Otherwise, ```[LocalPC]``` means the local workstation.

# Linux OS
Kimble Bot has a Linux OS installed. The version is Ubuntu 20.04.5 LTS Focal. You can find more specifics of the OS by running this command in the terminal:

```[KimbleBot]$ cat /etc/os-release```

The Linux kernel is 5.15.0-67-generic. This can be viewed by running this command in the terminal:

```[KimbleBot]$ uname -r```

# Programming Language Versions
## C
Kimble bot has the 2017 C standard (c17). You can view the version of C by running this command in the terminal:

```[KimbleBot]$ gcc -dM -E - < /dev/null | grep __STDC_VERSION__ | awk '{ print $2 " --> " $3 }'```

The output should be ```201710L``` which corresponds to c17.

## Python
Kimble bot has Python 3.8.10. You can view the version of Python by running this command in the terminal:

```[KimbleBot]$ python3 -V```

# Connecting to Kimble Bot
When you want to connect to Kimble, you can use this command:

```[LocalPC]$ ssh administrator@cpr-dd100-10000031```

Or you can use this Alias that I made:
```[LocalPC]$ connect_dingo```

They are the same code. ```connect_dingo``` is easier to remember and type.

# ROS Noetic
Kimble Bot runs on ROS Noetic. Note that this is the last version of ROS1 which has LTS. The expected End of Life (EOL) of ROS Noetic is May 2025 (Focal EOL).
ROS2 is the supported version of ROS that is in developement. ROS maintainers have already begun transitioning their priorities from ROS1 to ROS2. There are ways to have ROS2 installed and bridge ROS1 and ROS2 code--however, this can become overly complicated.

To check the version of ROS, run this command in the terminal:

```[LocalPC]$ rosversion -d```

To get a list of all ROS package version, run this command in the terminal:

```[LocalPC]$ rosversion -a```

To find out where ROS packages are located, run this command in the terminal:

```[LocalPC]$ echo $ROS_PACKGE_PATH```

This result should look like ```/home/administrator/catkin_ws/src:/opt/ros/noetic/share```. 

## Controlling Kinova Gen3 Lite Arm
First, you must start the Kinova ROS driver separately on Kimble Bot. To do this, type the following command _while SSH'd into Kimble Bot_:

```[KimbleBot]$ roslaunch dingo_kinova_bringup dingo_gen3_lite_bringup.launch```

Make sure the arm is powered on and a static green light appears near the power switch.

Now when you run RViz and MoveIt!, all of the Kinova arm nodes will be read appropriately by ROS.
This also allows RViz to appropriately generate the arm onto the robot model.

## Declaring Kimble Bot as ROS Master
Anytime you want to interact with Kimble Bot from the local computer, you will have to run this command in order to communicate with Kimble Bot ROS hardware:

```[LocalPC]$ export ROS_MASTER_URI=http://cpr-dd100-10000031:11311```

This is called 'declaring the robot as master' (Yes, I know. Master terminology was deprecated in ROS2) You will have to do this with every new terminal session. Yes, this means every new terminal tab you create too.

If you want to check whether you've declared Kimble Bot as ROS master, you can run ```[LocalPC]$ rostopic list``` if you get an error that says ```ERROR: Unable to communicate with master!```, that means you did not run the command. If you did...try it again. If the same issue is persistent, refer to Communicating With The Robot section of the provided documentation.

If, instead, you are returned a list of various ROS topics, you have declared Kimble Bot as master.

## Controlling RealSense Camera
To view the camera code, you will have to run this on the local computer, not Kimble Bot.

```[local_pc]$ rosrun image_view image_view image:=/realsense/color/image_raw```

## Launching MoveIt! to Control Robot
Now that you've loaded the Kinova Gen3 arm driver, you can almost start to control it. You will run this command from the local PC terminal:

```[local_pc]$ source ~/catkin_ws/devel/setup.bash```

```[local_pc]$ roslaunch gou01_dingo_moveit dingo_gen3_lite_moveit_planning_execution.launch```

Wait for it to load. Once loaded, you can control the robot through RViz.

You should be able to "tab" your way through. Meaning, you should be able to start the beginning of a command, and press tab to autocomplete.
If this command is not working, make sure you source the workspace (first command listed in this step).

Remember to declare Kimble Bot as ROS Master before running the code.

## Visualizing and Controlling Robot Using RViz
To launch RViz, run this command in the terminal: 

```[local_pc]$ source ~/catkin_ws/devel/setup.bash```

```[local_pc]$ roslaunch dingo_viz view_robot.launch```

A new screen should pop up. From here, you can control the robot, plan paths using MoveIt!, and inspect the robot digitally.

Remember to declare Kimble Bot as ROS Master before running the code.