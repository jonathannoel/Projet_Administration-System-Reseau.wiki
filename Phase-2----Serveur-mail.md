# Mise en place d'un serveur mail

## Documentation

Voici une brève liste des sources qui ont permis la réalisation de notre serveur mail accompagné de la section où ils ont aidé. Il est préférable d’y jeter un coup d’œil avant de commencer.

### Monde dédié (configurations):

https://mondedie.fr/d/5750-Tuto-Installer-un-serveur-de-mail-avec-Postfix-Dovecot-et-Rainloop

### Wikipédia (définitions) :

https://www.wikipedia.com

### Github (configurations, compréhension) :+1: 

https://github.com/hardware/mondedie-changelog/commits/master/mailserver.txt

https://github.com/catatnight/docker-postfix

https://github.com/klaemo/docker-couchdb/issues/19

### Sites officiels :

Docker : 

https://docs.docker.com/engine/admin/multi-service_container/

Postfix (configuration postfix et compréhension): 

http://www.postfix.org/ et https://postfix.traduc.org/

# Introduction
Ce tutoriel aura pour objectif de vous apprendre à créer un serveur mail simple via l’outil docker.
Nous aurons besoins de plusieurs éléments indispensables pour le bon fonctionnement de notre serveur mail, ce qui inclut un nom de domaine, un serveur DNS fonctionnel et docker.
  
# Configuration

## Le DNS

Pour commencer, il est nécessaire de configurer le DNS correctement afin de pouvoir acheminer le trafic mail correctement. Pour ce faire il nous faudra :
*	Un nom d’hôte (=surnom de l’équipement) : hostname
*	Le FQDN (Fully Qualified Domain Name) : wt11.ephec-ti.be
*	L’enregistrement MX (exemple):
    *	Mail	10	79.137.39.9
    *	MX : mail.wt11.ephec-ti.be

Une fois les modifications faites dans les fichiers adéquats, redémarrer le serveur DNS afin qu’il prenne en compte les changements, ceux-ci peuvent prendre jusqu’à 24h donc ne soyez pas trop pressé. 

Notez qu’il est possible de vérifier la propagation sur votre DNS via différents outils web gratuits comme par exemple : https://www.whatsmydns.net/
 
## POSTFIX & Dovecot


### Introduction
Nous y voilà ! 

Avant de de commencer à faire quoi que ce soit, nous allons vous présenter l’outil clé de notre serveur mail, Postfix et ensuite Dovecot, qui lui va s’occuper de la bonne livraison des mails et de leur consultation via POP ou IMAP. Dans ce tutoriel, nous utiliserons IMAP.

#### Postfix

Postfix est un serveur de messagerie électronique, plus précisément un « Mail Transfert Agent », abrégé en MTA, celui-ci permet d’envoyer et de délivrer des mails. 

Il est également important de noter que Postfix est open-source, gratuit et qu’il a été créé par Wietse Venema et d’autres contributeurs. Merci à eux pour cet outil génial ! 

#### Dovecot

Dovecot est un serveur IMAP ou POP3, dans notre cas IMAP, pour les OS Unix et dérivées. Dovecot a été conçu avec comme but premier la sécurité.

### Installation

Postfix est installable très facilement sur les OS comme Ubuntu & Debian. Nous utiliserons dans notre tutoriel une image docker « catatnight/postfix » sur laquelle nous allons nous baser. Cette image utilise elle-même l’image « ubuntu :trusty », notre container tournera par conséquent sur Ubuntu (trusty). Dans cette même image :  postfix, sasl2, openkdim et supervisor sont installé mais nous allons effectuer quelques modifications à l’image pour qu’elle convienne à nos besoins (dovecot).

Comme vous l’aurez déduit ci-dessus, nous allons créer un Dockerfile dans lequel nous allons utiliser l’image docker « catatnight/postfix » et allons y apporter quelques modifications afin d’automatiser des tâches, tel que l’installation de dovecot, l’ajout de configurations, etc...
#### Le Dockerfile
Nous reprenons le Dockerfile de l’image catatnight/postfix & allons y rajouter ce qu’on a besoin.
Le contenu de l’image que nous utilisons ici sont disponibles sur le github de catatnight :

https://github.com/catatnight/docker-postfix

    Dockerfile original de l’image catatnight/postfix.
    From ubuntu:trusty
    MAINTAINER Elliott Ye

    # Set noninteractive mode for apt-get
    ENV DEBIAN_FRONTEND noninteractive

    # Update
    RUN apt-get update

    # Start editing
    # Install package here for cache
    RUN apt-get -y install supervisor postfix sasl2-bin opendkim opendkim-tools
	
    # Add files
    ADD assets/install.sh /opt/install.sh

    # Run
    CMD /opt/install.sh;/usr/bin/supervisord -c /etc/supervisor/supervisord.conf
 
#### Construction de notre Dockerfile
Comme vous l’aurez compris nous allons utiliser l’image catatnight/postfix pour faire notre propre image, pour ce faire nous allons créer un Dockerfile dans lequel nous allons rajouter ce que nous avons besoins, c’est-à-dire nos configs, l’exposition de certains ports, création d’utilisateurs et surtout installer Dovecot.

	#**************************
	#	POSTFIX
	#	   &
	#	DOVECOT
	#**************************
	#Image postfix, system: UBUNTU
	FROM catatnight/postfix:latest #1
	#PORT 25 souvent bloqué
	EXPOSE 143 587 #2
	#993 -> secured IMAP
	#**************************
	#Création des utilisateurs*
	#**************************
	RUN groupadd vmail -g 5000 #3
	RUN useradd vmail -r -c 'virtual mail user' -m -d /home/vmail -g vmail -u 5000 #4
	#--------------------------
	RUN echo mail.wt11.ephec-ti.be > /etc/mailname #5
	RUN echo vmail: vmail@wt11.ephec-ti.be >> /etc/aliases #6
	COPY postfix_conf/ /etc/postfix #7
	RUN apt-get update && apt-get install dovecot-core dovecot-imapd -y #8
	COPY /dovecot_conf /etc/dovecot #9
	RUN touch /var/log/dovecot-deliver.log #10
	RUN chmod o+rw /var/log/dovecot-deliver.log #11
	RUN newaliases #12
	RUN postmap /etc/postfix/virtual #13
	RUN /etc/init.d/postfix restart #14
	RUN dovecot #15
	#hash le mot de passe
	#RUN dovecotpw -p test -s SSHA256 

#### Explication des différentes lignes :

1. Référence à l’image docker catatnigt/postfix :latest (dernière version).
1. Exposition des ports utilisés
1. (& 4) Création d’un user système « vmail » s’occupant de la gestion des mails.
1. Ajout de notre nom de domaine dans le fichier mailname.
1. Ajout de l’utilisateur « vmail » dans le fichier d’alias POSTFIX
1. Copie des configurations dans le container.
1. Mettre à jour les composants et installation de dovecot.
1. Copie des configurations dovecot
1. Création des logs dovecot.
1. Allocation de droits au fichier de configuration dovecot.
1. (+13) Mise à jour des fichiers d’alias POSTFIX
1. (+15) Lancement des services POSTFIX & Dovecot 

#### Construction de notre image

Placez-vous dans la directory contenant votre Dockerfile et exécutez la commande suivante.
   
   Docker build -t mail_server .


#### Lancement de notre image

   Docker run -p 25 :25 (-p 110 :110 )-p 143 :143 -p 587 :587 -d –name mailserver mail_server

##### Utilisation des ports
**Port 25**(sans chiffrement): utilisé pour le protocole SMTP (Simple Mail Transfert Protocol), qui est un protocole communication utilisé.

**Port 110**(Non-utilisé) : POP(Post Office Protocol), nous utilisons IMAP. POP, à l’inverse d’IMAP, est un protocole qui permet de récupérer les mails et de les stocker localement.

**Port 143** : Port IMAP(Internet Message Access Protocol) non-encrypté par défaut. IMAP est un protocole qui permet d’accéder à ses mails directement sur le serveur de messagerie.
(993 en sécurisé)

**Port 587** : Transmission SMTP avec chiffrement.

#### Vérification

Mon image est-elle lancée en tant que daemon (-d) sur les ports x ? (-p)

Exécuter Docker ps, si elle s’y trouve c’est bon (penser à vérifier les ports également) !
Sinon aller regarder dans docker ps -a et tenter de découvrir via docker logs ce qu’il s’est passé.

## Configuration POSTFIX

Tout d’abord, il faut savoir qu’il y’a deux fichiers de configuration pour POSTFIX : 

*	Main.cf 	: Configuration de postfix
*	Master.cf 	: Configuration des services utilisés par postfix

Et qu’il y a aussi des fichiers importants comme :

*	/etc/aliases	: fichier contenant les alias systèmes
*	Virtual_alias	: fichier contenant les alias virtuels

### Avant tout

Nous allons premièrement nous intéresser à main.cf et ensuite au fichier master.cf.
Pour ce faire nous allons avoir besoin de rentrer dans le container en cours d’exécution, vous aurez besoin de connaître son nom.

Connaître nom/id du container: 

    docker ps

Rentrer dans le container : 
   
    docker exec -it container_id/container_name bash

Une fois dans le container :

    Cd /etc/postfix

Vous êtes désormais dans le dossier postfix où la configuration est stockée (main.cf et master.cf).
 
### Main.cf

Éditez ensuite le fichier « main.cf » : 

    vi main.cf

Et rajoutez les lignes manquantes dans votre main.cf, celle qui ne figurent plus dans la configuration ci-dessous sont à supprimer.
Contenu du fichier main.cf de mon github (JRDLGH).

        # See /usr/share/postfix/main.cf.dist for a commented, more complete version
        # Debian specific:  Specifying a file name will cause the first
        # line of that file to be used as the name.  The Debian default
        # is /etc/mailname.
        #myorigin = /etc/mailname
        #myorigin = $mydomain #mydomain est déduis automatiquement de myhostname
        smtpd_banner = $myhostname ESMTP $mail_name (Ubuntu)
        biff = no

        # appending .domain is the MUA's job.
        append_dot_mydomain = no

        # Uncomment the next line to generate "delayed mail" warnings
        #delay_warning_time = 4h

        readme_directory = no

        # TLS parameters
        smtpd_tls_cert_file=/etc/ssl/certs/ssl-cert-snakeoil.pem
        smtpd_tls_key_file=/etc/ssl/private/ssl-cert-snakeoil.key
        smtpd_use_tls=yes
        smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
        #smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache

        # See /usr/share/doc/postfix/TLS_README.gz in the postfix-doc package for
        # information on enabling SSL in the smtp client.
        #Paramètre du relai smtpd
        smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
        #Nom du serveur mail(MX)
        myhostname = mail.wt11.ephec-ti.be
        alias_maps = hash:/etc/aliases
        alias_database = hash:/etc/aliases
        #Concordance entre les domaines, remplacer localdomain par wt11.ephec.be
        mydestination = $myhostname, localhost.$mydomain, , localhost
        relayhost = 
        myorigin = $mydomain
        #**************************
        #	A rajouter
        #**************************
        inet_protocols = ipv4
        #domaines pris en charge
        virtual_mailbox_domains = /etc/postfix/virtual_domains #?
        #ALIAS: Permet l'envoi à d'autres domaines
        virtual_alias_maps = hash:/etc/postfix/virtual
        #****DOVECOT PART****
        dovecot_destination_recipient_limit = 1
        mailbox_transport = dovecot
        virtual_transport = dovecot
        #***DOVECOT SASL*****
        smtpd_sasl_type = dovecot
        smtpd_sasl_path = private/auth
        smtpd_sasl_auth_enable = yes
        queue_directory = /var/spool/postfix
        #************************** 

        #Donne l'accès au serveur SMTP:
        mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128 #NE PAS COPIER
        mailbox_size_limit = 0
        recipient_delimiter = +
        inet_interfaces = all
        broken_sasl_auth_clients = yes
        smtpd_recipient_restrictions = permit_sasl_authenticated,reject_unauth_destination

#### Très important

Pour $mydestination, enlever $mydomain

    mydestination = $myhostname, $mydomain, localhost.$mydomain, , localhost

Ajoutez cette ligne :

    local_recipient_maps =

Celle-ci permettra de ne pas limiter les adresses possibles.
Relayhost, ne pas mettre de valeur, c’est le relais qui va se charger de livrer le mail, hors ici nous n’en avons pas besoin, nous faisons de la livraison directe.

Exemple : on veut envoyer un mail à toto@gmail.com, on va utiliser le relai de gmail.

    relayhost = 

Je ne vais pas expliquer chacune des lignes car cela prendrait trop de temps. Il est cependant possible de trouver des informations sur la documentation officielle de postfix :

https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html

### Master.cf

Se situe dans la même directory que main.cf (etc/postfix/).
#### Qu’allons-nous faire ici ? 
Nous allons activer le daemon smtpd (SMTP DAEMON) et lui attribuer quelques paramètres de bases afin qu’il soit assez sécurisé et fonctionnel.

Décommentez les lignes suivantes :

       submission inet  n       -       n       -       -       smtpd
       -o syslog_name=postfix/submission
       -o smtpd_tls_security_level=encrypt
       -o smtpd_sasl_auth_enable=yes
       -o smtpd_reject_unlisted_recipient=no
       -o smtpd_recipient_restrictions=
       -o smtpd_relay_restrictions=permit_sasl_authenticated,defer_unauth_destination
       -o milter_macro_daemon_name=ORIGINATING

Ajoutez à la fin de master.cf la ligne suivante(VITALE) :

    dovecot    unix  -       n       n       -       -       pipe flags=DRhu
        user=vmail:vmail argv=/usr/lib/dovecot/deliver -d ${recipient}

Cette dernière ligne va permettre de « lier » postfix & dovecot afin que dovecot puisse faire son travail de « livraison » et c’est l’utilisateur système vmail qui va s’en occuper.

### Fichiers d’alias

Ils existent deux fichiers d’alias, /etc/aliases et /postfix/valiases, sur postfix, une fois mis à jour ils créent une base de donnée d’alias. A chaque fichier lui correspond un .db.

#### /etc/aliases

Est utilisé pour rediriger les courriers destinés à un utilisateur mail précis vers un utilisateur système.
Exemple : je veux rediriger les mails de postmaster vers l’utilisateur root :
    
    Postmaster : root

#### /postfix/valiases

Permet de rediriger les courriers destinés à des adresses précises vers une adresse virtuelle.
Exemple :

    abuse@wt11.ephec-ti.be test@wt11.ephec-ti.be
    webmaster@wt11.ephec-ti.be test@wt11.ephec-ti.be
    postmaster@wt11.ephec-ti.be test@wt11.ephec-ti.be

## Configuration dovecot

Maintenant que postfix est mis en place, il va falloir mettre en place dovecot qui va s’occuper de la « livraison » des mails.

Dovecot possède plusieurs fichiers très important, nous allons nous concentrer sur dovecot.conf.

### Dovecot.conf

      info_log_path = /var/log/dovecot-info.log #LOGS
      log_path = /var/log/dovecot.log #LOGS
      mail_location = maildir:/home/vmail/%d/%n #Enregsitrement des mails dans …
      namespace inbox { #CONFIGURATION DE LA BOITE MAILS et de ses différents dossiers
        inbox = yes
        location = 
        mailbox Drafts {
         	auto = no 
      	special_use = \Drafts
        }
        mailbox Junk {
         	auto = no 
      	special_use = \Junk
        }
        mailbox Sent {
         	auto = subscribe #Inscription automatique à ce dossier dés la connexion
      	special_use = \Sent
        }
        mailbox "Sent Messages" {
         	auto = no 
      	special_use = \Sent
        }
        mailbox Trash {
         	auto = no 
      	special_use = \Trash
        }
       #	mailbox Spam{
      #	auto = create
      #} 
      	prefix = 
      }
      passdb {
        driver = pam
      }
      passdb {
        args = /etc/dovecot/passwd
        driver = passwd-file
      }
      protocols = imap #ON UTILISE IMAP DONC
      service auth {
        unix_listener /var/spool/postfix/private/auth {
          group = postfix
          mode = 0660
          user = postfix
        }
        unix_listener auth-master {
          group = vmail
          mode = 0600
          user = vmail
        }
      }
      ssl_cert = </etc/dovecot/dovecot.pem
      ssl_key = </etc/dovecot/private/dovecot.pem
      userdb {
        driver = passwd
      }
      userdb {
        args = /etc/dovecot/passwd
        driver = passwd-file
      }
      protocol lda {
        auth_socket_path = /var/run/dovecot/auth-master
        info_log_path = /var/log/dovecot-deliver.log
        log_path = /var/log/dovecot-deliver.log
        postmaster_address = postmaster@exemple.com
      }

#### Très important

Vérifier que les différentes parties de configuration ci-dessous se trouve dans votre dovecot.conf
  
   unix_listener /var/spool/postfix/private/auth {
      mode = 0666
      user = postfix
      group = postfix
   }

Permet « d’écouter » ce qui vient de postfix afin de réceptionner les mails et les traiter.
 

  passdb {
     args = /etc/dovecot/passwd
     driver = passwd-file
  } 
  userdb {
     driver = passwd
  }
  userdb {
     args = /etc/dovecot/passwd
     driver = passwd-file
  }

Permet de définir qui va contenir la base de donnée user pour le login.

### Création des utilisateurs mails

Générer un mot de passe avec dovecot pour passwd (/etc/dovecot/passwd) :

    Doveadm pw -s SSHA256 -u user@wt11.ephec-ti.be

Copier-coller le retour de cette commande et l’ajouter dans passwd :

    user@wt11.ephec-ti.be: (copier ICI) :5000 :5000 ::::user_db=maildir:/home/vmail/wt11.ephec-ti.be/user/

### Stockage des mails

/home/vmail/wt11.ephec-ti.be/user/ où « user » est l’utilisateur désiré.

## Finalisation

Et voilà, le serveur mail basique est mis en place.
Il vous reste à sauver vos configs et tester le tout avec des clients mails comme ThunderBird par exemple.
