
## Configure your Ubuntu repositories


### Setup your sources.list
Setup your computer to accept software from packages.ros.org.


`sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'`


### Set up your keys

`curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -`

## Installation
### First, make sure your Debian package index is up-to-date:

`sudo apt update`


### Install The Ros Packages: 
`sudo apt install ros-melodic-desktop-full`




## Environment setup
It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:


`echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc`


`source ~/.bashrc`




## Dependencies for building packages

Up to now you have installed what you need to run the core ROS packages. To create and manage your own ROS workspaces, there are various tools and requirements that are distributed separately. For example, rosinstall is a frequently used command-line tool that enables you to easily download many source trees for ROS packages with one command.

To install this tool and other dependencies for building ROS packages, run:


`sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential`

## Initialize rosdep

Before you can use many ROS tools, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS. If you have not yet installed rosdep, do so as follows.


`sudo apt install python-rosdep`

With the following, you can initialize rosdep.


`sudo rosdep init`


`rosdep update`

### [Go To The Next Step](https://github.com/technoo0/ROS_Install_Tutorial/wiki/Enable-the-WSL-to-Open-GUI-windows)