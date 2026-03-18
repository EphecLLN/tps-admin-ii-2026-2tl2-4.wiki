## **TP6 : Sécurisation du service web public**

**Introduction**

La semaine passée, nous avons mis en place un service web public composé de deux virtual hosts, dont l’un utilise des pages générées dynamiquement en exploitant des données dans une base de données.


## **1. Infrastructure du TP5**

Pour rappel, suite au TP5, voici l’infrastructure que vous devriez avoir configurée :

<img width="899" height="728" alt="image" src="https://github.com/user-attachments/assets/66a01912-c20f-4f2e-a3e3-648565a6bdb4" />


**Votre fichier compose.yml correspondant à cette architecture devrait ressembler à ceci :**

services : 
  nginx:
    build: nginx
    ports:
      - "80:80"
    volumes:
      - ./html/:/var/www/html/

  mariadb: 
    image: mariadb:11.1
    env_file:
      - db/root.env
      - db.env
    volumes: 
      - ./db/sql/:/docker-entrypoint-initdb.d/  #MariaDB container automatically loads SQL script at startup

  php: 
    build: php
    volumes: 
      - ./html/:/var/www/html/
    env_file: 
      - db.env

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



