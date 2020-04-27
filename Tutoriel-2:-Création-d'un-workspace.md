Pour pouvoir simuler et commander un robot il faut tout d'abord, créer un workspace où le modèle du robot est défini. Nous allons suivre le [tutoriel](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) défini sur le wiki de ROS.
Pour créer un nouveau workspace il suffit d'exécuter ses lignes sur un terminal:
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```
Pour qu'à chaque fois qu'on source le répertoire du workspace au lancement d'un terminal il est nécessaire d'exécuter:
```
source devel/setup.bash
echo $ROS_PACKAGE_PATH
/home/youruser/catkin_ws/src:/opt/ros/kinetic/shar
```
