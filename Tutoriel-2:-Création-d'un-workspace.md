## Création

Pour pouvoir simuler et commander un robot il faut tout d'abord, créer un workspace où le modèle du robot est défini. Nous allons suivre le [tutoriel](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment) défini sur le wiki de ROS. Pour créer un nouveau workspace il suffit d'exécuter ses lignes sur un terminal:

```bash
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```

Pour qu'à chaque fois qu'on source le répertoire du workspace au lancement d'un terminal il est nécessaire d'ajouter `source ~/catkin_ws/devel/setup.bash` à `~/.bashrc`. La commande suivante permet de vérifier la bonne configuration du workspace:

```bash
$ echo $ROS_PACKAGE_PATH
/home/youruser/catkin_ws/src:/opt/ros/kinetic/share
```

Pour pouvoir utiliser le modèle du robot défini dans le cadre de notre étude il suffit de remplacer le dossier source d'un workspace `~/prm_ws` par le [dossier source](/Rattiputz/plateforme-robotique-mobile/tree/master/prm_ws) puis d'exécuter `catkin_make -DCMAKE_BUILD_TYPE=Release` (`-DCMAKE_BUILD_TYPE=Release` semble en fait très important pour compiler les packages de manière optimisée). Il faut évidemment penser à sourcer ce workspace.

La procédure complète est la suivante :

```bash
git clone https://github.com/Rattiputz/plateforme-robotique-mobile.git ~/plateforme-robotique-mobile
mkdir -p ~/prm_ws/src
cp -r ~/plateforme-robotique-mobile/prm_ws/src ~/prm_ws/
cd ~/prm_ws
catkin_make -DCMAKE_BUILD_TYPE=Release
echo "source ~/prm_ws/devel/setup.bash" >> ~/.bashrc
```

**Important :** ne pas utiliser `sudo` pour exécuter ces commandes, ce qui aurait pour conséquence de rendre le workspace inaccessible par ROS, qui n'utilise pas systématiquement `sudo`.

__Remarque :__ si une opération manuelle (ajout, modification...) des packages empêche leur détection par ROS, la commande `rospack profile` permet d'effectuer la détection de ces packages.

## Explication

Avec les démarches ci-dessus nous avons créé un workspace, c'est-à-dire :

- nous avons répertoire de travail sur le disque, identique sur l'ordinateur et notre robot. Il nous permet d'exécuter des programmes sur l'ordinateur ou le robot pour la mise en oeuvre de la navigation, des capteurs etc.
- le workspace est accessible de partout dans le système. Comme nous exécutons `source ~/.../devel/setup.bash` à chaque ouverture de terminal, ROS connait la localisation de notre workspace sur le disque à tout moment, et sur chaque ordinateur sur lequel est installé ce même workspace. Nous pouvons ainsi exécuter nos programmes sur l'ordinateur de notre choix dans différents scénarios (robot esclave d'un ordinateur sur le réseau ; 1 robot maître, plusieurs robots esclaves etc.)
- il est facile d'actualiser nos programmes. Il suffit d'actualiser `/src` dans chaque workspace pour que tous les ordinateurs aient la version la plus récente du travail effectué