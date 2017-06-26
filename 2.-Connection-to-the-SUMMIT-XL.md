# Instruction for connecting to the SUMMIT XL 
### Introduction
This tutorial considers that **you already installed ROS** and the **dependencies needed** to work with the SUMMIT XL
(ros-kinetic-summit-xl* and ros-kinetic-robotnik* you can install these packages via apt-get)

### Turning the robot ON

Turn the robot ON by turning the green switch to the right.

Turn the computer of the robot ON by pressing the blue button.
### Modifying the /etc/hosts file of your computer
Open the /etc/hosts file with your favourite text editor (with root access).

You can use : `gksudo gedit /etc/hosts`

As the documentation of the SUMMIT XL says, add the line :

192.168.0.200   summit 
### Modifying the SUMMIT XL /etc/hosts file
Connect to the wifi of the Robot. Password is : R0b0tn1K 

ssh the robot: `ssh summit@summit`

modify the /etc/hosts file while ssh the robot : `sudo nano /etc/hosts`

Add your IP and your hostname to this file.

You can find your IP by using `addr show ip` and your hostname with `hostname`
### Trying communication between robot and your computer
Open a new terminal.

Change the ROS_MASTER_URI to have a terminal connected to the roscore of the robot : `export ROS_MASTER_URI=http://summit:11311` 
 
List the topic you can see : `rostopic list`

Trying to receive information from sensors : `rostopic echo /[name of the topic]`
If it displays continuously values, it works and this tutorial is **over**.

### If you don't receive any values when rostopic echoing topics from the robot

The robot has **another hostname** than summit it is summit-[a big number].
You can find out what is the big number by **ssh the SUMMIT XL** like before and typing `hostname`

Then add to the /etc/hosts file the new line **without removing the one we previously added**  : 

192.168.0.200   summit 
192.168.0.200   summit-[the big number]

Try again to **rostopic echo** a topic, the problem should be solved.
You should be able to use `rviz rviz` to display what the camera is capturing.


