Nous allons tout d'abord parler de la simulation dans un environnement virtuel, c'est à dire sous Gazebo. Dans lequel nous allons pouvoir tester la navigation du robot et voir son comportement.

## Simulation dans un environnement virtuel
Pour pouvoir simuler l'environnement de façon virtuel, nous allons utiliser gazebo pour visualiser le comportement du robot et rviz pour avoir les données des capteurs.
Il peut être intéressant de lancé `roscore` en tant que bonne pratique.
Ensuite, il faut lancé gazebo pour simuler l'environnement:
`roslaunch prm_gazebo prm_world.launch`
Dans lequel, on peut ajouter différent obstacle et voir l'évolution du robot.
Puis, il faut lancer rviz:
`prm_rviz.launch` 

RAJOUTER UNE IMAGE

## Simulation dans un environnement réel 