# Les fondamentaux de ROS

L'installation de ROS amène un [système de fichiers](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem) complexe. Pour le naviguer plus facilement, quelques outils en ligne de commande sont mis à disposition. Nous allons en présenter quelques-uns ici.

## Quelques commandes utiles

### `rospack`

`rospack` est un outil d'interaction avec les packages du système ROS. La commande `rospack fin [package_name]` renvoie le chemin d'installation du package souhaité. Si la procédure d'installation documentée ici a bien été suivie, `rospack fin prm_description` devrait renvoyer `~/prm_ws/src/prm_description`. Cette recherche est possible également avec les packages inclus avec l'installation de ROS (`roscpp`, etc.).

### `roscd`

`roscd` est l'équivalent de `cd` pour le système de fichiers ROS. `roscd prm_description` équivaut ainsi dans notre cas à `cd ~/prm_ws/src/prm_description`. Il est donc possible de naviguer à tout package correctement déclaré dans ROS.

### `rosls`

`rosls` est l'équivalent de `ls` pour le système de fichiers ROS. Cette commande liste le contenu d'un package ROS.

## Gestion des packages

A FAIRE (http://wiki.ros.org/ROS/Tutorials/CreatingPackage, http://wiki.ros.org/ROS/Tutorials/BuildingPackages)

## Les notions de `Node` et `Topic`

(http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes, http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

# Simulation du robot

Nous allons tout d'abord parler de la simulation dans un environnement virtuel, c'est à dire sous Gazebo. Dans lequel nous allons pouvoir tester la navigation du robot et voir son comportement.

## Simulation dans un environnement virtuel

Pour pouvoir simuler l'environnement de façon virtuel, nous allons utiliser Gazebo pour visualiser le robot et RViz pour obtenir les données des capteurs.

Pour lancer ROS, executer
`roscore`
dans un nouveau terminal. Cette étape n'est pas strictement nécessaire ici, mais il s'agit d'une bonne pratique pour se préparer au lancement de ROS sur deux machines différentes.

Ensuite, il faut lancer Gazebo pour simuler l'environnement:
`roslaunch prm_gazebo prm_world.launch`
`roslaunch` est la commande que nous allons utiliser pour lancer nos propres packages. Une commande simmilaire, `rosrun`, permet de lancer une node à la fois. `prm_gazebo` est le nom du package qu'on utilise ici (il est responsable de lancer la simulation du robot sur Gazebo). `prm_world.launch` est le fichier de lancement, qui lance Gazebo avec une monde simulé prédéfini et insère notre robot dans ce monde.



Dans lequel, on peut ajouter différent obstacle et voir l'évolution du robot.
Puis, il faut lancer rviz:
`prm_rviz.launch` 

RAJOUTER UNE IMAGE

## Simulation dans un environnement réel 