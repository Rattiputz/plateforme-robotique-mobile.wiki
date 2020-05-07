# Qu'est-ce qu'est un modèle URDF?

La première étape vers le contrôle d'un robot à l'aide de ROS est l'obtention d'un modèle numérique du robot. Nous utiliserons celui-ci pour deux choses principalement :

- la représentation du robot et des données capteurs dans RViz
- la simulation complète du robot dans Gazebo (pour le développement uniquement)

Le langage de programmation utilisé pour ce modèle est le XML.

## Le modèle 3D

Bien qu'on peut générer le modèle urdf manuellement, nous utiliserons un logiciel de CAO (conception assistée par ordinateur) pour concevoir le robot. La procédure complète est décrite par `générer_urdf.txt` dans [/CAO](/Rattiputz/plateforme-robotique-mobile/tree/master/CAO).

[[images/tutoriel_3/Fusion_model.png]]

Le plugin [fusion2urdf](https://github.com/syuntoku14/fusion2urdf) permet de convertir le modèle 3D de Fusion 360 en un modèle urdf. Il est important de créer une copie du fichier avant de lancer le script.

[[images/tutoriel_3/Urdf_generation(1).png]]

[[images/tutoriel_3/Urdf_generation(2).png]]

Le dossier généré par le script contient un modèle urdf complet du robot.

[[images/tutoriel_3/Urdf_generation(3).png]]

## Structure de l'urdf

### Fichiers générés par fusion2urdf

Le plugin fusion2urdf génère directement un modèle urdf prêt à l'emploi (il peut être lancé dans Gazebo et RViz), mais nous allons utiliser le code XML généré pour mettre à jour notre modèle existant.

[[images/tutoriel_3/Sortie_plugin.png]]

Le dossier meshes contient les fichiers .stl (format standard industriel pour corps volumétriques) qui composent le modèle 3D du robot.

[[images/tutoriel_3/Meshes_urdf.png]]

Ces corps ne constituent pas en eux-mêmes un robot : les fichiers .stl ne contiennent pas d'informations sur la manière de les _joindre_ ; c'est le rôle de l'urdf.

[[images/tutoriel_3/Contenu_urdf.png]]

Chaque fichier a un rôle différent ici :

- `PRM_components_urdf.xacro` contient l'information sur les **liens** (`link` en anglais), les pièces du robot (le nom peut pretter à confusion). Ces **liens** sont reliés par des **joints**, ce qui permet de définir la géometrie du robot
- `PRM_components_urdf.trans` introduit la notion de **transmission**. Il s'agit d'interfaces avec les logiciels de simulation qui permettent d'imposer par exemple des forces ou des vitesses à des liaisons afin d'animer le robot
- `PRM_components_urdf.gazebo` est l'interface avec Gazebo qui définit les propriétés des composantes actives du robot (capteurs par exemple)
- `materials.xacro` contient des informations qui définissent les matériaux pour l'apparence

### Comparaison avec notre robot

Malgré le fait qu'il est possible de charger ce modèle dans Gazebo (les fichiers de lancement étant générés automatiquement), nous n'allons utiliser que le contenu pour mettre à jour le modèle de notre robot. Cette méthode a plusieurs avantages :

1. Tant que la nomenclature est respectée dans Fusion 360, une modification même complexe dans la disposition/géométrie du robot ne génère pas un modèle urdf fautif
2. Les capteurs et certaines pièces doivent être définis manuellement pour le bon fonctionnement en simulation, d'où une intervention manuelle mène à un modèle plus robuste

Le workspace `prm_ws` créé dans le **Tutoriel 2** contient tous les packages nécessaires à la simulation. Ils sont accessibles dans `/prm_ws/src` et tout travail sur le robot passe par la modification de ces fichiers source.
Nous allons nous intéresser au package `prm_description`.

[[images/tutoriel_3/Prm_description.png]]

Comme tout autre package il contient :

- un manifeste (ici `package.xml`) qui contient une description, les dépendances et infos générales sur le package
- des fichiers de lancement dans `prm_description/launch`

Nous retrouvons d'autre part un modèle urdf (défini par `prm_description/meshes` et `prm_description/urdf`), cette fois celui utilisé pour la simulation du robot.

[[images/tutoriel_3/Urdf_reel.png]]

La nomenclature des fichiers a été simplifiée, avec quelques particularités :

- `prm.xacro` contient les **liens**, **joints** et **transmissions** dans l'ordre de `PRM_components_urdf.xacro`
- `prm.gazebo` contient les données de simulation des capteurs et des roues dans Gazebo
- `materials.xacro` définit quelques couleurs (pas utilisé)
- `macros.xacro` définit des macros pour simplifier l'écriture du modèle (pas utilisé)

Le dernier fichier que contient `prm_description` est `prm_reel.xacro`. Celui-ci est identique à `prm.xacro`, sauf que la ligne

`<xacro:include filename="$(find prm_description)/urdf/prm_reel.gazebo" />`

est commentée. Cette modification permet de charger le modèle dans RViz sans utiliser de controlleurs (entité qui communique des données à ROS) simulés. Nous pourrons ainsi écrire nos propres controlleurs pour transmettre à ROS les données des capteurs qui sont physiquement sur le robot.

# Mettre à jour le modèle URDF
## Quelques ressources utiles

- Téléchargement de [Fusion 360](https://www.autodesk.com/products/fusion-360/students-teachers-educators) pour l'éducation
- Repository git de [fusion2urdf](https://github.com/syuntoku14/fusion2urdf)