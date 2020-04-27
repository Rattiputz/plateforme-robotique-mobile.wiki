## Préliminaires

Nous allons sur ce sujet définir comment installer ROS sur un ordinateur et sur une Raspberry Pi 4. En premier lieu, nous allons nous concentrer sur l'installation de ROS sur un ordinateur. Pour cela il est recommandé d'être sur Ubuntu 16.

## Installation de ROS sur un ordinateur

Nous allons dans ce tutoriel suivre l'[installation du site officiel](http://wiki.ros.org/kinetic/Installation/Ubuntu) dans lequel nous allons installer seulement ROS Kinetic. Pour pouvoir installer après Gazebo 9 qui nous permet une utilisation multi-coeurs que ne possède pas la version par défaut.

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
Ensuite, nous installons Gazebo 9 et différents packages en suivant [la mise à jour des packages](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install) et [l'installation des différents packages](https://medium.com/@abhiksingla10/setting-up-ros-kinetic-and-gazebo-8-or-9-70f2231af21a):

```
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get install ros-kinetic-gazebo9-ros-pkgs ros-kinetic-gazebo9-ros-control ros-kinetic-gazebo9* 
sudo apt-get install ros-kinetic-catkin
sudo apt-get install ros-kinetic-controller-manager ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller ros-kinetic-rqt ros-kinetic-rqt-controller-manager ros-kinetic-rqt-joint-trajectory-controller ros-kinetic-ros-control ros-kinetic-rqt-gui
sudo apt-get install ros-kinetic-rqt-plot ros-kinetic-rqt-graph ros-kinetic-rqt-rviz ros-kinetic-rqt-tf-tree
sudo apt-get install ros-kinetic-gazebo9-ros ros-kinetic-kdl-conversions ros-kinetic-kdl-parser ros-kinetic-forward-command-controller ros-kinetic-tf-conversions ros-kinetic-xacro ros-kinetic-joint-state-publisher ros-kinetic-robot-state-publisher
sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers
```

De plus, il est nécessaire d'installer d'autres packages pour respectivement le bon lancement de rviz, le gmapping, le contrôle du robot au clavier et la navigation autonome:

```
sudo apt-get install ros-kinetic-joint-state-publisher ros-kinetic-joint-state-publisher-gui ros-kinetic-robot-state-publisher
sudo apt-get install ros-kinetic-gmapping
sudo apt-get install ros-kinetic-turtlebot
sudo apt-get install ros-kinetic-map-server ros-kinetic-amcl ros-kinetic-move-base
```
Pour vérifier le bon fonctionnement de ROS lancer `roscore` dans un terminal et il est également intéressant de vérifier le bon fonctionnement de gazebo en exécutant `gazebo` dans un terminal.