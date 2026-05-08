**Troublshouting 2TL2-3**



# Rapport de résolution de bug 

**Groupe :** 2T2-4  
**Composition du groupe :** Timothee, Oumou, William  
- Lien vers l'issue Github du bug considéré

## 1. Retour sur la reproduction du bug
Le bug était simple a reproduire, les étapes était expliquer une par une et était claire. Il suffisait de : 
- cloner le repository
- générer une clef (la commande était donné)
- faire le fichier .env (non expliquer)
- et de build les dockers composes.

## 2. Analyse du problème

*Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément :* 
- *la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)*
- *le résultat obtenu  (screenshot)*
- *la conclusion que vous tirez de cette étape d'analyse*
*Pensez à choisir vos outils de manière adéquate, et n'oubliez pas d'aller consulter les logs, de faire des traces Wireshark et de tester les connectivités à toutes les couches (ping, netstat, nmap, dig, ... )*

### *Exemple de premier symptôme*
- *Commande : depuis un poste client sur Internet, effectuer un ```ping www.lx-y.ephec-ti.be```.* 
- *Résultat obtenu : 100% de perte, request timeout*
- *Conclusions :* 
	- *Le ping a pu partir vers une adresse IP => La résolution DNS a renvoyé une adresse*
	- *Le ping n'est pas revenu => l'hôte est down ou les messages ICMP sont filtrés.*  
### *Second symptome*
- *Commande : ....*
- *Résultat obtenu : ...* 
- *Conclusions : ....* 

## 3. Explication du problème 

*Détaillez ici ce qui posait problème  :* 
- *Le bug en lui-même : ligne de config erronnée, opération non effectuée, ...* 
	- *Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone*
- *L'explication : pourquoi cette erreur a mené aux symptômes observés.*  
	- *Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.*  

# 4. Correction du bug
*Donner les étapes pour corriger le bug.* 

# 5. Validation

## Procédure
*Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.*  
1.  *Commande 1 - résultat attendu*
2. *Commande 2 - résultat attendu*
3. *...* 
## Vérification
- *Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu.*  













# **Partie que j'ai essaye, on a clone le depot des autres puis j'ia fait ca qui etait pas bien precise et pb avec le .env**

La solution :
Tu dois créer ce fichier manuellement dans le dossier tp6_web. Voici une commande rapide pour créer un fichier avec des valeurs par défaut pour tester :

Bash
cat <<EOF > ~/tps-admin-ii-2026-2tl1-3/tp6_web/db.env
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=woodytoys
MYSQL_USER=user
MYSQL_PASSWORD=password
EOF
2. Relancer l'infrastructure
Maintenant que le fichier .env existe, réessaie la commande :

Bash
docker compose up -d --build
3. Pourquoi docker inspect a échoué ?
L'erreur no such object: [NOM_DU_CONTAINER_WEB] vient du fait que tu as copié-collé ma variable d'exemple textuellement. Il faut remplacer [NOM_DU_CONTAINER_WEB] par le nom réel généré par Docker.

Une fois que le up aura fonctionné, tape ceci pour voir les noms exacts :

Bash
docker compose ps
Le nom ressemblera probablement à tp6_web-web-1. C'est ce nom là qu'il faudra inspecter.

4. Analyse du Bug Report (Anticipation)
Le groupe mentionne : "Le container web (Nginx) crash instantanément".
Une fois que tu auras réussi à lancer le projet avec le fichier .env, si le container web passe en Exited, fais ceci pour voir la cause réelle :

Bash
docker compose logs web
Ce qu'il faut chercher dans les logs :

"host not found in upstream" : Nginx ne trouve pas le container php sur le réseau dmz.

"BIO_new_file... no such file or directory" : Nginx ne trouve pas les certificats SSL.

Note sur les certificats : Dans ton premier message, on voit que les certificats sont dans ~/tps-admin-ii-2026-2tl1-3/certs, mais tu lances Docker depuis ~/tps-admin-ii-2026-2tl1-3/tp6_web. Vérifie dans le fichier docker-compose.yml si le chemin vers les certificats est correct (il devrait probablement pointer vers ../certs/).


**Comande pour voir les log du pb**
Dans leur rapport, le groupe explique vouloir une architecture sécurisée :
Nginx est dans le réseau dmz.
PHP devrai être le pont entre dmz et db_net.

MariaDB est dans db_net.
docker inspect tp6_web-php-1 | grep -A 20 "Networks"




**Puis on chage ca par ca**

 sudo nano ~/tps-admin-ii-2026-2tl1-3/tp6_web/docker-compose.yml

services:
  db:
    image: mariadb:11.1
    env_file:
      - ./db.env
    environment:
      - MARIADB_ROOT_PASSWORD=mypass
    networks:
      - db_net
    volumes:
      - ./woodytoys.sql:/docker-entrypoint-initdb.d/init.sql
      - db_data:/var/lib/mysql
      - ./config/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf:ro

  php:
    build:
      context: .
      dockerfile: php.Dockerfile
    env_file:
      - ./db.env
    networks:
      - dmz      # Ajouté : pour parler à Nginx
      - db_net   # Conservé : pour parler à la DB
    volumes:
      - ./html:/var/www/html

  web:
    image: nginx:1.25
    ports:
      - "8080:80"
      - "4433:443"
    networks:
      - dmz
    volumes:
      - ./config/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./html:/var/www/html:ro
      - ./certs:/etc/ssl/certs:ro
    depends_on:
      - php
      - db

networks:
  dmz:
  db_net:

volumes:
  db_data:



Pourquoi cette modification règle le bug ?
Le rôle de "Passerelle" : Le container php a maintenant un pied dans chaque réseau. Il peut recevoir les requêtes de Nginx via dmz et aller chercher les données dans MariaDB via db_net.

Sécurité préservée : La base de données (db) reste isolée dans db_net. Elle n'a toujours aucun accès direct au réseau dmz, ce qui respecte la consigne de sécurité du TP.

Résolution DNS : Nginx pourra maintenant résoudre le nom d'hôte php car Docker enregistre le nom des services dans le DNS interne de chaque réseau commun.

Pour appliquer les changements :
Une fois le fichier enregistré :

Fais un docker compose down pour nettoyer les anciens réseaux.

Relance avec docker compose up -d --build.

Vérifie que tout tourne avec docker compose ps.
