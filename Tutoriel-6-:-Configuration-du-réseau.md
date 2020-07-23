# Introduction

ROS propose un uniformisé pour effectuer les instructions passées au système (**Nodes** et **Topics**). Mais ce système n'est pas obligatoirement limité à une machine : plusieurs ordinateurs peuvent opérer sur le même réseau ROS. Nous allons voir ici les étapes pour configurer notre robot pour permettre la communication entre la Raspberry Pi, un autre système ROS (un ordinateur avec Ubuntu 16.04 par exemple) et un microprocesseur (sans ROS).

# Relier deux systèmes ROS
## Détail de la démarche

Tout d'abord il faut déterminer l'adresse IP de notre ordinateur. Nous pouvons le faire avec la commande

```bash
ifconfig
```

Chaque robot aura une adresse IP fixe (donc connue). Nous allons donner un nom à ces adresses pour ne pas avoir à les écrire à chaque fois :

```bash
sudo nano /etc/hosts # Editeur de texte en fenêtre de commande
```

puis ajouter :

```bash
# Adresses IP ROS
*IP de l'ordinateur*       pc-ros1
*IP de la rasperry*        raspberry-ros1
```

Les noms ci-dessus sont modifiables et l'intérêt est de donner des noms significatifs aux adresses IP. Ces modifications sont à effectuer sur le robot et sur ordinateur.

Maintenant il faut configurer ROS afin de définir qui est maître ou esclave. Dans notre exemple, le maître sera l'ordinateur et l'esclave la Raspberry Pi (donc notre robot). Sur l'ordinateur, ajouter à `~/.bashrc` :

```bash
# Definition maitre - esclave
export ROS_HOSTNAME=pc-ros
export ROS_MASTER_URI=http://pc-ros:11311
```

Sur la Raspberry, ajouter à `~/.bashrc` :

```bash
# Definition maitre - esclave
export ROS_HOSTNAME=raspberry-1
export ROS_MASTER_URI=http://pc-ros:11311
```

Le fichier `~/.bashrc` est executé au démarrage de la fenêtre de commande. Il faut donc fermer la fenêtre de commande puis l'ouvrir pour tester si tout fonctionne correctement.
Sur les deux systèmes, utiliser `ping rasperry-ros1` (respectivement `ping pc-ros1`) pour vérifier que les adresses IP soient les bonnes. Ensuite, sur le maître lancer dans deux onglets différents :

```bash
roscore
rostopic pub /test std_msgs/Float32 5.0
```

Sur la Raspberry la commande `rostopic echo /test` devrait alors renvoyer la valeur `5.0`.

_Remarque :_ pour utiliser ROS sur un des systèmes configurés, il faut commenter les lignes

```bash
export ROS_HOSTNAME=pc-ros
export ROS_MASTER_URI=http://pc-ros:11311
```

de `~/.bashrc` de l'ordinateur en question (sinon `roscore` renvoit un message d'erreur).

# Relier une Raspberry Pi à un microprocesseur
## Bases de la communication série sur Raspberry Pi

Nous n'allons pas utiliser ROS sur le microprocesseur. Il est donc nécessaire d'établir une connexion série (UART dans notre cas).

Un port UART ne nécessite que deux broches sur la Raspberry Pi et sur le microprocesseur. S'agissant d'une liaison asynchrone (pas de clock qui synchronise l'envoi des données) une broche de transmission (**Tx**) de la Raspberry Pi est reliée à une broche de réception (**Rx**) du microcontrôleur, et vice-versa. Il est possible d'obtenir la configuration de chaque port avec la commande `dtoverlay -h uart*numéro d'UART*` :

[[images/tutoriel_6/Config_uart.png]]

Pour plus d'informations, utiliser `nano /boot/overlays/README`. Les fonctions alternatives des pins de la Raspberry peuvent être affichéesavec `raspi-gpio funcs`.

Chaque voie de communication est répertoriée dans le dossier `/dev` du système de fichier Linux. La commande `ls /dev`  affiche :

[[images/tutoriel_6/Ls_dev.png]]

Ici `ttyAMA0` et `ttyAMA1` nous intéressent tout particulièrement puisque ces ports correspondent à des liaisons série.

## Mise en oeuvre sur le robot

Sur la Raspberry Pi nous avons sélectionné le port UART5 pour transmettre les données (broches 32 et 33). Or par défaut seul le port UART0 est configuré en UART, il faut donc configurer les ports UART3 et UART5.

Pour cela, il faut ajouter une ligne à `/boot/config.txt` :

```bash
# Enable UART
dtoverlay=uart3 # GPS
dtoverlay=uart5 # uC
```

Les ports série sont alors activés, mais leur nom n'est pas fixé : `ttyAMA1` et `ttyAMA2` doivent d'abord être associés à des liens symboliques (**symlink**) afin de les utiliser de manière fiable. Pour cela, nous allons créer une règle pour le gestionnaire des appareils (**/dev**).

Tout d'abord il faut activer un port à la fois (`dtoverlay=uart3` puis `dtoverlay=uart5`) et récupérer les propriétés de ces ports avec `udev adm info --name=/dev/ttyAMA*insérer numéro ici* --attribute-walk` :

[[images/tutoriel_6/Udev_info.png]]

Nous allons utiliser le paramètre **KERNELS** (ici `"fe201a00"`) du parent pour identifier le port série (ici uart5). Puis, en utilisant la commande `sudo nano /etc/udev/rules.d/00-my.rules`, nous allons ajouter des liens symboliques aux ports série :

```bash
SUBSYSTEM=="tty", KERNELS=="fe201600.serial", SYMLINK+="ttyAMA_com_gps"
SUBSYSTEM=="tty", KERNELS=="fe201a00.serial", SYMLINK+="ttyAMA_com_uc"
```

Dernièrement ces modifications peuvent être appliquées en effectuant `sudo udevadm trigger`. Pour vérifier que les liens symboliques sont fonctionnelles, utiliser `ls -l /dev/ttyAMA*`. Les nouveaux liens devraient apparaître dans la liste des ports.

## Réception de messsages sur Raspberry Pi

Nous allons interfacer le port série uart5 avec un script qui passera l'information dans le bon format à ROS. À cette fin n'importe quel langage de programmation qui a des bibliothèques pour interfacer avec un port série et ROS, nous utiliserons le python dans cet exemple. Le script suivant ouvre une connection série simple :

```python
import serial
from time import sleep

ser = serial.Serial ("/dev/ttyAMA_com_uc", 9600)    #ouverture du port

while True:
    received_data = ser.read()              #lecture du port serie
    sleep(0.03)
    data_left = ser.inWaiting()             #verification du dernier octet
    received_data += ser.read(data_left)
    print (received_data)                   #impression des donnees
```

Pour envoyer des données, la commande `serial.write()` peut être utilisée :

```python
import serial
from time import sleep

ser = serial.Serial("/dev/ttyAMA_com_uc",9600)
ser.write("Hello World")
```

