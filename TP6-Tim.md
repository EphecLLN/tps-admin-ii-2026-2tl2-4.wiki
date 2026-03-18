## **TP6 : Sécurisation du service web public**

**Introduction**

La semaine passée, nous avons mis en place un service web public composé de deux virtual hosts, dont l’un utilise des pages générées dynamiquement en exploitant des données dans une base de données.


## **1. Infrastructure du TP5**

Pour rappel, suite au TP5, voici l’infrastructure que vous devriez avoir configurée :

<img width="899" height="728" alt="image" src="https://github.com/user-attachments/assets/66a01912-c20f-4f2e-a3e3-648565a6bdb4" />


**Votre fichier compose.yml correspondant à cette architecture devrait ressembler à ceci :**




services:
  nginx:
    build: ./nginx
    container_name: nginx-tp6
    ports:
      - "8080:80"
      - "8443:443"
    volumes:
      - ./html/:/var/www/html/
    networks:
      - frontend
    depends_on:
      - php

  php:
    build: ./php
    container_name: php-tp6
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
    networks:
      - frontend

  mariadb:
    image: mariadb:11.1
    container_name: mariadb-tp6
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
    networks:
      - backend

networks:
  frontend:
    name: tp6_fresh_frontend
  backend:
    name: tp6_fresh_backend





Quelques remarques concernant ce fichier Docker Compose :

Trois services sont définis : nginx, mariadb et php.
Seul le service nginx est publié sur les interfaces de l’hôte, et donc accessibles depuis l’extérieur. Les autres containers ne doivent être accessibles que depuis, respectivement, le serveur web pour le container php, et le container mariadb pour la base de données.
Grâce à l’utilisation de Docker Compose, les services sont automatiquement placé sur un réseau Docker dédié à cette infrastructure. Il ne sont donc pas sur le réseau Docker par défaut.
Comme lors de la configuration manuelle effectuée dans le cadre du TP5, les fichiers HTML et PHP sont partagés entre le container nginx et le container php via l’usage d’un Bind Mount.
Au niveau de la DB, deux éléments supplémentaires ont été rajoutés à des fins d’automatisation :
L’utilisation de fichiers de variables d’environnement, dont le contenu est donné ci-dessous, et qui permettent de configurer les comptes utilisateurs et la connectivité à la DB. Nous utilisons ainsi à présent un utilisateur woodytoys, au lieu du compte root utilisé dans le TP5.
L’ajout du script SQL dans le répertoire /docker-entrypoint-initdb.d/ du container gérant la base de données : [le container est prévu pour automatiquement exécuter ces scripts au démarrage](https://hub.docker.com/_/mariadb), ce qui nous permet de remplir la DB avec un contenu initial.
Les fichiers .envcontiennent les informations suivantes :

Fichier root.env :
MARIADB_ROOT_PASSWORD= <votre mot de passe root MariaDB>

Fichier db.env:
MARIADB_HOST=mariadb
MARIADB_DATABASE=woodytoys

Quant au fichier PHP, il a été adapté de sorte de pouvoir exploiter ces variables d’environnement pour la configuration de la connexion à la DB :

$dbname = getenv('MARIADB_DATABASE');
$dbhost = getenv('MARIDB_HOST');

Notez que pour le moment, nous utilisons toujours l’utilisateur root avec le mot de passe en clair dans le fichier PHP. Nous corrigerons cela prochainement.

Assurez-vous d’avoir un docker-compose fonctionnel similaire à celui-ci avant de commencer le TP6.













cd projet-ngnix 

mkdir -p nginx/ssl php



openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout woodytoys.key \
  -out woodytoys.crt \
  -subj "/C=BE/L=Brussels/O=WoodyToys/CN=localhost"


cd ..
nano default.conf



server {
    listen 80;
    server_name localhost;
    # Redirige tout le trafic HTTP vers HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    # Certificats SSL générés au point 1
    ssl_certificate /etc/nginx/ssl/woodytoys.crt;
    ssl_certificate_key /etc/nginx/ssl/woodytoys.key;

    # Sécurité renforcée
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Lien vers le container PHP
    location ~ \.php$ {
        fastcgi_pass php:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}







nano Dockerfile

cd ..

nano docker-compose.yaml



services:
  nginx:
    build: ./nginx
    container_name: nginx-tp6
    ports:
      - "8080:80"
      - "8443:443"
    volumes:
      - ./html/:/var/www/html/
    networks:
      - frontend
    depends_on:
      - php

  php:
    build: ./php
    container_name: php-tp6
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
    networks:
      - frontend
      - backend

  mariadb:
    image: mariadb:11.1
    container_name: mariadb-tp6
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
    networks:
      - backend

networks:
  frontend:
    name: tp6_fresh_frontend
  backend:
    name: tp6_fresh_backend




revenri dzn projent nignic

# Créer les dossiers
mkdir -p db/sql

# Déplacer ton script SQL au bon endroit pour l'automatisation
mv woodytoys.sql db/sql/

# Créer le fichier root.env (Mot de passe ROOT de la DB)
nano db/root.env

MARIADB_ROOT_PASSWORD=Timo2006$$$$





nano db.env

MARIADB_HOST=mariadb-tp6
MARIADB_DATABASE=woodytoys
MARIADB_USER=woodytoys
MARIADB_PASSWORD=Timo2006$$$$




MODIFICATION DUHTML dans html/www/products.php

<?php
$dbhost = getenv('MARIADB_HOST');
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');

$connect = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname) 
    or die("Erreur de connexion");
$result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");
?>

<!DOCTYPE html>
<html>
<head>
    <title>Catalogue WoodyToys</title>
    <style>
        /* Design : Fond bleu ciel et centrage */
        body {
            background-color: #87CEEB; /* SkyBlue */
            font-family: 'Segoe UI', Tahoma, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding-top: 50px;
        }
        h1 { color: #333; text-shadow: 1px 1px 2px white; }

        /* Style du tableau */
        table {
            background-color: white;
            border-collapse: collapse;
            width: 70%;
            box-shadow: 0px 4px 15px rgba(0,0,0,0.2);
        }
        th, td { padding: 15px; border: 1px solid #ddd; text-align: center; }
        th { background-color: #2c3e50; color: white; }
        tr:nth-child(even) { background-color: #f9f9f9; }
    </style>
</head>
<body>
    <h1>Catalogue WoodyToys - Groupe L2-4</h1>

    <table>
        <tr>
            <th>ID</th>
            <th>Désignation du produit</th>
            <th>Prix</th>
        </tr>

        <?php
        // Boucle d'affichage des résultats
        while ($row = mysqli_fetch_array($result)) {
            printf("<tr><td>%s</td> <td>%s</td> <td>%s €</td></tr>",
                $row[0], $row[1], $row[2]);
        }
        
        // Fermeture de la connexion
        mysqli_close($connect);
        ?>
    </table>
</body>
</html>




sudo rm -f /etc/resolv.conf




docker compose -p tp6 down
export DOCKER_API_VERSION=1.41
docker exec nginx-tp6 ping mariadb-tp6
docker compose -p tp6 up -d

docker network connect tp6_fresh_backend php-tp6



curl -kI https://localhost:8443/www/products.php


<img width="996" height="176" alt="image" src="https://github.com/user-attachments/assets/9ee3c77a-7490-4abd-856d-d241b034a66c" />



https://91.134.138.162:8443/www/products.php

<img width="1893" height="789" alt="image" src="https://github.com/user-attachments/assets/0c5d7772-f163-474a-ad14-992b667e91f1" />
















## **2. Sécurisation serveur**

La première étape consiste à sécuriser le(s) serveur(s) impliqué(s) dans notre service web, via le [hardening](https://en.wikipedia.org/wiki/Hardening_(computing)), afin de diminuer la surface d’attaque.

Pour rappel, cela consiste entre autres à, pour chaque serveur impliqué :

mettre à jour régulièrement tous les logiciels et dépendances pour disposer des derniers patchs de sécurité,
supprimer tout logiciel, service et/ou fonctionnalité inutile,
s’assurer que seuls les services nécessaires sont à l’écoute sur les ports TCP/UDP,
mettre en place des outils de protection tels que des firewalls ou Fail2Ban.
Dans notre cas de figure, nous utilisons une couche d’abstraction avec la conteneurisation. Il faut donc appliquer la procédure à plusieurs niveaux :

au plus haut niveau, à savoir le VPS. Cela est normalement fait depuis le TP3.
au niveau de la couche intermédiaire (Docker Engine) : assurez-vous d’utiliser une version à jour.
au niveau des containers :
Assurez-vous d’utiliser des images à jour (mais évitez la version taggée latest, qui pourrait manquer de stabilité pour un usage en production).
Vérifiez l’origine des images utilisées (certains outils existent pour en vérifier les vulnérabilités).
Assurez vous de ne publier de ports qu’en cas d’absolue nécessité. Dans notre cas, seul le serveur nginxa besoin d’être contacté depuis l’extérieur. La dbet le container phpdoivent rester isolés.
au niveau des configurations des services à l’intérieur des containers : n’utilisez jamais de configuration “à l’aveugle” : vous devez comprendre chaque ligne de configuration utiliée et pouvoir justifier son utilité.
au niveau du code applicatif : dans le cas du web, de nombreuses vulnérabilités sont liées au code, donnant lieu par exemple aux attaques par injection. Les menaces et contre-mesures spécifiques à cette thématiques seront explorées dans le cours Dev III.
Vérifiez que la sécurisation de votre VPS est assurée (cfr TP3)
Vérifiez que vous utilisez des images officielles et exemptes de vulnérabiltiés, en évitant le tag latest
Vérifiez via netstat, nmapet docker psque seuls les ports nécessaires sont publiés et accessibles depuis l’extérieur de votre VPS (au stade actuel : uniquement le port TCP 80 pour le service web)





Comme nous avpns deja bien configugre le fchier dckercoposetaml il y apas besoi, ici nous avaons juste a fare des test

Cette commande affiche une liste simplifiée des containers avec leur nom et les ports réseaux qu'ils utilisent.


docker ps --format "table {{.Names}}\t{{.Ports}}"

<img width="1353" height="148" alt="image" src="https://github.com/user-attachments/assets/8ba826d0-ea63-4043-936b-23efd34dbdff" />




oN VA FAIRE UN TEST POUR VOIR AVEX QUI EONT EST concetr

nano html/www/check_db.php

<?php
$dbhost = getenv('MARIADB_HOST');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
$dbname = getenv('MARIADB_DATABASE');

$c = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname);
$res = mysqli_query($c, "SELECT USER(), CURRENT_ROLE();");
$row = mysqli_fetch_row($res);
echo "Connecté en tant que : " . $row[0];
?>

https://91.134.138.162:8443/www/check_db.php


<img width="1267" height="163" alt="image" src="https://github.com/user-attachments/assets/01825f91-0322-4c98-a996-38cbf459af03" />



rm html/www/check_db.php











## **3. Sécurisation des données**


Les données sont la plupart du temps un des assets les plus importants d’une entreprise. Leur intégrité, leur confidentialité et leur disponibilité doivent être particulièrement protégées. Notre infrastructure actuelle mérite quelques contre-mesures supplémentaires à ce niveau.

Dans notre cas pratique, nous avons une base de données qui est destinée à recevoir de nombreuses données essentielles pour l’entreprise : l’état des stocks, les commandes des clients, les coordonnées de ces derniers, etc. Cette DB n’a besoin d’être contactée que pour deux raisons :

par le serveur php, pour la récupération des données,
et éventuellement par un administrateur pour des raisons de maintenance.
Le principe du moindre privilège nous dicte donc d’empêcher toute connexion autre que ces deux là. Pour cela, plusieurs options sont possibles :

Empêcher l’accès réseau par d’autres containers par la ségrégation dans un subnet dédié
Configurer la base de données pour limiter les connexions à des IPs et utilisateurs spécifiques.
(Notez que ces principes s’appliquent de manière similaire dans une situation non conteneurisée. )







## **3.1. Isolation de la base de données**

Actuellement, nos trois containers sont regroupés dans un même subnet. Cela signifie qu’en cas de compromission du serveur web, un pirate disposerait d’un accès réseau immédiat à la DB. Nous pouvons lui compliquer la tâche en séparant le serveur nginxde la db, en les plaçant dans deux subnets différents.

<img width="966" height="772" alt="image" src="https://github.com/user-attachments/assets/31776236-729b-4f3b-bdef-71a54a9713f8" />



Créez, dans votre fichier Compose, deux réseaux Docker : dmzet db_netet connectez-y les containers de manière appropriée. Notez que grâce à la résolution de noms Docker, nous n’avons pas besoin de modifier d’adresse IP dans nos fichiers de configuration!
Vérifiez à l’aide de ping la connectivité entre le container nginxet le container php, celle entre le container phpet la db, ainsi que la non-connectivité entre le nginxet la DB.



1. Dans le docker-compose.yaml (Segmentation Réseau)
Les réseaux isolés : Nous avons ajouté la section networks: tout en bas et assigné chaque service à un sous-réseau spécifique.

nginx est uniquement sur frontend.

mariadb est uniquement sur backend.

Résultat : Le serveur Web est physiquement incapable de "parler" à la base de données directement.

L'utilisateur non-root : Nous avons ajouté l'utilisation du fichier db.env pour charger un utilisateur MariaDB aux droits limités (woodytoys) au lieu de root.


docker-compose.yaml



services:
  nginx:
    build: ./nginx
    container_name: nginx-tp6
    ports:
      - "8080:80"
      - "8443:443"
    volumes:
      - ./html/:/var/www/html/
    networks:
      - frontend
    depends_on:
      - php

  php:
    build: ./php
    container_name: php-tp6
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
    networks:
      - frontend
      # Le réseau 'backend' est connecté manuellement après le 'up' 
      # pour éviter les conflits réseau sur ce VPS spécifique.

  mariadb:
    image: mariadb:11.1
    container_name: mariadb-tp6
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-point-initdb.d/
    networks:
      - backend

networks:
  frontend:
    name: tp6_fresh_frontend
  backend:
    name: tp6_fresh_backend





Le fichier nginx/default.conf a été configuré pour imposer le chiffrement et utiliser des protocoles modernes (TLS 1.2 et 1.3).
Le port 443 : Ajout de listen 443 ssl; pour activer le chiffrement.

La redirection forcée : Ajout du bloc server sur le port 80 qui fait un return 301. Cela oblige les visiteurs à utiliser le HTTPS.

Protocoles sécurisés : Ajout de la ligne ssl_protocols TLSv1.2 TLSv1.3;. On a supprimé les vieux protocoles (TLS 1.0, 1.1) qui ne sont plus sécurisés en 2026.

nginx/default.conf



server {
    listen 80;
    server_name localhost;
    # Redirection forcée vers HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name localhost;

    # Certificats SSL
    ssl_certificate /etc/nginx/ssl/woodytoys.crt;
    ssl_certificate_key /etc/nginx/ssl/woodytoys.key;

    # Hardening TLS
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/html;
    index index.php index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    # Proxy vers PHP-FPM
    location ~ \.php$ {
        fastcgi_pass php:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}



Au lieu d'écrire les mots de passe en dur, on utilise getenv() pour récupérer les informations de manière dynamique et sécurisée.
Suppression des mots de passe "en dur" : Nous avons supprimé les lignes du type $dbpass = "motdepasse";.

Appel aux variables d'environnement : Ajout de la fonction getenv().

Pourquoi ? Si un pirate arrive à lire ton fichier PHP, il ne verra pas ton mot de passe, il verra juste le nom de la variable. Le vrai mot de passe reste caché dans le système Docker.

html/www/products.php


<?php
// Récupération sécurisée des accès via le fichier db.env
$dbhost = getenv('MARIADB_HOST');
$dbname = getenv('MARIADB_DATABASE');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');

// Connexion avec l'utilisateur restreint 'woodytoys'
$connect = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname) 
    or die("Erreur de connexion à la base de données");

$result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");

// ... (ici ton code HTML du tableau bleu) ...
?>




Pour resoudre le pb on a fait ca
En raison d'une instabilité réseau sur le VPS, le déploiement doit suivre ces étapes précises pour garantir que PHP puisse contacter la base de données :

# 1. On lance l'infrastructure
docker compose -p tp6 up -d --build

# 2. On branche manuellement PHP au réseau de la DB (Indispensable !)
docker network connect tp6_fresh_backend php-tp6

# 3. On vérifie que tout est "Up"
docker ps


