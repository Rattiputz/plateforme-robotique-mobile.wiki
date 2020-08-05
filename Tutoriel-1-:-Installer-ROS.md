## Préliminaires

Nous allons sur ce sujet définir comment installer ROS sur un ordinateur et sur une Raspberry Pi 4. En premier lieu, nous allons nous concentrer sur l'installation de ROS sur un ordinateur. Pour cela il est recommandé d'être sur Ubuntu 16.

## Installation de ROS sur un ordinateur

Nous allons dans ce tutoriel suivre l'[installation du site officiel](http://wiki.ros.org/kinetic/Installation/Ubuntu) dans lequel nous allons installer seulement ROS Kinetic. Pour pouvoir installer après Gazebo 9 qui nous permet une utilisation multi-coeurs que ne possède pas la version par défaut.

Pour cela, exécuter les commandes suivantes :

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt-get update
sudo apt-get -y install ros-kinetic-ros-base
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt-get -y install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt-get -y install python-rosdep
sudo rosdep init
rosdep update
```

Ceci permet d'ajouter les packages ROS à la liste des packages de notre système et permet d'installer la version de base de ROS.
Ensuite, nous installons Gazebo 9 et différents packages en suivant [la mise à jour des packages](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install) et [l'installation des différents packages](https://medium.com/@abhiksingla10/setting-up-ros-kinetic-and-gazebo-8-or-9-70f2231af21a) :

```bash
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install ros-kinetic-gazebo9-ros-pkgs ros-kinetic-gazebo9-ros-control ros-kinetic-gazebo9* 
sudo apt-get -y install ros-kinetic-catkin
sudo apt-get -y install ros-kinetic-controller-manager ros-kinetic-joint-state-controller ros-kinetic-joint-trajectory-controller ros-kinetic-rqt ros-kinetic-rqt-controller-manager ros-kinetic-rqt-joint-trajectory-controller ros-kinetic-ros-control ros-kinetic-rqt-gui
sudo apt-get -y install ros-kinetic-rqt-plot ros-kinetic-rqt-graph ros-kinetic-rqt-rviz ros-kinetic-rqt-tf-tree
sudo apt-get -y install ros-kinetic-gazebo9-ros ros-kinetic-kdl-conversions ros-kinetic-kdl-parser ros-kinetic-forward-command-controller ros-kinetic-tf-conversions ros-kinetic-xacro ros-kinetic-joint-state-publisher ros-kinetic-robot-state-publisher
sudo apt-get -y install ros-kinetic-ros-control ros-kinetic-ros-controllers
```

Ces packages seraient aussi installés avec le package `ros-kinetic-desktop-full`, à l'exception de gazebo9 (d'où l'installation manuelle).

De plus, il est nécessaire d'installer d'autres packages pour respectivement le bon lancement de rviz, le gmapping, le contrôle du robot au clavier, la navigation autonome et hectorSLAM:

```bash
sudo apt-get -y install ros-kinetic-joint-state-publisher ros-kinetic-joint-state-publisher-gui ros-kinetic-robot-state-publisher
sudo apt-get -y install ros-kinetic-gmapping
sudo apt-get -y install ros-kinetic-turtlebot
sudo apt-get -y install ros-kinetic-map-server ros-kinetic-amcl ros-kinetic-move-base
sudo apt-get -y install ros-kinetic-tf-conversions
```

Pour vérifier le bon fonctionnement de ROS lancer `roscore` dans un terminal. Puis vérifier le bon fonctionnement de gazebo en exécutant `gazebo` dans un terminal.

Certains outils sont également nécessaires (sur ordinateur comme sur Raspberry Pi) :

```bash
sudo apt-get install -y git gnome-terminal gparted
```

Gparted nous permet de partitionner des disques (pour agrandir notamment la partition de données de la Raspberry), et gnome-terminal permettra d'ouvrir plusieurs terminaux sur la même connexion ssh.

## Installation de ROS sur une Raspberry Pi 4
### Installation d'Ubuntu 16.04 Mate

Pour pouvoir utiliser ROS sur la carte Raspberry Pi 4, nous avons besoin en premier lieu d'installer Ubuntu Mate pour pouvoir l'utiliser. Nous allons suivre la démarche précisé dans ce [forum](https://ubuntu-mate.community/t/is-there-a-ubuntu-mate-for-raspberry-pi-4/19943/4).

#### Problèmes de connection

S'il y a des problèmes pour connecter la carte SD à l'ordinateur, la commande suivante devrait résoudre le problème:

```bash
sudo apt-get install --reinstall udisks2
sudo reboot
```
#### Rasbian Buster

Il faut télécharger [Rasbian Buster with desktop](https://www.raspberrypi.org/downloads/raspbian/). Puis le flasher sur une carte SD à l'aide d'un outil dédié tel que BalenaEtcher. Ensuite, sauvegarder le dossier `/boot` et `/rootfs/lib/modules` de l'image Rasbian.

#### Ubuntu

Supprimer le contenu de la carte SD et flasher [Ubuntu 16.04 Mate](https://ubuntu-mate.org/raspberry-pi/ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz) sur celle-ci. Remplacer le dossier /boot de Ubuntu par le dossier /boot de l'image Rasbian enregistrée. Puis, remplacer le dossier /rootfs/lib/modules de Ubuntu par le dossier Raspbian enregistré.

#### Partition

Pour pouvoir démarrer le système sur la Raspberry, il est nécessaire que la carte puisse distinguer la partition où est intégré le système. Pour cela, une solution est de changer le contenu du fichier cmdline.txt dans le dossier /boot par:

`dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait`

Normalement il faudrait changer le PARTUUID (ou le UUID) dans cette ligne de commande (identifie de manière unique une partition de données). Puisqu'il est apparement difficile de le trouver sur le système modifié (il ne démarre pas avant d'avoir renseigné le UUID), cette solution est plus simple : on renseigne à /boot que la prochaine partition sur la carte SD est /root. Le système devrait maintenant pouvoir démarrer sur la Raspberry Pi 4.

Il faut dernièrement démarrer une fois le système Ubuntu sur la carte SD pour effectuer la première mise en place (nous avons installé la version desktop).

#### Communication SSH

Pour s'assurer que la Raspberry Pi 4 démarre bien, nous allons mettre en place la communication SSH en s'appuyant sur la [vidéo explicative](https://www.youtube.com/watch?v=8qleH35Kgjk).

1. Insérer un fichier text brut vide nommé `ssh` sur PI_BOOT (attention à ne pas lui donner d'extension comme `.txt`. Il est possible de vérifier dans propriétés qu'il n'en a pas).

2. Dans l'onglet réseau sur l'ordinateur (Ubuntu), cliquer `Modification des connections...` -> `Ajouter` -> `Ethernet`, puis dans les paramètres IPv4 sélectionner "Partagé avec d'autres ordinateurs". Dans les paramètres IPv6, sélectionner "Ignorer".

3. Connecter la Raspberry Pi par ethernet et sélectionner la connection créée à l'étape 2 (il est judicieux de la nommer afin de la retrouver facilement). 
Pour trouver l'IP de l'ordinateur utiliser:
`hostname -I`
Puis avec l'IP trouvée faire:
`sudo nmap -sP -PI "IP"/24`

4. Trouver le nom de la Raspberry en exécutant `nano /media/"utilisateur"/PI_ROOT/etc/hostname` et le noter.

5. Etablir la connection en exécutant `sudo ssh -X prmraspi@"IP"` et entrer le mot de passe par défaut: raspberry.

6. Exécuter `gnome-terminal &` pour avoir plusieurs terminaux sur cette [même connection SSH](https://askubuntu.com/questions/332104/open-another-terminal-window-with-the-same-ssh-session-as-original-window). `ctrl+maj+t` permet d'ouvrir un nouvel onglet.

#### Modifier le mot de passe de la Raspberry

Étant donné la faible sécurité du réseau de l'école, il est mandatoire de changer le mot de passe pour éviter de donner l'accès root à un inconnu une fois connecté sur le réseau de l'école. Utiliser `sudo raspi-config` puis `Change User Password`.

#### Augmenter la taille de PI_ROOT

Avec la connection ssh exécuter `gparted` et augmenter la taille de la deuxième partition qui contient root. Sans cette étape il n'y aurait pas assez de place pour ROS.

### Installation de ROS

Il suffit de suivre la même démarche que sur ordinateur mais en passant par l'installation recommandée qui installe tous les packages nécessaires.

```bash
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'
sudo apt-key adv --keyserver 'hkp://keyserver.ubuntu.com:80' --recv-key C1CF6E31E6BADE8868B172B4F42ED6FBAB17C654
sudo apt-get update
sudo apt-get -y install ros-kinetic-desktop-full
echo "source /opt/ros/kinetic/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt-get -y install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential
sudo apt-get -y install python-rosdep
sudo rosdep init
rosdep update
```

Certains packages ne sont pas installés par défaut :

```bash
sudo apt-get -y install ros-kinetic-joint-state-publisher ros-kinetic-joint-state-publisher-gui ros-kinetic-robot-state-publisher
sudo apt-get -y install ros-kinetic-gmapping
sudo apt-get -y install ros-kinetic-turtlebot
sudo apt-get -y install ros-kinetic-map-server ros-kinetic-amcl ros-kinetic-move-base
sudo apt-get -y install ros-kinetic-tf-conversions
```

## Conclusion

ROS devrait maintenant être installé et fonctionnel sur l'ordinateur et le robot. Il est désormais possible de passer à la mise en place du workspace qui permet la mise en oeuvre du robot sous ROS.