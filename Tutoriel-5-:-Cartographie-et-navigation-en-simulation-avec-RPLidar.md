# Introduction

Il est possible grâce aux différents capteurs de notre robot de naviguer de manière autonome dans l'espace. Pour cela, les données lidar sont comparées à la position estimée du robot afin d'établir une carte de l'environnement en temps réel.

La version v0.1 de ce repository intègre :

- un algorithme de navigation (le [**ROS navigation stack**](http://wiki.ros.org/navigation/Tutorials/RobotSetup))
- deux algorithmes de cartographie : le **gmapping** (intégré à ROS) et le [**Hector SLAM**](https://github.com/tu-darmstadt-ros-pkg/hector_slam)

# Cartographie

## Acquisition de données laser

