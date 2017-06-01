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
(La numérotation du groupe 14 sera Les 500 premiers numéros de chaque fonction.)               
                
15XX - Secrétaire           
25XX - Ouvriers            
35XX - Comptabilité          
45XX - Commerciaux             
55XX - Direction 

![réseau](https://github.com/jonathannoel/Projet_Administration-System-Reseau/blob/master/docker-voip/docker-voip/next3.png)              
                
Afin de mettre en place cette numérotation, il faut aller configurer le fichier `/etc/asterisk/users.conf `afin d'encoder les personnes. Afin d'avoir un exemple, vous pouvez aller jeter un coup d'œil sur le fichier `user.conf `dans le dossier `docker-voip` du Github. Une chose importante est qu'il faut assigner un contexte à chaque personne.           
Ce contexte sera configurer dans le fichier `/etc/asterisk/extensions.conf `. Ce contexte permettra de router les appels concernant ces contextes. C'est, par exemple, dans ce fichier que nous interdisons les ouvriers à appeler la direction et donc de rediriger l'appel vers la secrétaire. Il y a de même un [exemple](https://github.com/jonathannoel/Projet_Administration-System-Reseau/blob/master/docker-voip/docker-voip/extensions.conf) dans le dossier Github.                         

