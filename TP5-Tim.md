# **TP5 : Configuration du service web public**

**Introduction**

Après la mise en place des domaines DNS, nous allons à présent mettre en place un service web public, composé dans un premier temps d’un serveur web, puis d’une base de données. Nous les sécuriserons entre autres via des certificats TLS lors d’un prochain labo.

**A la fin de ce TP, vous devez être capable de :**

Configurer un ou plusieurs sites web sur un serveur (rappel du premier semestre),
mettre en place une base de données pour un site web dynamique




## **1. Configuration de base d’un serveur web**

## **1.1. Site web statique**

Pour étoffer vos compétences, nous vous proposons cette fois de travailler sur base d’un serveur nginx et non plus apache. Vous verrez que les principes de configuration sont très similaires. Vous pouvez lire une introduction à ces principes par exemple dans [cet article du fournisseur Digital Ocean](https://www.digitalocean.com/community/tutorials/understanding-the-nginx-configuration-file-structure-and-configuration-contexts).


Lancer un container nginx sur un de vos VPS, puis, si ce n’est pas encore fait, définissez un record A dans votre zone DNS pour faire pointer le non www vers l’IP du VPS servant de serveur web. Vérifiez que vous avez bien accès au site web sur base du FQDN www.lx-y.ephec-ti.be..
Créez un dockerfile dans lequel vous personnaliserez la configuration de votre serveur web (/etc/nginx/nginx.conf) :
en indiquant que les fichiers html sont dans un volume mappé sur /var/www/html/ (définissez un sous-répertoire pour le virtualhost www)
en définissant une page d’accueil autre que celle par défaut, mentionnant notamment votre numéro de groupe
Vérifiez que votre site web est accessible et conforme à vos modifications.

**Organisation des fichiers**

Je crée un dossier projet-ngnix avec un fichier Dockerfile et un ngnix.conf et un dossier html avec dedans un fichier index.html

**Création des dossiers**

     mkdir projet-ngnix

     cd projet-ngnix

     mkdir html

**Création de la page html**

     nano html/index.html

     <!DOCTYPE html>
     <html>
     <head>
     <meta charset="UTF-8">
     <title>TP Nginx - Ephec</title>
     </head>
     <body>
     <h1>Bienvenue sur le serveur de www.l2-4.ephec-ti.be</h1> <p>Ce site est servi par Nginx dans un container Docker.</p> <p><strong>Groupe l2-4</strong></p>
     </body>
     </html>

**Creation du fichier nginx.conf**

     nano nginx.conf

**Voici un exemple de fichier de configuration nginx simple pour notre premier site web :**

events {}
http {
    server {
        listen 80;
        server_name www.l2-4.ephec-ti.be;
        index index.html;
        root /var/www/html/www/;
    }
}

**Création du Dockerfile**

     nano Dockerfile

     FROM nginx:latest
     # On supprime la config par défaut

     RUN rm /etc/nginx/conf.d/default.conf
     # On injecte NOTRE configuration 

     COPY nginx.conf /etc/nginx/nginx.conf
     # On crée le dossier où Nginx attend les fichiers 

     RUN mkdir -p /var/www/html/www

**Construction de l'image Docker**

     docker build -t mon-site-ngnix .

<img width="1911" height="362" alt="image" src="https://github.com/user-attachments/assets/d76eecee-2016-4809-a619-702243be9e61" />

**Je dois d'abord fermer un ancien container qui utilise déja le port 80**

     docker ps

     docker rm -f nom-container

**Maintenant on peut crée le container**

     docker run -d --name web-server-tp5 -p 80:80 -v $(pwd)/html:/var/www/html/www mon-site-ngnix

     curl -H "Host: www.l2-4.ephec-ti.be" http://localhost

**Teste du site www.l2-4.ephec-ti.be**

www.l2-4.ephec-ti.be

<img width="1107" height="287" alt="image" src="https://github.com/user-attachments/assets/3503893a-b3b2-45bd-b4cb-835ddd674a6f" />


**J'ai fait le 1er commit de ce TP ;)**






## **1.2. Virtual Hosting**

**Pour définir un second site web, deux options sont possibles :**

Utiliser deux containers, un pour chaque site. Dans ce cas, il faudra un reverse proxy pour orienter les requêtes vers l’un ou l’autre container, en fonction du champ Host de la requête.
N’utiliser qu’un seul container, avec le principe du Virtual Hosting déjà vu au premier semestre. Dans le cadre de ce TP, nous resterons sur la seconde option, déjà connue. Nous explorerons le concept de reverse proxy ultérieurement.
La configuration du Virtual Hosting dans nginxest similaire à ce qui a déjà été vu pour apache : il suffit de définir un second contexte server, dans lequel la directive server_namepermettra d’indiquer le champ hostà prendre en compte pour identifier le virtual host.

Configurez un second Virtual Host sur votre serveur nginx (appelez-le blog), en indiquant dans la configuration le répertoire où se trouvent les fichiers html de ce virtual host (que vous aurez créé au préalable).
Mettez votre zone DNS à jour pour que le nom DNS du Virtual Host pointe vers la bonne IP. Le Record CNAME est adéquat dans ce cas de figure.
Vérifiez que les deux sites sont accessibles depuis Internet.

**Création de la page bog**

     mkdir -p blog

     nano index.html


     <!DOCTYPE html>
     <html>
     <head> 
     <meta charset="UTF-8"> 
     <title>Blog L2-4</title>
     </head>
     <body>
     <h1>Bienvenue sur le BLOG de blog. 12-4.ephec-ti.be</h1> 
     <p>Ceci est le second Virtual Host du groupe L2-4.</p>
     </body>
     </html>

**Ajout de la 2e p ds le fichier de config**

     nano nginx.conf


     events {}
     http {
          # Premier site (www)
          server {
               listen 80;
               server_name www.l2-4.ephec-ti.be;
               index index.html;
               root /var/www/html/www/;
          }
          # Deuxième site (blog)
          server {
               listen 80;
               server_name blog.l2-4.ephec-ti.be; index index.html;
               root /var/www/html/blog/;
               } }

**Mise à jour du fichier Dockerfile**

     nano Dockerfile

     FROM nginx:latest
     RUN rm /etc/nginx/conf.d/default.conf
     COPY nginx.conf /etc/nginx/nginx.conf
     RUN mkdir -p /var/www/html/www
     RUN mkdir -p /var/www/html/blog

**Lancement du site**

     docker build -t mon-site-ngnix .

     docker rm -f web-server-tp5

     docker run -d \
       --name web-server-tp5 \
       -p 80:80 \
       -v $(pwd)/html:/var/www/html/www \
       -v $(pwd)/blog:/var/www/html/blog \
       mon-site-nginx

<img width="1053" height="633" alt="image" src="https://github.com/user-attachments/assets/bafb1975-49fd-4630-a443-cbe09a68391e" />


**Test sur les sites**

www.l2-4.ephec-ti.be

blog.l2-4.ephec-ti.be

     curl -H "Host: www.l2-4.ephec-ti.be" http://localhost

<img width="1273" height="325" alt="image" src="https://github.com/user-attachments/assets/ddc32979-f319-45e9-95b1-8f39ef2cd25f" />


**Pour le site blog je dois faire qq manip en plus car pb**

**Retour dans le dossier dns/zones**

     nano db.l2-4.ephec-ti.be

Ajouter cette ligne à la fin

     blog    IN    CNAME    www .

     curl -H "Host: blog.l2-4.ephec-ti.be" http://localhost

<img width="980" height="348" alt="image" src="https://github.com/user-attachments/assets/cc8a09a4-01f4-4246-8c2b-84942fc2bef8" />








## **1.3. Logging**

La collecte des logs est un élément de configuration essentiel : les logs permettent de suivre le bon déroulement des opérations d’un service, et, en cas de problème, de retracer l’historique des événements. Il est donc essentiel de soigner leur configuration !

Dans le cas des serveurs Linux classiques, les logs sont généralement placés dans le répertoire /var/log/. Néanmoins, dans le cas de containers Docker, les choses se passent un peu différemment : pour que les logs puissent être centralisés par Docker, ils doivent être écrits sur les flux stdout et stderr du container. Les images “officielles” sont en générale pré-configurées pour fonctionner de cette manière. Vous l’avez normalement déjà observé lors de la configuration du DNS.

Dans le cas de nginx, on peut le vérifier facilement :

Ouvrez un shell sur votre serveur web, puis faites un ls sur le répertoire /var/log/nginx

Vous devriez constater que les fichiers de logs traditionnels access.log(qui répertorie les requêtes reçues) et error.log(dans lequel se retrouvent les messages d’erreurs) sont bien redirigés vers stdoutet stderr.

Si vous observez un peu les logs de votre serveur web, vous constaterez que les requêtes sont effectivement loggées, mais que le message ne permet pas d’identifier le Virtual Host concerné par la requête. Dans le cas d’une utilisation non dockerisée, la solution consiste à définir un fichier de log séparé pour chaque virtual host. Néanmoins, dans notre cas, nous allons garder tous les logs sur stdout, et rajouter une information permettant d’identifier le Virtual Host, afin qu’un parser de logs puisse ultérieurement faire le tri.

Pour définir un nouveau format de log, on utilise la directive log_formatdans le contexte global. Le nouveau format sera ensuite utilisé lors de la configuration des logs d’accès.

log_format log_per_virtualhost '[$host] $remote_addr [$time_local]  $status '
			'"$request" $body_bytes_sent';

Dans l’exemple ci-dessus, la variable $hostpermet d’identifier le Virtual Host auquel la requête était destinée. Les autres champs permettent d’afficher l’IP du client, le timestamp de la requête, le statut HTTP de la réponse, l’en-tête de la requête, et le nombre d’octets envoyés. D’autres champs peuvent être ajoutés, permettant par exemple d’identifier le logiciel (user agent) ayant généré la requête, le taux de compression utilisé, des informations sur les redirections, etc.

Pour utiliser ce format de log personnalisé pour logger nos requêtes, il suffit de l’indiquer dans la directive access_log :

access_log /dev/stdout log_per_virtualhost;

Modifiez le format des logs de votre serveur, puis vérifiez via la commande docker logs -f web que le champ host est bien indiqué dans le log des requêtes.





     nano ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/nginx.conf



     events {}
     http {
          log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
          access_log /dev/stdout log_per_virtualhost;

     # Premier site (www)
     server {
     listen 80;
     server_name www.l2-4.ephec-ti.be;
     index index.html;
     root /var/www/html/www/;
     }

     # Deuxième site (blog)
     server {
     listen 80;
     server_name blog.l2-4.ephec-ti.be; index index.html;
     root /var/www/html/blog/;
     }
     }


     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix

     docker run -d \
       --name web-server-tp5 \
       -p 80:80 \
       -v $(pwd)/html:/var/www/html/www \
       -v $(pwd)/blog:/var/www/html/blog \
       mon-site-nginx

     docker build -t mon-site-ngnix .

<img width="1268" height="387" alt="image" src="https://github.com/user-attachments/assets/444d7f55-10ff-4dfe-97e2-47418e03d262" />

     docker rm -f web-server-tp5

     docker run -d \
       --name web-server-tp5 \
       -p 80:80 \
       -v $(pwd)/html:/var/www/html/www \
       -v $(pwd)/blog:/var/www/html/blog \
       mon-site-nginx

     docker logs web-server-tp5

<img width="1904" height="268" alt="image" src="https://github.com/user-attachments/assets/3190a88a-2a6a-4a6f-b1eb-ffc6becd5a6d" />

**www.l2-4.ephec-ti.be**

<img width="953" height="344" alt="image" src="https://github.com/user-attachments/assets/79773fa7-b3c8-44fb-a18e-34bbf8220eeb" />


**blog.l2-4.ephec-ti.be**

<img width="893" height="262" alt="image" src="https://github.com/user-attachments/assets/75f1ffb8-d324-48c1-990f-5895ec003b9b" />







## **2. Site web dynamique**

Jusqu’ici, les sites web que nous avons configurés étaient statiques : nos serveurs se contentaient de renvoyer des fichiers présents sur le système de fichiers en réponses aux requêtes reçues.

Néanmoins, les sites web sont souvent dynamiques : leur contenu est généré automatiquement en fonction de la requête reçue et du contexte correspondant (langue du client, utilisateur connecté, …).

Les sites web dynamiques fonctionnent d’une part grâce à une base de données qui permet le stockage d’information, et d’autre part, grâce à un programme générant les pages web. Ce programme peut tourner dans un processus distinct du serveur web ou non, selon les cas. C’est ce programme qui se chargera de se connecter et d’interagir avec le SGBD.

Nous allons ici mettre en place un site web dynamique basé sur PHP et MariaDB, mais il existe de nombreuses autres configurations possibles. Ne vous attardez donc pas sur les détails spécifiques à PHP ou à MariaDB, mais essayez de comprendre la logique globale de la configuration des différents éléments.

La mise en oeuvre d’un contenu pertinent pour l’application web sort du cadre de ce cours. Nous nous contenterons donc d’un petit script permettant de récupérer quelques informations de test dans une base de données. En l’occurrence, pour rester dans le cadre de notre use case, nous allons afficher une liste des produits offerts par l’entreprise WoodyToys sur une page spécifique de notre virtual host www.

2.1. Installation de la DB
2.1.1. Premier test de MariaDB
Pour commencer, nous allons simplement lancer un container MariaDB, puis nous y connecter depuis notre VPS, via le client MariaDB.

Démarrez un container mariaDB en tapant la commnade ci-dessous. Notez l’option -equi permet de définir des variables d’environnement, en l’occurrence ici le mot de passe de l’utilisateur rootde la DB.
docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb

Installez le client MariaDB sur votre VPS : sudo apt install mariadb-client
Récupérez l’adresse IP du container MariaDB, puis connectez-vous y depuis votre VPS. Le logiciel client va établir une connexion TCP au serveur MariaDB en utilisant le port 3306(port par défaut de MySQL/MariaDB) :
mysql -h <IP du container mariaDB> -u root -p

Vous êtes à présent connecté à votre DB via l’utilisateur root. Vous pouvez le constater par exemple grâce à la commande show databases;
