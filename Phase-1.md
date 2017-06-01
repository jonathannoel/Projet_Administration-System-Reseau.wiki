## Objectif de cette phase
L'objectif de la phase 1 à été de mettre en place un serveur web et un serveur DNS. De même, le serveur web devrait pouvoir communiquer avec un base de donnée.

## Avancement
Au 15/03/17, une partie de l'objectif à été atteint mais, malheureusement, tout n'est pas encore fonctionnel. Le serveur web est en partie terminé. Il ne manque plus qu'a lier le site b2b.wt11.ephec-ti.be à la base de données.
Au niveau du serveur Dns, il en est de même, il n'est pas totalement fonctionnel. Nous ne trouvons pas encore la solution mais pour la phase2, ce sera surement conclut. 

Au 09/04/17 & 18/04/17, le serveur Apache a été stabilisé. Les trois sites : wt11.ephec-ti.be, b2b.wt11.ephec-ti.be, intranet.wt11.ephec-ti.be sont désormais accessibles. De même, le service https est fonctionnel pour wt11.ephec-ti.be, celui-ci sera ajouté sur les deux autres sites dans les plus brefs délais. 

## Comment mettre le serveur Web et Dns en place ? 
Premièrement, nous allons commencer par le serveur Web. Dans notre cas, nous utiliserons Apache2, service avec lequel nous sommes le plus familier. 

### Serveur Web
Mise en place -> Que devons nous ajouter dans notre serveur Apache pour que celui-ci fasse fonctionner nos sites web ? 
***

Premièrement, il faudra télécharger l'image Apache provenant du DockerHub. Cette image est `res/apache_php` dans notre cas.           
Il nous faudra donc builder l'image grâce à notre configuration qui se trouve dans nos dossiers et ajouter les drivers nécessaires utilsés pour Php -> PDO. Afin d'avoir une vue complète du Dockerfile, consulter le fichier             
`/docker-images/Dockefile`                  
Pour lancer le container, il faut utiliser                   
`docker run --name Apache -d -p 80:80 res/apache_php`.              
                  
Nous aurions besoin de créer les dossier contenant nos sites dans le dossier /var/www/ dans notre cas. (Il est toujours possible de mettre les sites dans /var/www/html/ mais ceci dépendra de la configuration de votre Apache. Dans notre cas le dossier est initialement /var/www/ donc nous utiliserons cela.
Nous avons besoin de 3 sites web distincts, nous créerons donc ces trois dossiers manuellement via :       
`mkdir /var/www/www.wt11.ephec-ti.be`     
`mkdir /var/www/b2b.wt11.ephec-ti.be`     
`mkdir /var/www/intranet.wt11.ephec-ti.be`    
Et vous ajouterez les contenus par la suite.           
Ou bien via le Dockerfile via lequel nous copierons un dossier `mesSites/`contenant les sites web grâce à la commande           
`COPY mesSites/ /var/www/`                  
Ensuite, afin de pouvoir rediriger les requêtes de chacun des sites web sur un unique serveur, il nous faudra utiliser des Virtual Host.          
Ceux-ci se trouvent dans le dossier                
`/etc/Apache2/sites-available/`.        
Pour chacun des sites web, il faudra créer un fichier qui lui est propre. Des exemples de fichiers se trouvent dans le dossier [sites-available](https://github.com/jonathannoel/Projet_Administration-System-Reseau/tree/master/docker-images/sites-available) du repository GitHub du projet.   

## Apporter un serveur mySql
Afin de mettre en place la possibilité de jouer avec une base de donnée, il est nécessaire de mettre en place du Sql.       
Pour ce faire, il faut utiliser une image sql, dans notre cas ........ .                
.......             
Ensuite, il faut lier cette structure Sql et le serveur web. Pour ce faire, il est nécessaire de lancer une image ...... qui permet de faire le lien entre les containers.   



### Serveur Dns
Au niveau du serveur Dns, nous avons installé une image `bind`, celui-ci étant très simple à utiliser.        
Afin de lancer le serveur, il nous faut donc lancer l'image grâce à          
`docker run -d -p "53:53/tcp" -p "53:53/udp" --name bind sameersbn/bind`                
Lorsque nous mettons en place un serveur Bind, il est nécessaire de configurer un fichier, dans notre cas,  `db.wt11.ephec-ti.be` dans le dossier `/etc/bind/` afin de pouvoir rediriger les requêtes vers les domaines et sous-domaines de notre nom de domaine.       
Vous pouvez trouver un exemple de fichier de configuration dns dans notre repository [db.wt11.ephec-ti.be](https://github.com/jonathannoel/Projet_Administration-System-Reseau/blob/master/docker-dns/bind/db.wt11.ephec-ti.be)