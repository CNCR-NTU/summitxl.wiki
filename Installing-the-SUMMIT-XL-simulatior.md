# Installation instructions for the SUMMIT XL simulation

## Introduction

I chose to install ROS kinetic on my computer with Linux 16.04, however, the robot SUMMIT XL is working with ROS indigo which **is only supported** by Linux 14.04 and 13.10.

You'll be able to communicate with the robot even if you don't have the same ROS distribution, at least between ROS kinetic and indigo it was working for me and the previous student Clemens Hutter who worked with this robot.

The following instructions will be for the kinetic distribution but you can adapt it to ROS indigo if you want to.

## Installing ROS environment and the packages needed to launch the simulator

Start by installing the Desktop-Full version of ROS kinetic. Follow all the steps of [the installation page](http://wiki.ros.org/kinetic/Installation/Ubuntu).

### Installing package with apt-get 

Then install the following ROS packages : 

all summit xl : `sudo apt-get install ros-kinetic-summit-xl-*`

all robotnik : `sudo apt-get install ros-kinetic-robotnik-*` (the previous command should have install these but better be sure)

all gazebo : `sudo apt-get install ros-kinetic-gazebo-*` (same thing here)

`sudo apt-get install gazebo7` 

Twist-mux : `sudo apt-get install ros-kinetic-twist-mux`

ps3joy : `sudo apt-get install ros-kinetic-ps3joy`

joy : `sudo apt-get install ros-kinetic-joy*`

### Installing a last package by yourself

Then download or git clone [the ROS_control GitHub repository](https://github.com/ros-controls/ros_control) don't forget to take the branch corresponding to your ROS distribution for kinetic, if you're git cloning add `-b kinetic-devel` to your command.

Copy the repository of this package named **controller_manager** to your **/opt/ros/kinetic/share/** folder, this is where your ros dependencies are : 

`sudo cp -R [path to ROS_control]/controller_manager /opt/ros/kinetic/share/`
 
**Or** you can also install a sudo for graphical interface :
`sudo apt-get install gksu`

Open a window on the **/opt/ros/kinetic/share** folder on  using gksudo `gksudo nautilus /opt/ros/kinetic/share`

Then you just have to slide the controller_manager repository in the window you opened by using gksudo.
 
### Creating the catkin workspace and getting the simulation package

Create your catkin workspace by following [these instructions](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)

git clone the correct branch of [SUMMIT XL simulation package](https://github.com/RobotnikAutomation/summit_xl_sim/) to your catkin_ws/src folder (create this folder if needed)

Initiate this package : 

Sourcing the right setup.bash `. ~/catkin_ws/devel/setup.bash`

Then : `cd ~/catkin_ws/`

and : `catkin_make`

### Trying multiple times until it launches properly

I advise to restart your computer before this step. It will most likely help the simulation to launch properly.

Open two terminal windows. In one launch `roscore`, in the other try to launch the simulation `roslaunch summit_xl_sim_bringup summit_xl_complete.launch`.
The first times it won't launch completely so wait until it the terminal doesn't display any new message (or only SummitXLControllerClass::starting message continuously) and CTRL+C after.

It'll take some time for the terminal to close the simulation after you CTRL+C.
Retry right after the same command to launch the simulation, these times it should launch properly.
There remains some error messages but if you see the robot everything should work.

Tap F11 twice in the simulator window to exit the full-screen mode.

Open a new terminal : 
`. ~/catkin_ws/devel/setup.bash`

`rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 2.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.5"
`
If the robot spin it's that everything is working.

You can do a `rostopic list` to list all the topics of the robot.
You can also do a `rostopic echo /[name of the topic] | head` to see the header of the topic.


