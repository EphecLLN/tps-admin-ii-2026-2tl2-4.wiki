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


**Modifiez le format des logs de votre serveur, puis vérifiez via la commande docker logs -f web que le champ host est bien indiqué dans le log des requêtes.**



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

## **2.1. Installation de la DB**

## **2.1.1. Premier test de MariaDB**

Pour commencer, nous allons simplement lancer un container MariaDB, puis nous y connecter depuis notre VPS, via le client MariaDB.

Démarrez un container mariaDB en tapant la commnade ci-dessous. Notez l’option -equi permet de définir des variables d’environnement, en l’occurrence ici le mot de passe de l’utilisateur rootde la DB.

**Instalation et utilisation de Maria DB**



     docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb

<img width="889" height="346" alt="image" src="https://github.com/user-attachments/assets/85860377-d5f9-4641-ae53-256f3cb46e14" />

     sudo apt update

     sudo apt install -y mariadb-client

 
     docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' mariadbtest

<img width="981" height="63" alt="image" src="https://github.com/user-attachments/assets/15ced7fb-0513-4d6f-adc1-3ef782ac4a51" />

**Sur l'image, ont voit que l'I est 172.17.0.4**

     mysql -h 172.17.0.4 -u root -p

**Le MDP est mypass**

**Connexion réussis à Maria DB**

<img width="977" height="221" alt="image" src="https://github.com/user-attachments/assets/a2ff2981-f058-41d1-8bc0-f038ae2e8ca0" />

     show databases;

<img width="460" height="211" alt="image" src="https://github.com/user-attachments/assets/597aa5a2-2afa-400a-87f9-97a42e649ea5" />

     exit

     docker stop mariadbtest







## **2.1.2. Ajouter du contenu à la base de données**

Notre prototype d’application web doit afficher les produits du catalogue de WoodyToys.

     docker run --name mariadbtest -e MYSQL_ROOT_PASSWORD=mypass --rm -d mariadb

     mysql -h 172.17.0.4 -u root -p


**MDP mypass**

**Utilisation des commandes données dans le TP**

     CREATE DATABASE woodytoys;

<img width="600" height="64" alt="image" src="https://github.com/user-attachments/assets/9da218d5-d335-4cb9-89dd-20f222699130" />

     exit

     nano woodytoys.sql

     USE woodytoys;

     CREATE TABLE products (id mediumint(8) unsigned NOT NULL auto_increment,product_name varchar(255) default NULL,product_price varchar(255) default NULL,PRIMARY KEY (id)) AUTO_INCREMENT=1;

     INSERT INTO products (product_name,product_price) VALUES ("Set de 100 cubes multicolores","50"),("Yoyo","10"),("Circuit de billes","75"),("Arc à flèches","20"),("Maison de poupées","150");


     mysql -h 172.17.0.4 -u root -pmypass < woodytoys.sql


     mysql -h 172.17.0.4 -u root -p

**MDP mypass**

     use woodytoys;

     show tables;

     select * from products;

<img width="624" height="225" alt="image" src="https://github.com/user-attachments/assets/a69e7082-849b-4669-b016-16c9c30a38d5" />

     docker stop mariadbtest








## **2.2. Premier script PHP**

Nous allons à présent reprendre notre serveur nginx, et lui ajouter la possibilité d’exécuter un script PHP permettant la récupération et l’affichage des données de notre catalogue.

Contrairement à Apache avec son module mod_php, nginxn’est pas capable d’exécuter directement du PHP dans son processus propre. Il va donc avoir besoin d’un service PHP tournant dans un processus séparé, avec lequel il communiquera via un protocole appelé FastCGI. 

Puisque nous avons besoin de deux processus/services différents, nous allons rester dans la “philosophie Docker” et utiliser deux containers différents qui communiqueront via le réseau. Il nous faut donc un nouveau container dans lequel tournera PHP-FPM.


**On commence par la construction du container**

     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix

     mkdir php

     cd php

     nano Dockerfile

     FROM php:8.3-fpm 

     RUN docker-php-ext-install mysqli

**Build de l'image**

     docker build -t mon-php-fpm .

**Creation du fichier de test**

     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/html

     mkdir -p www

     nano www/products.php

**Code dans le fichier php**

     <?php
     // Connexion au containe
     $conn = new mysqli("db-server-tp5", "root", "mypass", "woodytoys");

     // Vérif
     if ($conn->connect_error) {
         die("Échec de la connexion : " . $conn->connect_error);
     }

     // Recuperer les jouet
     $result = $conn->query("SELECT * FROM products");

     echo "<h1>Catalogue WoodyToys - Groupe L2-4</h1>";
     echo "<table border='1'><tr><th>ID</th><th>Nom</th><th>Prix</th></tr>";

     while($row = $result->fetch_assoc()) {
         echo "<tr><td>" . $row['id'] . "</td><td>" . $row['product_name'] . "</td><td>" . $row['product_price'] . "€</td></tr>";
     }
     echo "</table>";
     ?>




     docker network create net-tp5

     docker run --name php-server-tp5 --network net-tp5 --rm -d \
     -v ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/html:/var/www/html \
     mon-php-fpm


**Connaitre l ip**

      docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' php-server-tp5

**172.18.0.3**

<img width="1020" height="68" alt="image" src="https://github.com/user-attachments/assets/ffbfb065-d774-4363-bb71-c3ce277a4a23" />

**Modification du nginx**

     nano ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/nginx.conf


     events {}
     http {
          log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status "$request" $body_bytes_sent';
          access_log /dev/stdout log_per_virtualhost;

     server {
	listen 80;
	server_name www.l2-4.ephec-ti.be;
	index index.html index.php;
	root /var/www/html/www/;

     location ~* \.php$ {
         fastcgi_pass 172.18.0.3:9000; # L'IP exacte de ton container PHP
         include fastcgi_params;
         fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
     }
     }


     # Deuxième site (blog)
     server {
     listen 80;
     server_name blog.l2-4.ephec-ti.be; index index.html;
     root /var/www/html/blog/;
     }
     }


**Teste sur le site**

     docker exec -i db-server-tp5 mariadb -u root -pmypass woodytoys < ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/woodytoys.sql

http://www.l2-4.ephec-ti.be/products.php


<img width="852" height="457" alt="image" src="https://github.com/user-attachments/assets/27e68b9b-e622-43fa-b83f-3c5af5f6b679" />


**Quelle procédure de validation permet de s'assurer que le site web est bien connecté à la base de données ?**

La procédure et de remplacer phpinfo() par un script SQL pour tester la liaison avec le conteneur Maria db.

**Quels scénarii de test, devrait comporter cette procédure ?**

Les scénarii doivent testez le réseau sur le port 30306 et aussi, valider l'authentification SQL et l'affichage de données. Product.










## **2.3. Connexion entre l’application web et la base de données**

**Pour commencer a faire la connexion entre le site we et la db, nous allns crée un fichier php**


     nano ~/tps-admin-ii-2026-2t12-4/projet-ngnix/html/www/products.php


     <html>

     <html>
     <head>
       <title>Catalogue WoodyToys</title>
         <style>
             /* Fond bleu ciel sur toute la page */
             body {
                 background-color: #87CEEB; /* SkyBlue */
                 font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
                 display: flex;
                 flex-direction: column;
                 align-items: center; /* Centre tout horizontalement */
                 padding-top: 50px;
             }

             h1 {
                 color: #333;
                 text-shadow: 1px 1px 2px white;
             }

             /* Style du tableau et centrage */
             table {
                 background-color: white; /* Fond blanc pour que ce soit lisible */
                 border-collapse: collapse;
                 width: 60%;
                 box-shadow: 0px 4px 15px rgba(0,0,0,0.2); /* Petite ombre pour le style */
             }

             th, td {
                 padding: 15px;
                 border: 1px solid #ddd;
                 text-align: center;
             }

             th {
                 background-color: #2c3e50;
                 color: white;
             }

             tr:nth-child(even) {
                 background-color: #f9f9f9;
             }

             tr:hover {
                 background-color: #f1f1f1; /* Effet au survol */
             }
         </style>

     <head>
     <title>Catalogu WoodyToys</title>
     </head>

     <body>
     <h1>Catalogue WoodyToys</h1>

     <?php
     $dbname = 'woodytoys';
     $dbuser = 'root';
     $dbpass = 'mypass';
     $dbhost = 'db-server-tp5';
     $connect = mysqli_connect($dbhost, $dbuser, $dbpass) or die("Unable to connect to '$dbhost'");
     mysqli_select_db($connect,$dbname) or die("Could not open the database '$dbname'");
     $result = mysqli_query($connect,"SELECT id, product_name, product_price FROM products");
     ?>

     <table>
       <tr> <th>Numerro</th>
       <th>Descriptif</th>
         <th>Prix</th>
       </tr>

     <?php
       while ($row = mysqli_fetch_array($result)) {
           // On utilise <td> pour les données et on ajoute le symbole €
           printf("<tr><td>%s</td> <td>%s</td> <td>%s €</td></tr>", $row[0], $row[1], $row[2]);
       }
       ?>
     </table>
     </body>
     </html>

**Test sur le site**

<img width="1598" height="742" alt="image" src="https://github.com/user-attachments/assets/8f28fbbd-6694-47c9-a1d7-46426db9b95d" />











## **2.4. Docker Compose**

Lancez l'infrastructure Docker-Compose,et vérifiez, en utilisant votre procédure de validation, que tout fonctionn.


     docker stop web-server-tp5 php-server-tp5 db-server-tp5 

     docker rm web-server-tp5 php-server-tp5 db-server-tp5

**Dans le fichier ngnc.conf on supp l'ip et on remplace par**

     fastcgi_pass php:9000;


     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/html/www

     nano products.php

     $dbhost = 'db'; : On a supprimé l'adresse IP 

**Docker compose**


     nano ~/tps-admin-ii-2026-2t12-4/projet-ngnix/docker-compose.yaml


     version: '3.8'


     services:
       # Service Base de données (Nom de service "db" pour products.php)
       db:
         image: mariadb:latest
         container_name: db-server-tp5
         restart: always
         environment:
           MYSQL_ROOT_PASSWORD: mypass
           MYSQL_DATABASE: woodytoys
       networks:
           - net-tp5

       # Service PHP (Nom de service "php" pour nginx.conf)
       php:
         build: ./php
         container_name: php-server-tp5
         restart: always
         volumes:
           - ./html:/var/www/html
              networks:
           - net-tp5
         depends_on:
           - db

       # Service Serveur Web (Nginx)
       nginx:
         image: nginx:latest
         container_name: web-server-tp5
         restart: always
         ports:
           - "80:80"
         volumes:
           - ./nginx.conf:/etc/nginx/nginx.conf
           - ./html:/var/www/html
         networks:
           - net-tp5
         depends_on:
           - php

     networks:
       net-tp5:
         driver: bridge

**Demarage du docker compose**

     docker compose up -d

     docker exec -i db-server-tp5 mariadb -u root -pmypass woodytoys < ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/woodytoys.sql

**Test**

     docker compose ps


<img width="1092" height="208" alt="image" src="https://github.com/user-attachments/assets/6cb7682f-95a0-4304-b25e-998bcdcc1bbb" />








## **2.5. Bilan fonctionnel**

http://www.l2-4.ephec-ti.be/products.php

<img width="1554" height="682" alt="image" src="https://github.com/user-attachments/assets/15a39455-2fbb-4bdd-ab66-0ffceb510fae" />

http://www.l2-4.ephec-ti.be/

<img width="1152" height="320" alt="image" src="https://github.com/user-attachments/assets/306ddedf-8900-4f08-8a93-6124d2e1d643" />

http://blog.l2-4.ephec-ti.be/

<img width="1083" height="274" alt="image" src="https://github.com/user-attachments/assets/3433c295-a485-46fc-a998-ec8656db6722" />



J'ai utilisé l'IA pour certaine partie de mon code quand je bloqué trop ongtemps sur une partie



**## Resumé des commandes utilisé**

1) Voir les conteneur en cours etc

docker ps

docker rm -f web-srv-tp app-srv-tp db-srv-tp

rm -rf nomdossier

2. Création de l'arborescence
mkdir -p projet/config/ssl projet/logic projet/db/sql projet/site/www
cd projet

3. Configuration Nginx
nano config/srv.conf

server {
    listen 80; # Port interne
    server_name localhost;
    root /var/www/html/www;
    index index.php index.html;
    location ~ \.php$ {
        fastcgi_pass app-srv-tp:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    } }

4. Docker Compose
nano docker-compose.yml

services:
  # --- Base de données ---
  db-tp:
    image: mariadb:latest
    container_name: db-srv-tp
    environment:
      MYSQL_ROOT_PASSWORD: mypass
      MYSQL_DATABASE: woodytoys
    networks:
      - net-interro

  # --- Moteur PHP (Build personnalisé) ---
  app-tp:
    build: ./logic
    container_name: app-srv-tp
    volumes:
      - ./site:/var/www/html
    networks:
      - net-interro

  # --- Serveur Web Nginx ---
  web-tp:
    image: nginx:latest
    container_name: web-srv-tp
    ports:
      - "8080:80"
      - "4443:443"
    volumes:
      - ./config/srv.conf:/etc/nginx/conf.d/default.conf
      - ./config/ssl:/etc/nginx/ssl
      - ./site:/var/www/html
    networks:
      - net-interro

# --- Réseau isolé pour le projet ---
networks:
  net-interro:
    driver: bridge

5. Dockefile
nano logic/Dockerfile

FROM php:8.2-fpm
# Installation des drivers pour la base de données
RUN docker-php-ext-install pdo pdo_mysql mysqli
WORKDIR /var/www/html
5. Lancement et Fix API
export DOCKER_API_VERSION=1.41
docker compose up -d
docker compose up -d --build


6. Création des fichiers de test et Droits

mkdir -p site/www
echo "<h1>TP Admin II - OK</h1>" > site/www/index.html
echo "<?php phpinfo(); ?>" > site/www/index.php
chmod -R 755 ~/tps-admin-ii-2026-2tl2-4/projet/site
chmod -R 755 site/

7. Service Mail : Envoi sécurisé Swaks

swaks --server mail.l2-4.ephec-ti.be --port 587 \
--to timothee.cuny@outlook.com \
--from admin@12-4.ephec-ti.be \
--auth-user admin@12-4.ephec-ti.be \
--auth-password Timo2006 \
--tls \
--header "Subject: Test samedi " \
--body "Ceci est un test d'envoi.samedi"




8. Commandes de Validation (Tests)
# 1. Vérifier que les conteneurs sont bien lancés
docker compose ps

# 2. Tester l'accès au serveur Web (Port 8080)
curl -I http://localhost:8080/index.html

# 3. Tester la liaison Nginx <-> PHP (Port 8080)
curl -I http://localhost:8080/index.php

# 4. Vérifier l'envoi Mail dans les logs (La preuve ultime)
docker logs mailserver | grep "admin@12-4.ephec-ti.be" | tail -n 20

# 5. Tester la communication interne (Isolation)
docker exec app-srv-tp php -r "echo gethostbyname('db-srv-tp');"
