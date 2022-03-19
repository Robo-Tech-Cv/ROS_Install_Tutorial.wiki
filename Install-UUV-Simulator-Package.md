
![](https://uuvsimulator.github.io/packages/rexrov2/images/rexrov2.png)
**The UUV Simulator is a package containing the implementation of Gazebo plugins and ROS nodes necessary for the simulation of unmanned underwater vehicles, such as ROVs (remotely operated vehicles) and AUVs (autonomous underwater vehicles).**

### Install the Package
 
`sudo apt install ros-melodic-uuv-simulator`


`sudo apt install ros-melodic-web-video-server`

`sudo apt-get install ros-melodic-rosbridge-server`


### Change some things 
1. run these commands 

`wget https://raw.githubusercontent.com/technoo0/ROS_Install_Tutorial/main/EnableKeyBord.sh`

`sudo ./EnableKeyBord.sh`


### Test if every this is working 

**run this commands every command in new terminal window in this order**

1. `roslaunch uuv_gazebo_worlds ocean_waves.launch`

2. `roslaunch uuv_descriptions upload_rexrov.launch mode:=default x:=0 y:=0 z:=-20 namespace:=rexrov`

3. `roslaunch uuv_control_cascaded_pid key_board_velocity.launch uuv_name:=rexrov model_name:=rexrov`

**now if you but the cursor in the same terminal that you ran the command number 3 in you should be able to control the rov that in the gazebo window**

![](https://github.com/technoo0/ROS_Install_Tutorial/raw/main/Sim.jpg?raw=true)


