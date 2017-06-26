# Creating a ROS package

Follow the tutorial : <http://wiki.ros.org/catkin/Tutorials/CreatingPackage>

# Organising files

Create a launch, a [msg](http://wiki.ros.org/msg) and a script folder in your package repository.

In your CMakeLists.txt file on lines 52 to 56 : 



 ` ##Generate messages in the 'msg' folder`

  `add_message_files(`

     `DIRECTORY msg #precising the folder where the msg description files are`

     `FILES exemple.msg #exemple of msg you can create in your msg folder`

   `)`


### Create a launch file 
Create a .launch file, it is an XML file.
A basic structure for launch files is : 

`<launch>`

  `<node name='[name of the node inside your .py file]' pkg="[name of your package]" type="[name of your Python file].py"/>`

`</launch>`

The end of your .py file should look like this (the indentation is wrong take care of it): 

`if __name__ == '__main__':`

	`rospy.init_node('[name of the node]')`

	`instance = Class()`

	`try:`

		`rospy.spin()`

	`except rospy.ROSInterruptException:`

		`print('exception')`

### Importing a msg file in Python file 

`from [name of the package].msg import [name of the .msg file (without .msg at the end)] as Exemple_Msg`

# Launching the package

In another terminal than the one where you launch roscore : 

Sourcing the right setup file : `. ~/catkin_ws/devel/setup.bash`
launching the node : `roslaunch [name of the package] [name of the launch file].launch`





 
