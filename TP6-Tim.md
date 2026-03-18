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
// --- CONFIGURATION DE LA CONNEXION (SÉCURISÉE TP6) ---
// On récupère les variables définies dans le fichier db.env via Docker
$dbhost = getenv('MARIADB_HOST');     // Récupère "mariadb"
$dbname = getenv('MARIADB_DATABASE'); // Récupère "woodytoys"
$dbuser = getenv('MARIADB_USER');     // Récupère "woodytoys"
$dbpass = getenv('MARIADB_PASSWORD'); // Récupère ton mot de passe secret

// Tentative de connexion
$connect = mysqli_connect($dbhost, $dbuser, $dbpass, $dbname) 
    or die("Erreur : Impossible de joindre la base de données sur l'hôte '$dbhost'");

// Requête SQL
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
docker compose -p tp6 up -d

docker network connect tp6_fresh_backend php-tp6



curl -kI https://localhost:8443/www/products.php


<img width="996" height="176" alt="image" src="https://github.com/user-attachments/assets/9ee3c77a-7490-4abd-856d-d241b034a66c" />



https://91.134.138.162:8443/www/products.php

<img width="1893" height="789" alt="image" src="https://github.com/user-attachments/assets/0c5d7772-f163-474a-ad14-992b667e91f1" />


