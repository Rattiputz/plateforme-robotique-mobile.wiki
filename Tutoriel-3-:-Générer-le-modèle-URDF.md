## Un quoi?

La première étape vers le contrôle d'un robot à l'aide de ROS est l'obtention d'un modèle numérique du robot. Nous utiliserons celui-ci pour deux choses principalement :

- la représentation du robot et des données capteurs dans RViz
- la simulation complète du robot dans Gazebo (pour le développement uniquement)

Le langage de programmation utilisé pour ce modèle est le XML.

## Le modèle 3D

Bien qu'on peut générer le modèle urdf manuellement, nous utiliserons un logiciel de CAO (conception assistée par ordinateur) pour concevoir le robot. Il est important de créer

[[images/Fusion_model.png]]

Le plugin [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) permet de convertir le modèle 3D de Fusion 360 en un modèle urdf. Il est important de créer une copie du fichier avant de lancer le script.

[[images/Urdf_generation(1).png]]

La procédure complète est décrite dans `générer_urdf.txt` [/CAO](/Rattiputz/plateforme-robotique-mobile/tree/master/CAO).