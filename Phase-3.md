## Mise en place d'un serveur VoIp

Pour cette partie, nous avons mis en place un moyen de communication VoIp à l'aide d'Asterisk.      
Asterisk est un des moyens de mettre en place ce type de service. Il en existe plusieurs comme .........          

Donc dans notre cas, nous utilisons une image 'Ubuntu' et, sur celle-ci, nous installons tous les outils nécessaire au bon fonctionnement de la compilation du logiciel. On lance donc la commande :            
`apt-get update && apt-get upgrade `         
Afin de mettre l'image Ubuntu à jour et :                  
`apt-get install build-essential libxml2-dev libncurses5-dev libsqlite3-dev libssl-dev     `      
Afin d'installer les outils nécessaires au bon déroulement de l'installation.

Ensuite, il est nécessaire de télécharger le paquet compressé nécessaire à l'installation et on le dezippe.        
`wget http://downloads.asterisk.org/pub/telephony/asterisk/releases/asterisk-14.4.0.tar.gz`
Par la suite, en allant dans le dossier, il est nécessaire de compiler le programme avec `./configure` et lorsque tout est compilé, nous allons utiliser les commandes dans cet ordre précis :         
`make`               
`make install`               
`make samples`            
`make config`                 

Par la suite, il faut mettre en place les configurations nécessaires au bon fonctionnement de notre réseaux VoIp.             
La première chose à mettre en place est un plan de numérotation.     
Dans notre cas, nous avons choisi de répartir les différentes fonctions de l'entreprise comme cela :          
De plus, nous avons fusionner avec l'entreprise du Groupe 14, c'est pour cela que nous nous sommes mis d'accord.          
                


