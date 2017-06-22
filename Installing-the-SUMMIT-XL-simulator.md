# Installing the SUMMIT XL simulator

## Introduction
I choosed to install ROS kinetic on my computer with Linux 16.04 however the robot SUMMIT XL is working with ROS indigo which is only supported by Linux 14.04 and 13.10.

You'll be able to communicate with the robot even if you don't have the same ROS distribution, at least between ROS kinetic and indigo it worked for me and the previous student Clemens Hutter who worked with this robot.

The following instructions will be for the kinetic distribution but you can adapt it to ROS indigo if you want to.

## Installing ROS environment and the packages needed to launch the simulator

Start by installing the Desktop-Full version of ROS kinetic. Follow all the steps of [the installation page](http://wiki.ros.org/kinetic/Installation/Ubuntu).

Then install the following ROS packages : 

all summit xl : `sudo apt-get ros-kinetic-summit-xl-*`

all robotnik : `sudo apt-get ros-kinetic-robotnik-*`

all gazebo : `sudo apt-get ros-kinetic-gazebo-*`

Twist-mux : `sudo apt-get ros-kinetic-twist-mux`

ps3joy : `sudo apt-get ros-kinetic-ps3joy`

Then download or git clone [the ROS_control GitHub repository](https://github.com/ros-controls/ros_control) Prendre .
Copy the repository of this package named **controller_manager** to your **/opt/ros/kinetic/share/** folder, this is where your ros dependencies are.

`sudo cp -R [path to ROS_control]/controller_manager /opt/ros/kinetic/share/`








