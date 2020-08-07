# Les fondamentaux de ROS

<details>
  <summary><code>Montrer cette partie</code></summary>
  <p>

- - -

L'installation de ROS amène un [système de fichiers](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem) complexe. Pour le naviguer plus facilement, quelques outils en ligne de commande sont mis à disposition. Nous allons en présenter quelques-uns ici.

## Quelques commandes utiles

### `rospack`

`rospack` est un outil d'interaction avec les packages du système ROS. La commande `rospack find *nom du package*` renvoie le chemin d'installation du package souhaité. Si la procédure d'installation documentée ici a bien été suivie, `rospack find prm_description` devrait renvoyer `~/prm_ws/src/prm_description`. Cette recherche est possible également avec les packages inclus avec l'installation de ROS (`roscpp`, etc.).

### `roscd`

`roscd` est l'équivalent de `cd` pour le système de fichiers ROS. `roscd prm_description` équivaut ainsi dans notre cas à `cd ~/prm_ws/src/prm_description`. Il est donc possible de naviguer à tout package correctement déclaré dans ROS.

### `rosls`

`rosls` est l'équivalent de `ls` pour le système de fichiers ROS. Cette commande liste le contenu d'un package ROS.

## Gestion des packages

Pour avoir des instructions complètes sur comment créer un package, veuillez suivre [ce lien](http://wiki.ros.org/ROS/Tutorials/CreatingPackage).

Lorsqu'on créé un package ROS, plusieurs informations sont requises. Celles-ci se trouvent dans le fichier `package.xml` : nom, description, maintenance, dépendances etc. La commande `catkin_make` consulte automatiquement ce fichier pour installer éventuellement les packages manquants.

La structure générale des packages est volontairement assez libre (l'objectif de l'OSRF est un système robuste avec une grande flexibilité). Il existe cependant des bonnes pratiques qui facilitent le développement de robots, par exemple pour [le modèle urdf](https://answers.ros.org/question/12932/best-practice-urdf-descriptions-real-robots-gazebo-plugins-and-dependencies/).

## Les notions de `Node` et `Topic`

Veuillez consulter le wiki sur les [nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes) et [topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics) pour avoir une description complète de ces deux notions.

En simplifiant l'architecture de ROS, chaque package met à disposition du code qui sera executé par une ou plusieurs **nodes** qui transmettent et reçoivent des informations (**message**). Ces informations sont transmises par des chemins entre les nodes (**topics**). Nous allons explorer par la suite quelques exemples de nodes et topics.

Il est à noter que cette architecture n'est limitée que par la puissance de calcul attribuée à chaque node, et par la vitesse de transmission des données par les topics. Elle est donc particulièrement intéressante pour gérer un système de plusieurs unités de calcul séparées, par exemple en attribuant les tâches de gestion complexes à un ordinateur fixe qui donne des ordres à de nombreuses unités mobiles.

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

Pour lancer ROS, exécuter `roscore` dans un nouveau terminal. Cette étape n'est pas strictement nécessaire ici, mais il s'agit d'une bonne pratique pour se préparer au lancement de ROS sur plusieurs machines.

### Lancement de Gazebo

Ensuite, il faut lancer Gazebo pour simuler l'environnement : `roslaunch prm_gazebo prm_world.launch`.
`roslaunch` est la commande que nous allons utiliser pour lancer nos packages. En effet un fichier `.launch` peut avoir plusieurs fonctionnalités (lancer une node, lancer un autre fichier de lancement `.launch`, etc.), et cette commande exécute automatiquement toutes ces requêtes. Une commande simmilaire est `rosrun`, qui permet de lancer une node à la fois.

`prm_gazebo` est le nom du package qu'on utilise ici (il est responsable de lancer la simulation du robot sur Gazebo). `prm_world.launch` est le fichier de lancement, qui lance Gazebo avec une monde simulé prédéfini et insère notre robot dans ce monde.

_Remarque :_ pour ne pas se perdre dans les innombrables terminaux, utiliser `ctrl+maj+t` pour ouvrir un nouvel onglet dans une fenêtre de terminal. Cette astuce est particulièrement utile en ssh.

[[images/tutoriel_4/Sim_gazebo.png]]

Quelques points sont à noter sur le [fichier de lancement](/Rattiputz/plateforme-robotique-mobile/tree/master/prm_ws/src/prm_gazebo/launch/prm_world.launch) :

- la ligne `<arg name="world_name" value="$(find prm_gazebo)/worlds/turtlebot_playground.world"/>` précise quel environnement est utilisé. Nous avons choisi le monde par défaut de la plateforme **turtlebot** (qui sert de base à beaucoup d'exemples dans les tutoriels de ROS), mais en commentant cette ligne (et en décommentant la ligne `<!--arg name="world_name" value="$(find prm_gazebo)/worlds/prm.world"/-->`), le modèle 3D d'un garage très vaste est disponible pour tester la navigation autonome (**Attention :** la simulation de cet environnement est particulièrement gourmande en ressources, et elle s'effectue sur un seul coeur. L'ordinateur est donc susceptible de ralentir la simulation)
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

En effet, la commande `rostopic pub` créé une node (`/rostopic_11606_1589109273698` dans notre exemple) qui publie un **message** à travers le topic `/cmd_vel`. Dans le modèle de notre robot ce topic régit sur la vitesse de notre robot (voir code ci-dessous). Le message (de type `geometry_msgs/Twist`, prédéfini dans ROS) est ensuite envoyé à la simulation (la node `/gazebo`) qui gère le modèle du robot. Dans le vocabulaire de ROS, une node au bout d'une flèche est **abonnée** (**subscriber**) et une node qui est l'origine d'une flèche **publie** (**publisher**) un message.

Enfin Gazebo utilise le controlleur différentiel des roues défini dans `/prm_description/urdf/prm.gazebo` pour commander les joints correspondant aux roues gauche et droite :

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
Le plugin `differential_drive_controller` effectue les calculs nécessaires pour respecter la commande en vitesse  (`<commandTopic>cmd_vel</commandTopic>`) par le biais d'un controlleur PID virtuel. Son objectif est d'asservir le repère `odom` (donne la position, vitesse du robot) en vitesse de translation et de rotation selon la consigne publiée sur le topic `/cmd_vel`.

### L'arbre des transformées `/tf`

Les nodes `/gazebo` et `/robot_state_publisher` (`prm_description/prm_rviz.launch`) envoient tous les deux des messages à RViz de part `/tf`. Il s'agit de l'arbre des transformés, qui définit les transformées nécessaires pour passer d'un repère du modèle urdf à un autre (donc par exemple de pièce en pièce).

```xml
  <!-- send fake joint values -->
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">
    <param name="use_gui" value="True"/>
  </node>

  <!-- Combine joint values -->
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>
```

Il est nécessaire d'envoyer ces messages sans lesquels RViz ne pourrait pas reconstituer le modèle du robot. Dans la simulation nous utilisons un plugin qui publie les positions des joints automatiquement en fonction de leur position dans Gazebo.

Pour ensuite mettre en oeuvre le robot physique, il faut publier manuellement l'état de tous les joints pour que ROS puisse reconstituer le modèle du robot.

`/tf` est particulièrement important comme il calcule de manière dynamique la position et l'orientation ces repères, qui donnent par exemple la position du robot, l'état de ses joints (caméra, roues...) et l'état des capteurs. Si `/tf` ne fonctionne pas correctement, RViz ne pourra pas par exemple déterminer la position d'obstacles (que ce soit dans la simulation ou dans le monde réel) par rapport au robot.

Nous allons utiliser deux outils pour visualiser ces repères :

- `rqt_tf_tree` qui donne une visualisation en arbre similaire à celle des nodes et topics
- `TF` dans RViz qui représente les repères de `/tf` dans l'espace

#### Visualisation avec `rqt_tf_tree`

Dans un nouvel onglet, exécuter `rosrun rqt_tf_tree rqt_tf_tree` (sans fermer les fenêtres précédentes). Une nouvelle fenêtre apparaît, et une nouvelle node est ajoutée sur `rqt_graph`, abonnée à `/tf`.

[[images/tutoriel_4/Rqt_tf_tree.png]]

Nous retrouvons ici les repères liés aux liens définis dans le modèle urdf. En ce qui concerne notre robot, `base_link` est l'origine à partir de laquelle nous connaissons une transformée vers chaque repère.

Certains repères ne correspondent pas à une pièce du robot. Par exemple, `laser` est un repère indépendant de `laser_1`. Cette modification a été effectuée pour deux raisons :

- le fabricant du lidar donne l'orientation du repère `laser` par rapport au lidar pour que le scan 2D soit orienté de la bonne manière. Or `laser_1` a été généré automatiquement et définit la position du lidar sur le robot. Nous ne pouvons pas le modifier (par exemple le tourner, le déplacer) car cela engendrerait un déplacement ou une rotation de la pièce dans notre modèle. Le fait de définir un deuxième repère `laser` nous donne la liberté de le placer au centre du lidar (avec l'orientation précisée par le fabricant, voir figure ci-dessous) sans affecter de pièces du robot.

[[images/tutoriel_4/Rplidar_A1.png]]

- pour mettre en oeuvre Hector SLAM, un algorithme de SLAM, un prérequis est une transformée directe entre le lien de base et le repère lié au laser. Dans notre cas cette condition ne serait pas vérifiée car `laser_1` est séparé de `base_link` par deux liens.

Une autre transformée est présente ici, de `odom` vers `base_link`. `odom` est le repère lié à **l'odométrie** qui estime la position du robot dans l'espace. Le calcul des coordonnées du repère `odom` peut s'effectuer soit avec les capteurs (une approche probabiliste qui repère le scan laser du lidar par rapport à l'environnement connu pour en déduire la position du robot, **hector SLAM** par exemple), soit en utilisant les données sur le déplacement du robot (les codeurs sur les roues du robot permettent d'obtenir la vitesse du robot à tout temps. En l'intégrant sur le temps, on retrouve le chemin qu'a parcouru le robot, **gmapping** par exemple).

Étant donné que nous sommes en simulation ce repère est exact, c'est à dire qu'il donne la position exacte de `base_link` par rapport à l'origine. Un algorithme de cartographie peut alors déssiner une carte de l'environnement avec le scan 2D, puisque une transformée existe entre l'origine de la carte (que l'on fixera au repère `odom`) et le repère `laser`. Cette procédure sera explorée plus en détail dans le **Tutoriel 5**.

Dernièrement, cet outil nous indique les détails des transformées entre les différents repères. Une donnée intéressante est `Average rate`, la fréquence d'actualisation des repères. Pour illustrer ce propos, dans la fenêtre RViz le robot est encore en train de suivre une trajectoire circulaire. Les roues et la caméra sont visiblement en retard, ce qui est lié au fait que leur fréquence d'actualisation (10 Hz) est 100 fois inférieure à la fréquence d'actualisation des joints fixes (1000 Hz).

### Visualisation avec `TF`

De la même manière que nous avons visualisé le scan laser dans RViz, il est possible d'ajouter une représentation des repères dans l'espace. Pour cela cliquer sur `Add` dans RViz et sélectionner `TF`. Un nouvel onglet devrait apparaître. Il est conseillable de le configurer de la manière suivante (pour augmenter la visibilité) : 

[[images/tutoriel_4/Config_TF.png]]

Le résulat est le suivant :

[[images/tutoriel_4/TF_rviz.png]]

Les repères sont représentes dans l'espace, et les transformées sont tracées dynamiquement sous forme de flèches. Il est à noter que l'orientation des repères de la caméra et du laser sont selon x vers le devant du robot, donc que ces données seront représentées correctement en simulation et dans le cas réel. Pour vérifier l'orientation de la caméra, faire `Add` puis `Camera` et choisir `/prm/rpicam/image_raw` comme `Image Topic`.

[[images/tutoriel_4/Sim_rviz_camera.png]]

Cette représentation est donc très utile pour l'orientation des capteurs et pour visualiser le fonctionnement des algorithmes de SLAM, qui reposent sur le placement du repère de la carte par rapport au repère d'odométrie.

  </p>
</details>

  </p>
</details>

# Conclusion

ROS est un framework qui unifie les interactions entre les composantes de notre robot. La navigation au sein de ROS est facilitée par les nombreuses commandes qui permettent d'explorer les packages.

Le modèle urdf du robot défini précédemment nous permet une simulation complète du robot dans un environnement virtuel. Le robot est représenté par une succession de repères, statiques ou dynamiques, dont la position est calculée en temps réel.