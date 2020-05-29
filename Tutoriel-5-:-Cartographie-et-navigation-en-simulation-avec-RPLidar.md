# Introduction

Il est possible grâce aux différents capteurs de notre robot de naviguer de manière autonome dans l'espace. Pour cela, les données lidar sont comparées à la position estimée du robot afin d'établir une carte de l'environnement en temps réel.

La version v0.1 de ce repository intègre :

- un algorithme de navigation (le [**ROS navigation stack**](http://wiki.ros.org/navigation/Tutorials/RobotSetup))
- deux algorithmes de cartographie : le **gmapping** (intégré à ROS) et le [**Hector SLAM**](https://github.com/tu-darmstadt-ros-pkg/hector_slam)

# Cartographie

## Utilisation des données laser

Nous avons vu dans le **Tutoriel 4** comment acquérir les données du lidar de notre robot grâce au topic `/scan` que nous avons visualisé dans RViz. Les deux algorithmes de cartographie peuvent être lancés très simplent :

- gmapping : lancer dans quatre onglets différents

```bash
roscore
roslaunch prm_gazebo prm_world.launch
roslaunch prm_navigation gmapping_demo.launch
roslaunch prm_description prm_rviz_gmapping.launch
```

- hector SLAM : lancer dans trois onglets différents

```bash
roscore
roslaunch prm_gazebo prm_world.launch
roslaunch hector_slam_launch tutorial.launch
```

_Remarque :_ l'appel des fichiers de lancement peut se faire de manière à ne démarrer qu'un seul script. Tout fichier de lancement peut inclure d'autres fichiers de lancement de manière à les démarrer de manière séquentielle. L'avantage est que nous pouvons voir les différentes étapes au lancement. Par exemple, le fichier `/hector_slam_launch/launch/tutorial.launch` commence par :

```xml
<?xml version="1.0"?>

<launch>

  <arg name="geotiff_map_file_path" default="$(find hector_geotiff)/maps"/>

  <param name="/use_sim_time" value="true"/>

  <node pkg="rviz" type="rviz" name="rviz"
    args="-d $(find hector_slam_launch)/rviz_cfg/mapping_demo.rviz"/>

  <include file="$(find hector_mapping)/launch/mapping_default.launch"/> <!--Lance le fichier mapping_default.launch-->

  <include file="$(find hector_geotiff)/launch/geotiff_mapper.launch">
    <arg name="trajectory_source_frame_name" value="scanmatcher_frame"/>
    <arg name="map_file_path" value="$(arg geotiff_map_file_path)"/>
  </include>
```

Les `<include>` permettent de lancer d'autres fichiers de lancement.

Dans les deux cas, des fenêtres Gazebo et RViz devraient apparaître, à la différence près qu'une carte est maintenant superposée au plan correspondant au sol.

[[images/tutoriel_5/Sim_rviz_laser_map.png]]

Dans la simulation avec gmapping les paramètres de la cartographie sont déterminés par le fichier `/prm_navigation/launch/gmapping_demo.launch` :

```xml
<?xml version="1.0"?>
<launch>
  <master auto="start"/>
  <param name="/use_sim_time" value="true"/>
  <!--- Run gmapping -->
  <node pkg="gmapping" name="slam_gmapping" type="slam_gmapping" output="screen">

    <param name="delta" value="0.01"/>
    <param name="xmin" value="-20"/>
    <param name="xmax" value="20"/>
    <param name="ymin" value="-20"/>
    <param name="ymax" value="20"/>
    <!--remap from="scan" to="prm/laser/scan"/-->
    <param name="base_frame" value="base_link" />
    <param name="frame_id" value="base_scan" />

    <param name="linearUpdate" value="0.05"/>
    <param name="angularUpdate" value="0.001"/> <!--default : 0.436-->
    <param name="temporalUpdate" value="-1.0"/>
    <param name="resampleThreshold" value="0.5"/>
    <param name="particles" value="100"/> <!--Diminuer pour une meilleure performance-->

  </node>


</launch>
```

Dans les versions ultérieures (_v1.1_) les paramètres de navigation ont été adapté en fonction de l'algorithme. Le point fort de Hector SLAM est la grande fréquence d'actualisation (il faut moins de passages sur les points de données), alors que le Gmapping est plus gourmand en ressources (il faut lire plus souvent les points de données).

La documentation du plugin `slam_gmapping` est disponible [ici](http://wiki.ros.org/gmapping).

