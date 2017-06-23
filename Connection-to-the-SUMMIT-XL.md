# Instruction for connecting to the SUMMIT XL 
### Turning the robot ON

Turn the robot ON by turning the green switch to the right.

Turn the computer of the robot ON by pressing the blue button.
### Modifying your /etc/hosts file
Open the /etc/hosts file with your favourite text editor (with root access).

You can use : `gksudo gedit /etc/hosts`

As the documentation of the SUMMIT XL says, add the line :

192.168.0.200   summit 
### Modifying the SUMMIT XL /etc/hosts file
Connect to the wifi of the Robot. Password is : R0b0tn1K

ssh the robot: `ssh summit@summit`

modify the /etc/hosts file while ssh the robot : `sudo nano /etc/hosts`

add your ip and your hostname to this file.

You can find your ip by `addr show ip`
### 






