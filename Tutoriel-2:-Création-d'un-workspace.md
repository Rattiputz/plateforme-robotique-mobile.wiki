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
Pour pouvoir utiliser le modèle du robot défini dans le cadre de notre étude il suffit de remplacer le dossier source du workspace actuel par [le dossier source](/Rattiputz/plateforme-robotique-mobile/tree/master/prm_ws) puis de faire `catkin_make`.