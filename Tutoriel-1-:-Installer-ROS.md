## Préliminaires

Nous allons sur ce sujet définir comment installer ROS sur un ordinateur et sur une Raspberry Pi 4. En premier lieu, nous allons nous concentrer sur l'installation de ROS sur un ordinateur. Pour cela il est recommandé d'être sur Ubuntu 16.

## Installation de ROS sur un ordinateur

Nous allons dans ce tutoriel suivre l'[installation du site officiel](http://wiki.ros.org/kinetic/Installation/Ubuntu)

Version abrégée

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt-get update
sudo apt-get install ros-kinetic-ros-base
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt install python-rosdep
sudo rosdep init
rosdep update
```
