# Mission Bonus:
## Objectif de la mission bonus:
La mission bonus consiste à mettre en place un système de stockage facilement accessible aux employés, de sorte que:
* chaque employé possède son propre espace de stockage
* des groupes d'employés sont mis en place et chaque employé du groupe a accès à un dossier partagé avec les autres employés du groupe
* Les employés doivent pouvoir accéder facilement à cet espace de stockage. Pour ce faire, cet espace de stockage doit apparaitre dans l’explorateur de fichier.
* Les employés doivent pouvoir accéder à cet espace de stockage lorsqu'ils sont en déplacement.
* Le système doit pouvoir être sauvegardé facilement.

## Solution
Nous avons choisi d'utiliser "owncloud". Il utilise le protocole webdav, grace auquel l'intégration à l'explorateur de fichier serra aisée.

De plus, ownclod possède une interface graphique, ce qui va permettre aux utilisaterus de se connecter depuis n'importe quel PC, idéal en déplacement.

## Déploiement:
Nous avons utilisé l'image officielle docker de owncloud -->pull docker owncloud
Après l'avoir pull, nous lançons la commande run suivante:

    docker run -p 80:80 -p 443:443 -d -v/home/dam/owncloud/data:/var/www/html owncloud 

Les données des utilisateurs créés (data/config) se trouvent dans le dossier /var/www/html. Nous avons donc fait en sorte d'avoir une persistance de ces données en cas de crash système. En effet, si le container est arrêté, les données sont effacées.

L'attribut "-v" nous permet d'avoir une persistance des données en cas de crash du container/serveurs mais aussi de pouvoir sortir les données du container. Grâce à ceci, nous pouvoir faire un(e) backup/copie de ce dossier vers un serveur externe. 

Nous pourrions utiliser "rsync" sur ce dossier afin d'optimiser la sauvegarde. 

## Création d'utilisateurs:
Dans un premier temps, nous nous connectons via l'interface web afin dé définir groupes et utilisateurs. Chaque utilisateur a son dossier racine qu'il peut gérer. Un dossier peut être partagé entre différents utilisateurs ou différents groupes. On peut aussi définir les droits d'accès (lecture/écriture) sur chaque dossier/fichier.



## Intégration à l'explorateur de fichier windows 7:

Nous devons faire 2 petites manipulations permettant l'accès aux dossier distants de façon native. Tout d'abord, il faut modifier le registre:

    "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\BasicAuthLevel" 

Mettre sur 2 au lieu de 1.
Ensuite il faut activer le service web --> démarrer, service, webservice-->démarer

Nous pouvons enfin mapper notre lecteur. Pour ce faire, aller dans "ordinateur", puis "connecter un lecteur réseau". Dans le champs du dossier, indiquer notre dossier distant, ici "\\79.137.39.33\remote.php\webdav" puis se connecter avec le nom d'utilisateur et mot de passe adéquat. 

Chaque employé a son nom d’utilisateur et son mot de passe.

## Accès en déplacement:
Il y a 2 solutions pour un employé d'accéder à son dossier distant en déplacement:
1. Se connecter via navigateur web. On entre "http://79.137.39.33/index.php/login" et on indique nom d'utilisateur et mot de passe
2. Via l'application "owncloud" sur smartphone, on indique l'ip, le nom d'utilisateur et mot de passe.

## Améliorations:
Nous voulions intégrer HTTPS dans owncloud pour une meilleure sécurité mais impossible pour le moment. Le problème se situe au moment de redémarrer Apache2 dans le container, celui-ci relance le container et efface la configuration.

Après avoir tenté de sauvegarder le dossier de config (/etc/apache2/sites-available) avec run -v, le container refuse de démarrer... Nous continuons de chercher une solution à ce problème.

### Bibliographie:
[https://www.it-connect.fr/connexion-en-webdav-a-owncloud-sous-windows/](https://www.it-connect.fr/connexion-en-webdav-a-owncloud-sous-windows/)

[https://www.extrem-network.com/2015/12/19/owncloud-modifier-lemplacement-repertoire-data/](https://www.extrem-network.com/2015/12/19/owncloud-modifier-lemplacement-repertoire-data/)

[https://www.it-connect.fr/securiser-owncloud-par-httpsssl/](https://www.it-connect.fr/securiser-owncloud-par-httpsssl/)