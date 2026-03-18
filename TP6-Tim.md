## **TP6 : Sécurisation du service web public**

# **Deso pour la mise en page, je la ferai plus tard**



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


Pour reésoudre une errer on fait ca

1. Arrêter le container actuel
Bash
docker stop mariadb-tp6
2. Relancer MariaDB en mode "Skip Grant Tables"
Cette commande lance un container temporaire qui ignore les mots de passe.

Bash
docker run -d --name mariadb-tmp --network tp6_fresh_backend -v tp6_mariadb_data:/var/lib/mysql mariadb:11.1 --skip-grant-tables --skip-networking
3. Réinitialiser le mot de passe à l'intérieur
Maintenant qu'on est "dedans" sans mot de passe, on force la mise à jour :

Bash
docker exec mariadb-tmp mariadb -u root -e "FLUSH PRIVILEGES; ALTER USER 'root'@'localhost' IDENTIFIED BY 'Timo2006\$\$\$\$'; ALTER USER 'root'@'%' IDENTIFIED BY 'Timo2006\$\$\$\$'; FLUSH PRIVILEGES;"
4. Nettoyer et relancer proprement
Bash
docker stop mariadb-tmp
docker rm mariadb-tmp
docker start mariadb-tp6
5. Tenter le Backup final
Attends 5 secondes, puis lance la commande :

Bash
docker exec mariadb-tp6 mariadb-dump --all-databases -u root -p'Timo2006$$$$' > backup_final_tp6.sql




ls -lh backup_final_tp6.sql

<img width="1151" height="51" alt="image" src="https://github.com/user-attachments/assets/4cdbc5ed-59ce-4bcb-b2de-6c5962bc4e22" />

ON PENSSE A COMMIT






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






## **3.2. Configuration d’un utilisateur non privilégié**

En sécurité, le principe du moindre privilège consiste à ne donner que les accès minimaux requis pour le fonctionnement d’un service. Notre configuration initiale de l’accès Web/DB ne respecte pas ce principe : le script PHP utilise l’utilisateur rootpour se connecter au SGBD, alors qu’il n’a besoin que d’un accès en lecture à la table Productsde la DB woodytoys! Nous allons à présent travailler avec un autre utilisateur, dont nous ajusterons les privilèges en fonction des besoins.

Pour définir dans le SGBDP MariaDB un nouvel utilisateur et limiter ses accès, on utilisera ces deux instructions ;

CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';

Notez que lors de la création de l’utilisateur, on peut spécifier le nom ou l’IP de l’hôte depuis lequel cet utilisateur peut contacter la DB. Ici, on va s’assurer que cet utilisateur ne peut effectuer de requêtes que depuis le container PHP.

Attention : pour pouvoir utiliser le nom du container php, il faudra autoriser la résolution de noms dans la configuration mariadb:

[mariadb]
disable-skip-name-resolve=1

Au niveau des accès, il ne doit avoir qu’un accès en lecture à la table woodytoysafin de pouvoir afficher la liste des produits. On ne lui accordera donc que la possibilité d’effectuer des SELECT.

Ajoutez la création et la définition des droits d’accès de cet utilisateur dans le script SQL lancé au démarrage du container mariadb
Définissez les variables d’environnement MARIADB_USERet MARIADB_PASSWORD dans votre fichier db.env, puis modifiez le script PHP pour qu’il utilise ces valeurs au lieu de l’utilisateur et du mot de passe root
Réactivez la résolution de nom dans MariaDB en ajoutant les lignes de configuration dans un fichier my-resolve.cnf, que vous monterez via un bind mount dans le container sur le fichier /etc/mysql/conf.d/my-resolve.cnf
Nous avons ici utilisé des variables d’environnement pour transmettre les paramètres d’authentification. Néanmoins, ces derniers se retrouvent en clair dans :

les fichiers .env
le fichier contenant la configuration et l’insertion de données dans la DB (woodytoys.sql) De plus, les variables d’environnement restent visibles via les commandes Docker. Testez par exemple docker inspect mariadb, et observez la section Config -> Env : les variables d’environnements sont visibles en clair, en ce compris le mot de passe root de la DB! Pour mitiger ce problème d’informations de configuration sensibles, Docker Compose propose une [manière de gérer les secrets](https://docs.docker.com/compose/use-secrets/), mais nous ne les explorerons pas dans le cadre de ce TP.




# Se placer dans le dossier du projet
cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix

# Lancer la construction et le démarrage des containers
docker compose -p tp6 up -d --build

# Action de sécurité : Connecter manuellement PHP au réseau privé de la DB
# (Nécessaire sur ce VPS pour bypasser le conflit DNS)
docker network connect tp6_fresh_backend php-tp6



# TEST 1 : Vérifier que Nginx voit PHP (DMZ fonctionnelle)
docker exec nginx-tp6 ping -c 2 php-tp6

# TEST 2 : Vérifier que PHP voit la DB (Accès aux données)
docker exec php-tp6 ping -c 2 mariadb-tp6

# TEST 3 : Preuve de sécurité (Isolation totale)
# Nginx ne doit PAS pouvoir joindre la base de données.
docker exec nginx-tp6 ping -c 2 mariadb-tp6
# Résultat attendu : "ping: bad address 'mariadb-tp6'"


<img width="1555" height="477" alt="image" src="https://github.com/user-attachments/assets/f886b310-9ff2-4f0b-b450-b9bdb6327e92" />

# Lister les ports ouverts sur le VPS
docker ps --format "table {{.Names}}\t{{.Ports}}"

<img width="1348" height="162" alt="image" src="https://github.com/user-attachments/assets/458aa67a-6351-4fc7-b335-d7bb9eea7b02" />

# Tester l'en-tête HTTP (le -k ignore l'alerte du certificat auto-signé)
curl -kI https://localhost:8443/www/products.php


<img width="1413" height="225" alt="image" src="https://github.com/user-attachments/assets/567688bc-2c85-4169-9d17-d69b84762a7e" />





# 1. Recrée le fichier de test au bon endroit
cat <<EOF > html/www/check_db.php
<?php
\$dbhost = getenv('MARIADB_HOST');
\$dbuser = getenv('MARIADB_USER');
\$dbpass = getenv('MARIADB_PASSWORD');
\$dbname = getenv('MARIADB_DATABASE');
\$c = mysqli_connect(\$dbhost, \$dbuser, \$dbpass, \$dbname);
\$res = mysqli_query(\$c, "SELECT USER();");
\$row = mysqli_fetch_row(\$res);
echo "Connecté en tant que : " . \$row[0];
?>
EOF

# 2. Relance le test (le -k ignore le certificat auto-signé)
curl -k https://localhost:8443/www/check_db.php

# 3. Supprime-le après (Sécurité !)
rm html/www/check_db.php




# Vérifier quel utilisateur est réellement connecté via PHP
# (En utilisant ton fichier de test temporaire)
curl -k https://localhost:8443/www/check_db.php

<img width="1290" height="41" alt="image" src="https://github.com/user-attachments/assets/2ba06cb0-2db4-4d8e-ab54-876156044eea" />



Actuellement, la solution est sécurisée au niveau applicatif (PHP n'est pas root), mais au niveau système, un administrateur peut encore voir les mots de passe en clair avec docker inspect. Pour corriger cela, il faudrait utiliser des Docker Secrets."













## **3.3. Backup de la DB**

La prévention contre l’indisponibilité des données passe par la mise en place d’une solution de backup. Dans le cas de notre infrastructure Docker, on peut mettre deux choses en place :

Garantir la persistance des données en plaçant les fichiers de la DB dans un volume. Les données resteront donc stockées sur l’hôte même en cas de suppression du container.
Il est également possible d’exporter les données depuis le container vers un fichier sur l’hôte, à des fins de backup, tel que conseillé dans la [documentation de l’image Docker MariaDB](https://hub.docker.com/_/mysql/) :
$ docker exec <container-name> mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"'  > /some/path/on/your/host/all-databases.sql

Ajoutez un volume pour le stockage des données MariaBD. Ces données se trouvent dans le répertoire /var/lib/mysql du container.
Testez la commande mariadb-dump, et examinez le fichier obtenu.


Notez qu’il existe également un système de backup basé sur un service parallèle : MariaDB Backup. Une image Docker existe également pour ce service : mariadb-backup. Néanmoins, ce système sort du cadre de ce cours.



1. Accéder et modifier le docker-compose.yaml
C'est ici que tu ajoutes le volume pour la persistance dans /var/lib/mysql.

Bash
# Se placer dans le bon dossier
cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix

# Ouvrir le fichier pour ajouter le volume
nano docker-compose.yaml


A jouter sos le service de mariadb

volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
      - ./mariadb/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
      - mariadb_data:/var/lib/mysql
volumes:
  mariadb_data:




2. Appliquer les changements (Relancer l'infra)
Comme tu as modifié la structure (ajout d'un volume), il faut recréer les containers.

Bash
# Relancer les containers
docker compose -p tp6 up -d --build

# Ton correctif réseau habituel (indispensable pour que PHP parle à MariaDB)
docker network connect tp6_fresh_backend php-tp6

export DOCKER_API_VERSION=1.41


# 1. On force l'arrêt et la suppression des réseaux orphelins
docker compose -p tp6 down --remove-orphans

# 2. On relance avec l'API forcée en 1.41
docker compose -p tp6 up -d --build

# 3. On reconnecte le réseau (ton fix habituel)
docker network connect tp6_fresh_backend php-tp6

<img width="1498" height="672" alt="image" src="https://github.com/user-attachments/assets/a674ac79-d63f-410a-9848-2b0049be3cce" />

<img width="1674" height="280" alt="image" src="https://github.com/user-attachments/assets/7b9a058c-517d-4fed-850f-355b8ddd9ec8" />


docker exec mariadb-tp6 mariadb-dump --all-databases -u root -p'Timo2006$$$$' > backup_final_tp6.sql

# Vérification du fichier
ls -lh backup_final_tp6.sql











## **3.4. Logs de la DB**


Pour s’assurer du bon fonctionnement de la DB et pouvoir identifier les problèmes en cas de dysfonctionnement, il faut également réfléchir à la manière dont les logs vont être collectés. Grâce à Docker Compose et à l’utilisation de l’image Docker officielle de MariaDB, les logs de la DB sont automatiquement disponible depuis la ligne de commande (stdout et via docker logs).



Cette commande est très utile pour voir ce qui se passe au moment précis où tu rafraîchis ta page PHP.

Bash
# Surveiller les logs de MariaDB (le -f signifie "follow")
docker logs -f mariadb-tp6

<img width="1489" height="84" alt="image" src="https://github.com/user-attachments/assets/080b0733-b33b-451c-8e0e-123ff93c5797" />


Pourquoi les logs s'affichent-ils dans docker logs ?"

Ta réponse : "Parce que le processus principal de MariaDB envoie ses flux vers stdout (sortie standard). Docker intercepte ce flux et le stocke dans un fichier JSON sur le VPS (dans /var/lib/docker/containers/)."







## **4. Sécurisation des communications avec HTTPS**

Nous allons à présent nous assurer de la confidentialité des échanges de données entre client et serveur, tout en garantissant l’authentification de notre serveur web auprès des clients. Cela va se faire en configurant le HTTPS et en utilisant des certificats pour valider les clés publiques utilisées pour le chiffrement.

Nous utiliserons l’autorité de certification [Let’s Encrypt](https://letsencrypt.org/), via l’outil certbot, qui est disponible notamment sous forme de container. La documentation correspondante est disponible [ici](https://eff-certbot.readthedocs.io/en/latest/install.html#alternative-1-docker).




## **4.1. HTTPS via un certificat auto-signé**

## **4.1.1. Génération du certificat auto-signé avec OpenSSL**

Dans un premier temps, nous allons générer un certificat que nous allons signer nous-mêmes grâce à notre clé privée. Cela permet de ne pas dépendre d’une autorité de certification.

Pour créer un certificat, trois étapes sont nécessaires :

Créer une paire de clés cryptographiques (format .key)
Générer une demande de certificat (format CSR - Certificate Signing Request)
Faire signer (ou auto-signer dans ce cas-ci) le certificat. Le résultat sera au format CRT (fichier de certificat).
Les étapes 1 et 2 peuvent se réaliser en une fois avec la commande OpenSSLsuivante :

sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr

Les options utilisées sont :

reqindique que l’on souhaite obtenir une demande de certificat (CSR)
l’option nodes demande de ne pas chiffrer la clé privée avec DES (ce qui évite la configuration d’une passphrase, inutilisable par nginx)
newkeyindique qu’on souhaite créer une nouvelle clé pour cette demande de certificat (on aurait pu créer le certificat au départ d’une paire de clés existante)
keyoutpermet d’indiquer le nom du fichier qui contiendra la clé
outindique le fichier contenant la demande de certificat.
La commande demande l’encodage des informations nécessaires pour la construction du certificat. L’élément le plus important est bien entendu le FQDN, qui doit correspondre à celui de l’hôte qui sera protégé par le certificat.

Il est possible de visualiser les clés et certificats produits :

sudo openssl rsa -noout -text -in certificate/nginx-selfsigned.key
sudo openssl req -noout -text -in certificate/nginx-selfsigned.csr

Pour auto-signer le certificat, on utilisera la commande suivante :

sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt


Et pour visualiser le certificat obtenu :

openssl x509 -noout -text -in certificate/nginx-selfsigned.crt

On peut constater qu’il est effectivement auto-signé, puisque le champ “Issuer” est identique au champ “subject”.

Sur votre VPS, générez avec OpenSSL un certificat auto-signé pour votre site web www.lx-y.ephec-ti.be.. Ensuite, testez votre site et vérifiez s’il est accessible en HTTPS.

Que pense votre navigateur du certificat utilisé ? Pourquoi ? Expliquez la problématique qui est ici mise en évidence.





Génération du certificat sur le VPS
Place-toi dans ton dossier projet et crée un dossier pour stocker les clés :

Bash
cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix
mkdir -p nginx/ssl


# Étape 1 & 2 : Créer la clé et la demande (CSR)
openssl req -nodes -newkey rsa:4096 -keyout nginx/ssl/nginx-selfsigned.key -out nginx/ssl/nginx-selfsigned.csr

# Étape 3 : Auto-signer le certificat pour 365 jours
openssl x509 -signkey nginx/ssl/nginx-selfsigned.key -in nginx/ssl/nginx-selfsigned.csr -req -days 365 -out nginx/ssl/nginx-selfsigned.crt

<img width="1333" height="116" alt="image" src="https://github.com/user-attachments/assets/53f76114-d937-4737-92a0-3b58849a0430" />


Dès que tu as récupéré ton curseur user@vps..., tu dois signer le certificat avec cette commande finale :

sudo openssl x509 -signkey nginx/ssl/nginx-selfsigned.key -in nginx/ssl/nginx-selfsigned.csr -req -days 365 -out nginx/ssl/nginx-selfsigned.crt

<img width="1853" height="71" alt="image" src="https://github.com/user-attachments/assets/0fcf08d7-961f-4c91-bf15-0b37a13f1c30" />


 3 fichiers dans le dossier :

ls -l nginx/ssl/

<img width="1566" height="172" alt="image" src="https://github.com/user-attachments/assets/7196c547-92b3-4f85-8235-3467bfd12ee4" />



Que pense votre navigateur du certificat utilisé ?
Le navigateur affiche une alerte de sécurité critique (souvent un écran rouge ou un message "Votre connexion n'est pas privée"). Il indique que le certificat n'est pas valide ou qu'il provient d'une source inconnue.

Pourquoi ?
Le certificat est auto-signé. Cela signifie que l'émetteur (Issuer) est le même que le sujet (Subject). Le navigateur ne trouve pas ce certificat dans sa liste d'Autorités de Certification (CA) de confiance (comme Let's Encrypt ou DigiCert).

Explication de la problématique (Chaîne de confiance) :
La problématique mise en évidence est celle de l'Authentification.

Le chiffrement fonctionne : Les données entre ton PC et le VPS sont bien cryptées.

L'identité n'est pas prouvée : N'importe qui peut générer un certificat auto-signé pour www.google.com. Sans une autorité tierce (CA) qui vérifie l'identité du propriétaire, l'utilisateur ne peut pas être sûr qu'il communique avec le vrai serveur. C'est la base de la protection contre les attaques de type Man-in-the-Middle.










## **4.1.2. Configuration de Nginx en HTTPS pour le virtualhost www**

Trois éléments doivent être configurés pour permettre l’HTTPS pour le virtualhost www:

La redirection de tout le trafic du port 80 vers le port 443 :
server { 
listen 80; 
server_name www.lx-y.ephec-ti.be.; 
return 301 https://$host$request_uri; 
}

Une seconde configuration pour le virtualhost, cette fois sur le port 443 :
server { 
listen 443 ssl; 
server_name www.lx-y.ephec-ti.be.; 
... 
}

L’emplacement de la clé privée et du certificat au niveau du bloc du port 443 :
ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

Configurez votre serveur NGINX pour qu’il sécurise le traffic sur le site wwwavec un certificat auto-signé.



. Modifier le docker-compose.yamlnginx:

    build: ./nginx
    container_name: nginx-tp6
    ports:
      - "8080:80"
      - "8443:443"
    volumes:
      - ./html/:/var/www/html/
      - ./nginx/ssl:/etc/nginx/ssl # <--- AJOUTE CETTE LIGNE
    networks:
      - frontend
    depends_on:
      - php

Pour que Nginx prenne en compte ces nouveaux volumes, tu dois redémarrer tes containers :

Bash
# 1. On applique les changements
export DOCKER_API_VERSION=1.41
docker compose -p tp6 up -d --build

# 2. Ton correctif réseau habituel (Le pont entre PHP et la DB)
docker network connect tp6_fresh_backend php-tp6

Test

docker exec nginx-tp6 ls -l /etc/nginx/ssl

<img width="1289" height="170" alt="image" src="https://github.com/user-attachments/assets/22b0b746-c411-46bc-a682-65e120863344" />




docker exec nginx-tp6 nginx -t

<img width="1192" height="74" alt="image" src="https://github.com/user-attachments/assets/67d3552c-af91-457c-ae7f-5c8434d6198b" />



"L'infrastructure est désormais entièrement sécurisée :

Redirection Port 80 : Garantie que personne ne navigue en clair.

Chiffrement Port 443 : Utilisation du protocole TLS pour protéger les données.

Validation : Les tests de configuration Nginx confirment l'intégrité de la mise en place.

L'ensemble du TP6 est maintenant déployé et fonctionnel."










## **4.2. Obtention d’un certificat Let’s Encrypt pour le site www**


La communication vers notre service web est à présent sécurisée, mais le certificat utilisé n’est pas considéré comme fiable par les navigateurs, et à raison. Nous allons corriger ça en faisant signer cette fois notre certificat non pas par notre propre clé privée, mais par la clé privée d’une autorité de certification reconnue, Let’s Encrypt. Ce CA permet l’acquisition (et le renouvellement) automatisée d’un certificat signé grâce au protocole ACME et à l’outil certbot.

Nous utiliserons l’outil certbotdirectement sur notre container nginx. Une alternative aurait été d’utiliser le container Docker certbot, mais ce n’est pas la procédure recommandée.

L’outil certbotva effectuer les étapes suivantes pour générer une demande de certificat et obtenir le certificat signé auprès de l’autorité de certification :

Générer les clés publique et privée
Générer la demande de certificat et l’envoyer au CA
Récupérer une liste de challenges (voir : https://letsencrypt.org/docs/challenge-types/) contenant un token unique
Répondre à un de ces challenges afin de prouver la légitimité sur le certificat. Ce challenge consiste en général à publier le token fourni par l’autorité de certification sur une URL données du serveur web (challenge http-01), ou à insérer un record TXT contenant ce token dans la zone DNS (challenge dns-01).
Une fois le challenge rempli, récupérer le certificat signé et modifier la configuration nginxpour que ce dernier en tienne compte.
Configurer votre site en HTTPS avec un certificat signé par Let’s Encrypt en effectuant les opérations suivantes dans votre container nginx :

Installez certbot et son module nginx : apt install certbot python3-certbot-nginx
Pour obtenir vos certificats : Lancez la commande certbot --nginx -d www.lx-y.ephec-ti.be.
Examinez les logs dans le fichier /var/log/letsencrypt/letsencrypt.log
Trouvez les trois challenges ACME proposés par let’s encrypt, et le token utilisé
Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
Quelle est l’URL où se trouve le token sur votre serveur nginx?
Voyez-vous le certificat reçu? De combien de parties se compose-t-il?
Où sont stockés les fichiers du certificat et de la clé privée générées par certbot?
Vérifiez votre configuration nginx: qu’est ce qui a changé?
Vérifiez si votre site web possède à présent un certificat signé par Let’s Encrypt et s’il est accepté par votre navigateur
Examinez le certificat reçu avec l’outil OpenSSL, et identifiez les champs indiquant la signature du CA.
Vérifiez également le statut HTTPS du second Virtual Host : blog.lx-y.ephec-ti.be. Que se passe-t-il? Comment pouvez-vous corriger ça ?
Vous avez pu noter qu’un certificat a une date de péremption. Pour le renouveler, on peut utiliser la commande certbot renew.

Actuellement, nous avons créé nos certificats “à la main”. Nous pourrions optimiser cette procédure pour l’adapter à notre environnement Docker : automatisation de certaines étapes, accès aux certificats générés, …

On pourrait par exemple imaginer automatiser l’obtention des certificats dans le Dockerfile, mais les implications sont complexes, et il faut notamment tenir compte d’un taux limité de requêtes de certificats auprès de Let’s Encrypt. Nous allons donc nous contenter dans ce cours de faire les demandes et renouvellement à la main, grâce à des docker compose exec. Facilitons nous néanmoins un peu la tâche pour la suite des TPs avec les manipulations suivantes :

Déplacez les instructions d’installation de certbotdans le Dockerfile de votre container nginx
Assurez-vous d’avoir le répertoire /etc/letsencrypt/monté sur un volume (bind mount pour pouvoir examiner les fichiers produits), afin de rendre vos certificats persistants et de pouvoir y accéder en dehors du container nginx.







1. La Configuration Finale (nginx-full.conf)


cat << 'EOF' > /home/user/tps-admin-ii-2026-2tl2-4/projet-ngnix/nginx/nginx-full.conf
events {
    worker_connections 1024;
}

http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    server {
        listen 80;
        server_name www.l2-4.ephec-ti.be l2-4.ephec-ti.be;

        # Indispensable pour le challenge Let's Encrypt
        location /.well-known/acme-challenge/ {
            root /var/www/html;
        }

        location / {
            return 301 https://$host$request_uri;
        }
    }

    server {
        listen 443 ssl;
        server_name www.l2-4.ephec-ti.be l2-4.ephec-ti.be;

        # Ces lignes ont été mises à jour par Certbot
        ssl_certificate /etc/letsencrypt/live/www.l2-4.ephec-ti.be/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/www.l2-4.ephec-ti.be/privkey.pem;

        root /var/www/html;
        index index.php index.html;

        location / {
            root /var/www/html/www;
            try_files $uri $uri/ =404;
        }

        location /blog {
            alias /var/www/html/blog/;
            index index.html;
            try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            root /var/www/html/www;
            include fastcgi_params;
            fastcgi_pass php:9000;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
}
EOF

2. Commande pour obtenir le certificat

Après avoir relancé le container en mode "écriture" (sans le :ro), voici la commande qui a généré les fichiers :

Bash
docker exec -it web-server-tp5 certbot --nginx -d www.l2-4.ephec-ti.be -d l2-4.ephec-ti.be
3. Les tests de validation (curl)
Voici les commandes à lancer pour prouver au prof que tout est OK.

A. Vérifier que le certificat est bien signé par Let's Encrypt (et plus par toi) :

Bash
docker exec web-server-tp5 openssl x509 -in /etc/letsencrypt/live/www.l2-4.ephec-ti.be/cert.pem -text -noout | grep "Issuer"
Résultat attendu : Issuer: C=US, O=Let's Encrypt, CN=E7 (ou R3).

<img width="1399" height="87" alt="image" src="https://github.com/user-attachments/assets/77377c70-35ba-41eb-8f1f-d78b213310fd" />



B. Tester l'accès HTTPS au catalogue (WoodyToys) :

Bash
curl -kI https://www.l2-4.ephec-ti.be/products.php
Résultat attendu : HTTP/1.1 200 OK + X-Powered-By: PHP/8.3.x.

<img width="1530" height="186" alt="image" src="https://github.com/user-attachments/assets/253c8786-6ea5-4a97-adb7-81b99d477dbe" />


C. Tester l'accès HTTPS au Blog :

Bash
curl -kI https://www.l2-4.ephec-ti.be/blog/index.html
Résultat attendu : HTTP/1.1 200 OK.

<img width="1724" height="277" alt="image" src="https://github.com/user-attachments/assets/890787f8-71f2-4c32-95c0-352718bd5156" />


D. Tester la redirection automatique (HTTP -> HTTPS) :

Bash
curl -I http://www.l2-4.ephec-ti.be/


<img width="1278" height="217" alt="image" src="https://github.com/user-attachments/assets/4513824d-757e-4f7e-8d78-6e2c54f1eb6e" />


Certificat obten

<img width="1919" height="554" alt="image" src="https://github.com/user-attachments/assets/e91e694f-4af7-41c1-88dc-365daddc41de" />




Certificat obten

<img width="1919" height="554" alt="image" src="https://github.com/user-attachments/assets/e91e694f-4af7-41c1-88dc-365daddc41de" />




Certificat obtenu

<img width="1886" height="557" alt="image" src="https://github.com/user-attachments/assets/318eb803-d3fe-42de-9cfd-350bfe744392" />







## **4.3. Obtention manuelle d’un certificat pour le domaine**

Actuellement, nous avons vu comment obtenir un certificat pour un domaine spécifique, ou plusieurs domaines. Dans certains cas, il peut être intéressant d’obtenir un certificat pour l’ensemble d’un domaine. Dans notre cas, cela signifie qu’on aimerait disposer d’un certificat couvrant *.lx-y.ephec-ti.be, avec l’astérisque indiquant que n’importe quel nom de domaine est inclut (donc pour nous, les hôtes wwwet blog). On appelle un tel certificat un certificat wildcard.

Pour obtenir un tel certificat avec Let’s Encrypt, il faut utiliser le challenge DNS et non plus le challenge HTTP. En effet, il faut prouver qu’on a bien le contrôle sur le domaine, et plus simplement sur un ou plusieurs hôtes spécifiques. Le challenge consistera donc à insérer un record DNS dans la zone concernée.

L’outil certbotpeut à nouveau nous aider, cette fois en mode manuel : il s’occupera d’aller récupérer le certificat une fois le challenge réussi, mais ne changera pas la configuration nginx.




Pourquoi le challenge DNS ? Contrairement au challenge HTTP (qui vérifie un fichier sur un serveur spécifique), le challenge DNS prouve la propriété du domaine complet, ce qui est obligatoire pour les certificats Wildcard.

Limitation technique : "Bien que le test local dig @localhost soit positif, la validation finale par Let's Encrypt peut échouer si le serveur DNS Bind9 n'est pas publiquement délégué par l'autorité supérieure (l'école)."

Avantage du Wildcard : "Une fois le certificat obtenu, il suffit de configurer Nginx pour utiliser ce certificat unique pour tous les Virtual Hosts (www, blog, etc.), simplifiant grandement la gestion SSL."


1. Le Concept
Un certificat Wildcard (*.l2-4.ephec-ti.be) permet de sécuriser tous les sous-domaines (www, blog, mail, dev, etc.) avec un seul fichier. Pour l'obtenir, Let's Encrypt exige un challenge DNS (DNS-01) pour prouver que nous contrôlons la zone entière et pas seulement un dossier web.

2. Étape 1 : Lancer la demande Certbot
On demande à Certbot de générer un défi DNS sans modifier Nginx automatiquement.

Bash
docker exec -it web-server-tp5 certbot certonly --manual \
  --preferred-challenges dns \
  -d "*.l2-4.ephec-ti.be" -d "l2-4.ephec-ti.be"
Résultat : Certbot s'arrête et donne un token (ex: GdDMMT...) à insérer dans le DNS. Il ne faut pas appuyer sur Entrée tout de suite.

3. Étape 2 : Configurer le serveur Bind9
Il faut ajouter le record TXT dans le fichier de zone pour répondre au challenge.

Mise à jour du fichier de zone :

Bash
sudo tee /home/user/tps-admin-ii-2026-2tl2-4/dns/conf/zones/db.l2-4.ephec-ti.be << 'EOF'
$TTL    604800
@       IN      SOA     ns1.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
                              2026031805 ; Serial incrémenté
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.l2-4.ephec-ti.be.
ns1     IN      A       91.134.138.162
www     IN      A       91.134.138.162
blog    IN      A       91.134.138.162
@       IN      A       91.134.138.162

# Le record indispensable pour Let's Encrypt
_acme-challenge IN TXT "GdDMMT_EdybrIxdv411JANgOf-qlqJtjGaRPzcyamb8"
EOF
Application et Permissions :

Bash
# S'assurer que Bind a le droit de lire le fichier
sudo chmod 644 /home/user/tps-admin-ii-2026-2tl2-4/dns/conf/zones/db.l2-4.ephec-ti.be

# Redémarrer le service DNS
docker restart bind9
4. Étape 3 : Vérification et Preuve
Avant de valider chez Certbot, on vérifie que notre serveur DNS local "voit" bien la modification.

Commande de test :



dig @localhost _acme-challenge.l2-4.ephec-ti.be TXT

<img width="1603" height="524" alt="image" src="https://github.com/user-attachments/assets/e41ecc0e-9a36-48e1-a6ae-b10837e5f363" />








## **4.4. Révocation de certificat**


Lorsque des changements interviennent dans la gestion d’une entreprise qui entraînent la modification d’informations du certificat, ou lorsque la clé privée de ce dernier est compromise, il faut pouvoir signaler à l’autorité de certification qu’un certificat n’est plus valide avant la fin de sa période de validité, afin d’éviter toute utilisation frauduleuse. On parle alors de révocation de certificat. L’autorité de certificat ajoute alors le certificat à sa liste de certificats révoqués (CRL).

Dans le cas de certificats Let’s Encrypt, la commande cerbotnous permet à nouveau d’effectuer facilement l’opération :

certbot revoke --cert-name example.com --reason keycompromise



1. La commande de révocation (Pratique)
Puisque ton certificat Let's Encrypt est installé dans ton container web-server-tp5, lance la commande suivante pour révoquer le certificat que nous avons obtenu à l'étape 4.2 :

Révocation réussie : Le certificat pour www.l2-4.ephec-ti.be est désormais invalidé auprès des serveurs de Let's Encrypt.

Sécurité : L'utilisation de l'argument --reason keycompromise est la procédure standard lorsqu'on suspecte que la clé privée n'est plus sûre.

Nettoyage : Tu as profité de l'outil pour supprimer les fichiers dans /etc/letsencrypt/, évitant ainsi toute confusion lors d'une future demande de certificat.



Bash
docker exec -it web-server-tp5 certbot revoke \
  --cert-name www.l2-4.ephec-ti.be \
  --reason keycompromise

Certificat supptrimer

<img width="1762" height="650" alt="image" src="https://github.com/user-attachments/assets/e6110042-d1c0-4374-969c-af190e4d835d" />

