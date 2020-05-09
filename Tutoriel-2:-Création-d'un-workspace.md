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