Ce guide a été écrit pour la version _v0.1_ de la plateforme robotique mobile. (COMMANDES À ACTUALISER)

# Installation de ROS

Sur ordinateur :

```bash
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
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get install ros-kinetic-gazebo9-ros-pkgs ros-kinetic-gazebo9-ros-control ros-kinetic-gazebo9* 
sudo apt-get install ros-kinetic-catkin
sudo apt-get install ros-kinetic-controller-manager ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller ros-kinetic-rqt ros-kinetic-rqt-controller-manager ros-kinetic-rqt-joint-trajectory-controller ros-kinetic-ros-control ros-kinetic-rqt-gui
sudo apt-get install ros-kinetic-rqt-plot ros-kinetic-rqt-graph ros-kinetic-rqt-rviz ros-kinetic-rqt-tf-tree
sudo apt-get install ros-kinetic-gazebo9-ros ros-kinetic-kdl-conversions ros-kinetic-kdl-parser ros-kinetic-forward-command-controller ros-kinetic-tf-conversions ros-kinetic-xacro ros-kinetic-joint-state-publisher ros-kinetic-robot-state-publisher
sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers
sudo apt-get install ros-kinetic-joint-state-publisher ros-kinetic-joint-state-publisher-gui ros-kinetic-robot-state-publisher
sudo apt-get install ros-kinetic-gmapping
sudo apt-get install ros-kinetic-turtlebot
sudo apt-get install ros-kinetic-map-server ros-kinetic-amcl ros-kinetic-move-base
sudo apt-get install ros-kinetic-tf-conversions
```

Sur Raspberry Pi 4 :

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt-get update
sudo apt-get install ros-kinetic-desktop-full
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt install python-rosdep
sudo rosdep init
rosdep update
```

# Mise en place du workspace

Sur ordinateur et Rasperry Pi 4 :

```bash
git clone https://github.com/Rattiputz/plateforme-robotique-mobile.git ~/plateforme-robotique-mobile
mkdir -p ~/prm_ws/src
cp -r ~/plateforme-robotique-mobile/prm_ws/src ~/prm_ws/
cd ~/prm_ws
catkin_make -DCMAKE_BUILD_TYPE=Release
echo "source ~/prm_ws/devel/setup.bash" >> ~/.bashrc
```

# Lancement manuel des différentes fonctionnalités

Chacune des commandes de cette partie doit être executée dans un nouveau terminal (`ctrl+maj+t` permet d'ouvrir un nouvel onglet). Pour automatiser le lancement, il suffit d'ajouter

```xml
<include file="$(find *nom du package ici*)/launch/*nom du fichier de lancement*.launch"/>
```

à un fichier de lancement centralisé.

## Lancement de la simulation (Gazebo + RViz)

### Simulation

```bash
roscore # Obligatoire pour instancier ROS sur plusieurs appareils
roslaunch prm_gazebo prm_world.launch
roslaunch prm_rviz.launch
```

### Controlleurs

En plus de la simulation, lancer :

```bash
roslaunch prm_control.launch
```

De nouveaux topics devraient apparaître :

[[images/cheat_sheet/Topics_controlleurs.png]]

Les topics `/prm/camera_pan_controller/command` et `/prm/camera_tilt_controller/command` fournissent un objectif d'angle à atteindre pour la tourelle caméra.

## Lancement manuel de l'acquisition Lidar

Pour déclarer le port USB du Lidar (selon le [wiki](https://github.com/robopeak/rplidar_ros/wiki) fourni par le fabricant) :

```bash
sudo chmod 666 /dev/ttyUSB0
```

Pour visualiser les données :

```bash
roscore
roslaunch prm_lidar view_rplidar.launch
```

## Navigation du robot

```bash
roscore
roslaunch prm_gazebo prm_world.launch
```

### Navigation manuelle

En plus de la simulation, lancer :

```bash
roslaunch prm_navigation prm_teleop.launch
```

Le robot devient controlable par le clavier.

### Navigation automatique (SLAM)

En plus de la simulation, lancer :

- gmapping :

```bash
roslaunch prm_navigation gmapping_demo.launch
roslaunch prm_description prm_rviz_gmapping.launch
```

- hector SLAM :

```bash
roslaunch hector_slam_launch tutorial.launch
```

Dans les deux cas, RViz permet de fixer un point associé à un vecteur à atteindre par le robot (option **2D Nav Goal**).

Il est également possible de charger une carte de l'environnement et de naviguer à l'aide de celle-ci (avec amcl) : en plus de la simulation, lancer

```bash
roslaunch prm_navigation amcl_demo.launch
roslaunch prm_description prm_rviz_amcl.launch
```

Par défaut la carte sera `/prm_navigation/maps/test_map.yaml`.

# Enrgistrer une carte

Cette commande permet d'enregistrer une carte présente sur le _map server_, après exploration d'un environnement :

```bash
rosrun map_server map_saver -f ~/prm_ws/src/prm_navigation/maps/*nom de la carte ici*
```

# Recap

[[images/cheat_sheet/Recap.png]]