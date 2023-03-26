### [ **Watch this video to install the app** ](https://youtu.be/DW7l9LHdK5c)



* ### [VcXsrv Download link](https://sourceforge.net/projects/vcxsrv/)
* ### VcXsrv confgrition 

![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Config2.jpg?raw=true) ![](https://github.com/technoo0/ROS_Install_Tutorial/blob/main/Config1.jpg?raw=true)

## IMPORTANT DO THIS 

* ### run this commands to avoid copying and pasting every time you open new terminal 
  * `echo "export GAZEBO_IP=127.0.0.1" >> ~/.bashrc`
  * `echo 'export DISPLAY=$(cat /etc/resolv.conf | grep nameserver | awk "{print }"):0 ' >> ~/.bashrc`
or `echo "export DISPLAY="$(grep nameserver /etc/resolv.conf | sed 's/nameserver //'):0"`
  * `echo "export LIBGL_ALWAYS_INDIRECT=0" >> ~/.bashrc` 
  * `source ~/.bashrc`
  
### [Go To The Next Step](https://github.com/technoo0/ROS_Install_Tutorial/wiki/Install-UUV-Simulator-Package)