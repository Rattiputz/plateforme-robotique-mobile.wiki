# Les fondamentaux de ROS

<details>
  <summary><code>Montrer cette partie</code></summary>
  <p>

- - -

L'installation de ROS amène un [système de fichiers](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem) complexe. Pour le naviguer plus facilement, quelques outils en ligne de commande sont mis à disposition. Nous allons en présenter quelques-uns ici.

## Quelques commandes utiles

### `rospack`

`rospack` est un outil d'interaction avec les packages du système ROS. La commande `rospack find [package_name]` renvoie le chemin d'installation du package souhaité. Si la procédure d'installation documentée ici a bien été suivie, `rospack fin prm_description` devrait renvoyer `~/prm_ws/src/prm_description`. Cette recherche est possible également avec les packages inclus avec l'installation de ROS (`roscpp`, etc.).

### `roscd`

`roscd` est l'équivalent de `cd` pour le système de fichiers ROS. `roscd prm_description` équivaut ainsi dans notre cas à `cd ~/prm_ws/src/prm_description`. Il est donc possible de naviguer à tout package correctement déclaré dans ROS.

### `rosls`

`rosls` est l'équivalent de `ls` pour le système de fichiers ROS. Cette commande liste le contenu d'un package ROS.

## Gestion des packages

A FAIRE (http://wiki.ros.org/ROS/Tutorials/CreatingPackage, http://wiki.ros.org/ROS/Tutorials/BuildingPackages)

## Les notions de `Node` et `Topic`

(http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes, http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

  </p>
</details>

# Simulation du robot

<details>
  <summary><code>Montrer cette partie</code></summary>
  <p>

- - -

Nous allons tout d'abord parler de la simulation dans un environnement virtuel, c'est à dire sous Gazebo. Dans lequel nous allons pouvoir tester la navigation du robot et voir son comportement.

## Simulation dans un environnement virtuel

<details>
  <summary><code>Montrer cette partie</code></summary>
  <p>

- - -

Pour pouvoir simuler l'environnement de façon virtuel, nous allons utiliser Gazebo pour visualiser le robot et RViz pour obtenir les données des capteurs.

Pour lancer ROS, exécuter `roscore` dans un nouveau terminal. Cette étape n'est pas strictement nécessaire ici, mais il s'agit d'une bonne pratique pour se préparer au lancement de ROS sur deux machines différentes.

### Lancement de Gazebo

Ensuite, il faut lancer Gazebo pour simuler l'environnement: `roslaunch prm_gazebo prm_world.launch`. `roslaunch` est la commande que nous allons utiliser pour lancer nos propres packages. Une commande simmilaire, `rosrun`, permet de lancer une node à la fois. `prm_gazebo` est le nom du package qu'on utilise ici (il est responsable de lancer la simulation du robot sur Gazebo). `prm_world.launch` est le fichier de lancement, qui lance Gazebo avec une monde simulé prédéfini et insère notre robot dans ce monde.

_Remarque :_ pour ne pas se perdre dans les innombrables terminaux, utiliser `ctrl+maj+t` pour ouvrir un nouvel onglet dans une fenêtre de terminal. Cette astuce est particulièrement utile en ssh.

[[images/tutoriel_4/Sim_gazebo.png]]

Quelques points sont à noter sur le fichier de lancement :

- la ligne `<arg name="world_name" value="$(find prm_gazebo)/worlds/turtlebot_playground.world"/>` précise quel monde est à utiliser. Nous avons choisi le monde par défaut de la plateforme **turtlebot** (qui sert de base à beaucoup d'exemples dans les tutoriels de ROS), mais en commentant cette ligne (et en décommentant la ligne `<!--arg name="world_name" value="$(find prm_gazebo)/worlds/prm.world"/-->`), le modèle 3D d'un garage très vaste est disponible pour tester la navigation autonome (**Attention :** ce monde est très lourd en ressources)
- `<param name="robot_description" command="$(find xacro)/xacro.py '$(find prm_description)/urdf/prm.xacro'"/>` charge la description du robot obtenue dans le **Tutoriel 3**. En changeant ce chemin, il est facile d'adapter cette simulation à un autre robot ou de simuler l'interaction entre plusieurs robots

Si l'installation a bien été faite, la simulation devrait atteindre 60 fps. Si ce n'est pas le cas, il faut éventuellement suivre les démarches d'installation de Gazebo 9 à nouveau.

### Lancement de RViz

RViz est un logiciel permettant de visualiser les données des capteurs de la plateforme. Nous l'utiliserons à la fois pour visualiser les données pendant la simulation et les essais réels.

Pour lancer RViz, exécuter `roslaunch prm_description prm_rviz.launch` dans un nouvel onglet. On notera l'absence du robot : il faut l'ajouter en appuyant sur `Add` puis en sélectionnant `RobotModel`.

[[images/tutoriel_4/Ajout_robot.png]]

Le modèle du robot devrait alors apparaître.

[[images/tutoriel_4/Robot_rviz.png]]

Pour visualiser les données du lidar, faire `Add` puis `LaserScan`. Pour obtenir une image, il faut en plus déplier le menu **LaserScan** et sélectionner le topic `/scan`. Un scan laser 2D devrait alors apparaître.

[[images/tutoriel_4/Sim_rviz_laser.png]]

  </p>
</details>

## Comment ça marche ?

Nous allons dans cette partie explorer le fonctionnement de la simulation ci-dessus pour comprendre son fonctionnement.

<details>
  <summary><code>Montrer cette partie</code></summary>
  <p>

- - -

### Visualisation des nodes et topics

Lancer dans des onglets différents la simulation prédédente :

- `roscore`
- `roslaunch prm_gazebo prm_world.launch`
- `roslaunch prm_description prm_rviz.launch` (en ajoutant le modèle du robot et le scan laser)

Nous allons exécuter une node supplémentaire permettant de visualiser les interactions entre Gazebo et RViz : `rosrun rqt_graph rqt_graph`. Pour plus d'informations sur cet outil, consulter la [page](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics) du wiki officiel de ROS.

Une nouvelle fenêtre devrait apparaître. Pour visualiser pleinement toutes les interactions, sélectionner `Nodes/Topics (active)` dans le menu déroulant à côté du boutton bleu **actualiser**.

[[images/tutoriel_4/Rqt_graph(1).png]]

Chaque oval est une **node**, et chaque rectangle représente un **topic** ; les flèches indiquent les directions des messages envoyés.

Nous allons publier un message qui contient une vitesse cible du robot. Dans un nouvel onglet du terminal, exécuter :

```bash
rostopic pub /cmd_vel geometry_msgs/Twist "linear:
  x: 0.5
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 1.0"
```

Le robot devrait se déplacer en cercle maintenant. Appuyer sur **actualiser** dans la fenêtre de visualisation maintenant : une nouvelle node et un nouveau topic sont apparus.

[[images/tutoriel_4/Rqt_graph(2).png]]

En effet, la commande `rostopic pub` créé une node (`/rostopic_11606_1589109273698` dans notre exemple) qui publie un message à travers le topic `/cmd_vel`. Or dans le modèle de notre robot, nous avons défini que ce topic définit la vitesse de notre robot (INSÉRER REF ICI) : le message est passé à la simulation (la node `/gazebo`) qui gère le modèle du robot. Dans le jargon de ROS, une node au bout d'une flèche est **abonnée** (**subscriber**) et une node qui est l'origine d'une flèche **publie** (**publisher**) un message.

Dernièrement, Gazebo utilise le controlleur différentiel des roues défini dans `/prm_description/urdf/prm.gazebo` pour commander les joints correspondant aux roues gauche et droite :

```xml
  <gazebo>
    <plugin name="differential_drive_controller" filename="libgazebo_ros_diff_drive.so">
      <legacyMode>false</legacyMode>
      <alwaysOn>true</alwaysOn>
      <updateRate>20</updateRate>
      <leftJoint>rev_left</leftJoint>
      <rightJoint>rev_right</rightJoint>
      <torque>0.078</torque>
      <commandTopic>cmd_vel</commandTopic>
      <odometryTopic>odom</odometryTopic>
      <odometryFrame>odom</odometryFrame>
      <robotBaseFrame>base_link</robotBaseFrame>
    </plugin>
  </gazebo>
```

C'est ici que l'on définit que le topic `/cmd_vel` contient la vitesse du robot. À partir de cette commande, le plugin `differential_drive_controller` effectue les calculs nécessaires pour respecter cette commande.

### L'arbre des transformées `/tf`

Les nodes `/gazebo` et `robot_state_publisher` (INSÉRER REF ICI) envoient tous les deux des messages à RViz de part `/tf`. Il s'agit de l'arbre des transformés, qui définit les transformées nécessaires pour passer d'un repère du modèle urdf à un autre (donc par exemple de pièce en pièce).

Ce topic est particulièrement important parce qu'il calcule de manière dynamique la position et l'orientation ces repères, qui donnent par exemple la position du robot, l'état de ses joints (caméra, roues...) et l'état des capteurs. Si `/tf` ne fonctionne pas correctement, RViz ne pourra pas par exemple déterminer la position des obstacles (que ce soit dans la simulation ou dans le monde réel) par rapport au scan laser.

Nous allons utiliser deux outils pour visualiser ces repères :

- `rqt_tf_tree` qui donne une visualisation en arbre similaire à celle des nodes et topics
- `TF` dans RViz qui représente les repères de `/tf` dans l'espace

#### Visualisation avec `rqt_tf_tree`

Dans un nouvel onglet, exécuter `rosrun rqt_tf_tree rqt_tf_tree` (sans fermer les fenêtres précédentes). Une nouvelle fenêtre apparaît, et une nouvelle node est ajoutée sur `rqt_graph`, abonnée à `/tf`.

[[images/tutoriel_4/Rqt_tf_tree.png]]



  </p>
</details>

  </p>
</details>