
![](https://uuvsimulator.github.io/packages/rexrov2/images/rexrov2.png)
**The UUV Simulator is a package containing the implementation of Gazebo plugins and ROS nodes necessary for the simulation of unmanned underwater vehicles, such as ROVs (remotely operated vehicles) and AUVs (autonomous underwater vehicles).**

### Install the Package
 
`sudo apt install ros-melodic-uuv-simulator`

### Test if every this is working 

**run this commands every command in new terminal window**

1. `roslaunch uuv_gazebo_worlds ocean_waves.launch`

2. `roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov`



