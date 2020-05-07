# Qu'est-ce qu'est un modèle URDF?

<details>
  <summary>Montrer cette partie</summary>
  <p>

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

  </p>
</details>

# Mettre à jour le modèle URDF

<details open>
  <summary>Montrer cette partie</summary>
  <p>

## Quelques ressources utiles

- Téléchargement de [Fusion 360](https://www.autodesk.com/products/fusion-360/students-teachers-educators) pour l'éducation
- Repository git de [fusion2urdf](https://github.com/syuntoku14/fusion2urdf)

## Prérequis

Nous supposons que le plugin fusion2urdf a été installé sur Fusion 360 (Windows) et que l'execution a été effectuée sur une copie du modèle 3D nommée `PRM_components_urdf` (**Attention :** veiller à ce que l'unité soit le millimètre). Le dossier généré par fusion2urdf doit s'appeler `PRM_components_urdf_description`. La dernière mise à jour du plugin doit être ultérieure au 01/04/2020.

Nous supposons également qu'un workspace `prm_ws` a été créé dans `~/` avec le fichier source de ce repository. Nous utiliserons ici le package `prm_description`.

## Mise à jour des .stl

La première étape est de remplacer les anciens fichiers .stl avec les nouveaux fichiers générés, en particulier lorsque la géométrie ou la position du robot ont changé.

Pour cela, supprimer le contenu de `prm_description/meshes` (en le sauvegardant éventuellement) et le remplacer par le contenu de `PRM_components_urdf_description/meshes`. Veiller à ce que les nouveaux fichiers .stl soient des **binary** (et non pas **ASCII**). La version la plus récente du plugin devrait le faire automatiquement.

_Remarque :_ le nom des fichiers .stl contient leur numéro de version de Fusion 360. Nous avons fait le choix de nous adapter à cette nommenclature, mais il est envisageable de changer le nom de ces fichiers manuellement pour ne pas inclure le numéro de version afin de ne pas devoir modifier les noms des pièces établis dans le modèle urdf.

## Mise à jour de `prm.xacro`

Il s'agit de la plus grande modification du modèle. Les données viennent du fichier `PRM_components_urdf_description/urdf/PRM_components_urdf.xacro`.

### 1. **Modification des liens**

[[images/tutoriel_3/Urdf_reel_lien.png]]

Un [**lien**](http://wiki.ros.org/urdf/XML/link) comporte toutes les données nécessaires à la représentation d'une pièce dans un logiciel de simulation :

- des données inertielles dont l'origine inertielle, la masse et la matrice inertielle
- des informations pour la visualisation de la pièce (origine de la pièce et modèle 3D)
- la collision (origine de la pièce et modèle 3D). Il est possible de la renseigner manuellement pour simplifier la simulation (cylindre pour remplacer une roue complexe, etc.)

Une particularité du `base_link` est l'attribut `<pose>` : il définit en coordonnées absolues le placement initial du robot (xyz - rpy).

Un lien est notamment représenté par un repère ajouté automatiquement au modèle du robot. Les pièces **enfant** (qui sont liés à cette pièce) sont représentés par des repères placés en coordonnées relatives par rapport au repère du **parent**. Ainsi les attributs `<origin>` sont en fait en coordonnées relatives.

Pour mettre à jour les **liens** :

1. Changer le paramètre <mesh filename="[...]"/> pour qu'il corresponde au chemin vers les .stl du workspace (dans notre cas <mesh filename="package://prm_description/meshes/[nom du fichier ici]"/>). Le matériau par défaut peut être supprimé.
2. Remplacer les origines de `<inertial>`, `<visual>` et `<collision>` par les nouvelles valeurs (les deux dernières sont identiques), puis remplacer la masse et matrice d'inertie de `<inertial>` par les nouvelles valeurs.

_Remarque :_ ne pas effectuer cette démarche pour `stem` et `caster`, nous allons les éditer manuellement par la suite.

### 2. **Modification des joints et transmissions**

[[images/tutoriel_3/Urdf_reel_joint.png]]

Un [**joint**](http://wiki.ros.org/urdf/XML/joint) est l'équivalent d'une liaison en Sciences de l'Ingénieur. On lui donne un nom qui l'identifie de manière unique et un type qui definit ses degrés de liberté.

- l'attribut `origin` définit la position et l'orientation de liaison en coordonnées relatives
- les attributs `<parent>` et `<child>` définissent les deux pièces liées par le **joint**

En fonction du type de liaison d'autres attributs peuvent s'ajouter :

- `<axis>` définit l'axe de rotation d'une liaison pivot
- `<limit>` peut imposer des limites angulaires ou d'effort par exemple à une liaison (pour simuler un servo qui limite sa rotation à [-π/2;π/2] par exemple)

Une [**transmission**](http://wiki.ros.org/urdf/XML/Transmission) définit les propriétés d'un joint pour ajouter par exemple une réduction mécanique à une liaison. Il peut exister plusieurs types de transmissions, basées par exemple sur les efforts ou encore sur la vitesse s'exerçant sur un **joint**.

Pour mettre à jour les **joints** et **transmissions** :

1. Actualiser l'attribut `<origin>` des joints (sauf pour `caster`).
2. Changer éventuellement l'axe de rotation de certains joints en veillant à 


  </p>
</details>