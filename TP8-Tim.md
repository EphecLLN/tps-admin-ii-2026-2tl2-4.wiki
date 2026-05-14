## **TP8 : Haute disponibilité et optimisation des performances**

Dans le cadre des travaux pratiques en salle avec encadrement et explications orals par le professeur, une [version épurée de cet énoncé](https://epheclln.github.io/admin-II/tps/TP8-synopsis.html) est disponible pour vous permettre de suivre le déroulé sans vous laisser distraire par les explications textuelles. Pour vos révisions et approfondissement à domicile, référez-vous à la version longue pour avoir toutes les explications.

## **Introduction**

**Contexte**

L’entreprise WoodyToys dispose à présent grâce à vous des services de base pour son fonctionnement quotidien : elle dispose d’une zone DNS, d’un site Web dynamique et d’un service mail, tous les trois fonctionnels et sécurisé.

Le CEO se tourne à présent vers vous car il souhaite déployer une application de vente en ligne à grand échelle. Cette application a été développée par une société de consultance en développement, et il souhaite vous confier la mise en production. Son objectif est de garantir à l’utilisateur une expérience fluide et stable, tout en ayant de fortes ambitions pour ce service en terme d’audience.
Il vous demande donc expressément de garantir un site robuste, performant et prévu pour pouvoir monter en charge.

Vous allez prochainement recevoir le code de l’agence de consultance, déjà packagé pour pouvoir être déployé dans des conteneurs. A vous de prévoir une infrastructure d’hébergement qui réponde aux trois contraintes énoncées :

High Availability (HA) : Une application robuste aux pannes
High Throughput : Une expérience utilisateur fluide grâce à un site rapide
High Scalability : Une application prête pour la montée en charge
Hélas, vos premiers contacts avec l’entreprise de dev et vos premiers tests avec leur prototype applicatif indiquent que cela ne sera pas si simple à mettre en place…

**Objectifs**

A la fin de ce TP, vous devez être capable de :

Déployer une image Docker sur dockerHub
Initialiser un Docker Swarm
Exécuter et mettre à jour un service (ex : votre serveur web) sur votre cluster
Ajouter de la redondance à un service pour garantir sa robustesse (HA)
Analyser les performances d’un service et comprendre ses “bottlenecks”
Optimiser l’architecture du service pour optimiser ses performances (High Throughput)
Prérequis techniques
Avant de pouvoir réaliser ce TP, assurez-vous d’avoir :

sécurisé votre VPS, notamment par la mise en place de l’authentification par clé SSH (cfr TP3)
mis en place votre zone DNS, notamment via la délégation (cfr TP4)
avoir idéalement 3 VPS à votre disposition.
1. Découverte Docker Swarm
1.1. Présentation de Docker Swarm
Jusqu’ici, dans le cadre des TPs, vous avez utilisé des conteneurs de façon manuelle : vous les démarrez et arrêtez vous-même, via le client Docker en ligne de commande. Docker Compose vous permet de regrouper les conteneurs par applications, mais une intervention humaine reste nécessaire en cas de plantage. Cela reste gérable pour des petites applications limitées à une seule machine, mais assez vite, il peut devenir nécessaire de répartir les containers sur plusieurs serveurs. La gestion de ces conteneurs devient alors très complexe : il faut surveiller les pannes, équilibrer la charge et gérer les mises à jour sans interruption de service.

L’orchestration résout ces problèmes en agissant comme un pilote automatique qui maintient en permanence l’état désiré de votre système : si un conteneur plante, il est redémarré instantanément ; si la demande augmente, de nouvelles instances sont créées automatiquement. Ce système assure une résilience accrue et la possibilité d’appliquer des mises à jour incrémentielles sans temps d’arrêt, ce qui est essentiel pour les environnements de production.

La solution d’orchestration actuellement la plus utilisée est Kubernetes. Néanmoins, dans le cadre de ce cours, nous allons nous concentrer sur la solution d’orchestration native de Docker, à savoir Docker Swarm.

Docker Swarm est donc un outil d’orchestration de conteneurs Docker qui facilite la gestion et la mise à l’échelle de l’infrastructure Docker existante. Il permet une haute disponibilité en utilisant un groupe (cluster) d’hôtes Docker fonctionnant en “mode Swarm”. Dans ce cadre, certains de ces hosts (nodes) vont agir en tant que managers(pour gérer le cluster, également parfois appelé swarm) et d’autres vont uniquement agir en tant que workers.

<img width="956" height="516" alt="image" src="https://github.com/user-attachments/assets/a4fcb48f-4959-46dd-97fe-cf2931531d37" />

<img width="908" height="519" alt="image" src="https://github.com/user-attachments/assets/1a98251c-b1d1-4e06-9416-9b618d9bb57d" />









## **1.2. Environnement de travail et organisation**

Nous allons, dans ce module, déployer un service Web composé de plusieurs containers, qui seront répartis sur différentes machines, à savoir vos VPS.

Chacun de vos VPS sera donc un node dans un cluster Docker Swarm, de type manager ou worker. Il est indispensable d’avoir plusieurs managers pour des raisons de robustesse : s’il n’y en a qu’un, il constitue un single point of failure, et empêche l’objectif de haute disponibilité. Notez qu’il n’est pas non plus toujours conseillé d’avoir trop de managers car cela augmente la charge globale. Cependant, pour atteindre un maximum de haute disponibilité, nous devons avoir un minimum de 3 managers. Si vous n’avez que 2 VPS à votre disposition, le TP reste faisable mais notez que votre solution sera moins robuste (pour les curieux, c’est lié au concept de [quorum](https://docs.docker.com/engine/swarm/admin_guide/)).

Afin de vous faciliter la vie dans la gestion de vos machines, nous vous conseillons de modifier le nom d’hôte de vos VPS pour un nom plus lisible. Vous pouvez effectuer cette modification à l’aide de la commande suivante :

     sudo hostnamectl set-hostname manager1

     sudo nano /etc/hosts

**Remplacer par ca 127.0.1.1       manager1**

     127.0.1.1       manager1










## **1.3. Mise en place de votre Swarm**

Ce chapitre étant fortement inspiré du [tutoriel officiel](https://docs.docker.com/engine/swarm/swarm-tutorial/), nous vous invitons à vous y référer si quelque chose ici semble incomplet.

# **1.3.1. Initialisation**

Pour initialiser un Swarm, il suffit de taper, dans votre premier VPS:

     docker swarm init

Cette commande vous indique comment joindre des machines à votre cluster. Par exemple, pour rajouter un node manager, tapez :

     docker swarm join-token manager

Vous pouvez si vous le souhaitez rajouter également rajouter des nodes qui seraient derrière un NAT, tel que votre ordinateur portable. Cependant, il est possible que les restrictions EPHEC ne vous le permettent pas de le faire lors du TP.

Pour voir si votre docker host fait bien partie d’un Docker Swarm, vous pouvez taper ceci et vérifier le contenu de la section “Swarm” :

     docker info




**On commence par initialiser le dockerswan**

     docker swarm init

**Generer un token**

     docker swarm join-token manager

**Verifier**

     docker info

<img width="1083" height="911" alt="image" src="https://github.com/user-attachments/assets/4d0a8664-a430-4413-b05b-b12052630b0d" />

.

<img width="876" height="908" alt="image" src="https://github.com/user-attachments/assets/29128c82-b434-4895-bceb-20accd2a7eae" />







## **1.3.2. Gestion des Node**

Vous avez à présent des nodes manager et des nodes worker. Puisque seuls les nodes manager gèrent le cluster Swarm, il est impératif d’être sur un node manager pour configurer les éléments concernant ce cluster.

Depuis un manager, vous pouvez taper docker node ls pour lister les nodes, docker node promote ou docker node demote pour changer le type d’un node. Pour désigner un noeud, vous pouvez soit utiliser son ID, soit son hostname.

Note: si vous avez rajouté votre propre laptop au cluster, évitez de le promouvoir (ou de le laisser promu à la fin du TP). Cela pourrait vous jouer des tours car les nodes manager sont cruciaux pour le fonctionnement du cluster et s’il en manque trop, le cluster pourrait ne plus fonctionner.

Tapez docker nodeet observer les opérations disponibles dans cette catégorie de commandes.



**Comment changer le type d’un node?**

On peut changer le type d'un mode avec ces eux commandes.

     docker node promote <ID_ou_Hostname> : pour transformer un worker en manager

     docker node demote <ID_ou_Hostname> : pour transformer un manager en worker


**Quelles commandes docker node sont disponibles, et lesquelles pourraient vous être utiles ?**

Les commandes sont : 

ls : Liste tous les nœuds, leur rôle et leur état

promote : Pour gérer les rôles des machines

ps : Liste les tâches  qui tournent sur un nœud spécifique

inspect : Affiche les détails techniques

update : Permet de modifier le statut d'un nœud 

rm :  Supprime un nœud du cluster


**Test docker node ls**

     docker node ls 

<img width="1220" height="92" alt="image" src="https://github.com/user-attachments/assets/9b829bb2-ad8e-4549-a46c-fdfc8223e79c" />







## **1.3.3. Docker Service**

Un service Swarm est une abstraction qui regroupe un ou plusieurs conteneurs identiques, appelés tasks, qui constituent ensemble un service cohérent. Les différentes tasksd’un service peuvent tourner soit sur le même node, soit sur plusieurs nodesdu cluster.

Mise à disposition des images via Docker Hub
Nous allons commencer par créer un service web simple, composé d’une unique page web statique. Comme ce site web est destiné à tourner en production, nous n’allons pas utiliser de bind mountpour les fichiers html, mais construire une image avec tout les fichiers nécessaires.

Voici un exemple de Dockerfile pour une telle image :

     FROM nginx:1.25.4
     COPY ./index.html /usr/share/nginx/html/

Créez une page index.html, puis construisez l’image correspondante et vérifiez qu’elle fonctionne bien.

Jusqu’ici, nous avons lancé un seul conteneur sur base d’une image précise, sur un hôte donné. Avec un Docker Swarm, d’autres possibilités d’ouvre à nous, et nous pouvons laisser le Swarm géré lui-même le déploiement de notre site/service, sur n’importe quel noeud, et éventuellement en plusieurs exemplaires (tasks).

Puisque cette image est susceptible d’être utilisée par n’importe quel nodedu cluster, nous allons l’héberger sur un repository distant, accessible par tous les nodes. Le plus simple est d’utiliser le repository officiel Docker Hub, qui est celui que vous utilisez déjà pour récupérer les images de base.

Créez vous un compte sur DockerHub si vous n’en avez pas encore. Garder vos username/mot de passe à disposition pour la suite.
Relancez le build de l’image créée plus tôt, pour inclure votre nom d’utilisateur dans le nom de l’image : docker build -t <votre_username_docker_hub>/<image_name>:<version> .
Connectez-vous depuis votre VPS sur Docker Hub avec la commande docker login -u <votre_username_docker_hub>
Publiez l’image sur Docker Hub avec la commande suivante : docker push <votre_username_docker_hub>/<image_name>:<version>.
Vérifiez que l’image apparait bien dans l’interface utilisateur de votre compte DockerHub
Lancez manuellement l’image depuis un autre VPS (avec un docker runclassique) pour vous assurez que tout fonctionne (utilisez éventuellement le port 8080 si vous avez d’autres services Web qui tournent).

**On crée le dossier et on rentre dedans**

     mkdir tp8-web
     cd tp8-web

**On crée le fichier HTML** 

        echo "<h1>Bienvenue chez WoodyToys</h1>" > index.html

**On crée le Dockerfile**
      cat <<EOF > Dockerfile
      FROM nginx:1.25.4
      COPY ./index.html /usr/share/nginx/html/
      EOF

**On construit l'image avec ton pseudo**

      docker build -t timo62559/woodytoys:v1 .

**On se connecte (tape ton mot de passe quand il te le demande)**

     docker login -u timo62559

**On envoie l'image sur Internet**

      docker push timo62559/woodytoys:v1

<img width="1123" height="381" alt="image" src="https://github.com/user-attachments/assets/bd221b61-2477-4468-af94-2c78caad7b2d" />


**Sur docker en ligne geerer un autre token pour avoir le mdp**

**MDP**

dckr_pat_DTev5X1kzG9_3kWCwLDMwEezL34

<img width="1201" height="998" alt="image" src="https://github.com/user-attachments/assets/49ee3f54-f5db-4614-8781-6ff5797ffb19" />

**On lance le conteneur**

     chmod 644 index.html

     docker run -d -p 8080:80 timo62559/woodytoys:v1

<img width="1164" height="60" alt="image" src="https://github.com/user-attachments/assets/10956c5b-6d0f-4019-a0a9-b16c6b3e6d2f" />

**Les autre vps qui sont manager 2 et 3 vont aussi faire le docker run**










## **Déploiement d’un service Docker Swarm**

Vous avez à présent une image à votre disposition sur le Docker Hub. Nous allons l’utiliser pour créer un service composé deux répliques de votre site Web. Pour cela, utilisez la commande suivante :

docker service create --name web -p 8080:80 --replicas 2 votre_username_dockerhub/votre_image:version

Cette commande aura pour effet de déployer deux containers (tasks) sur base de votre image, et de rendre le service disponible sur le port 8080 du cluster.

**Creation du service**

      docker service create --name web-woody -p 8080:80 --replicas 2 timo62559/woodytoys:v1


**Sur quels nodes va être exécuté ce service ? Explorer un peu cette question en utilisant les commandes suivantes :**

      docker service ls Pour avoir une vue d'enssemble
      docker service inspect <votre_service> --pretty Precise la tache executer par le vps
      docker ps # sur les différents VPS Conteneur sur les vps

**Notez qu’on a publié un port, mais sur quel VPS ?**

Le 8080

     curl localhost:8080

**Tous les VPS du cluster ou seulement sur les VPS qui font tourner ce Nginx ?**

Grâce au Routing Mesh de Docker Swarm, n'importe quel nœud peut intercepter la requête et la renvoyer vers un nœud qui fait tourner le conteneur.

Pour modifier des paramètres de votre service, vous pouvez évidemment le supprimer (docker service rm votre_service) et le recréer avec les nouveaux paramètres (un réplicas de plus, une nouvelle image, …). Cela marchera, mais ce n’est pas très efficace, et surtout cela implique de devoir stopper votre service ce qui le rent indisponible le temps du redémarage… Et ça, c’est exactement ce qu’on cherche à éviter !

Heureusement Docker Swarm dispose d’une solution à ce problème : la commande docker service update qui va vous permettre de mettre à jour un service en cours d’exécution. Par exemple :

docker service scale <votre_service>=3 permettra de rajouter un réplica à votre service.
docker service update --image=<votre_nouvelle_image> <votre_service> permettra de mettre à jour votre service si son image a changé.
Par défaut, ces mises à jour auront lieu une à la fois et s’arrêtera si l’une des mises à jour ne s’est pas bien passée. Il y a moyen de configurer tout ça, comme par exemple de mettre en place des ‘checks’ qui permettront de s’assurer qu’une mise à jour s’est bien passée avant de passer à la suivante. Mais nous ne verrons pas cela dans le cadre de ce TP (il s’agit des ‘healthcheck’ et paramètres de ‘rolling update’ pour ceux/celles qui seraient intéressé·es).

Afin de manipuler tout ca, vous pouvez couper Docker sur votre VPS (plus pratique que d’éteindre le VPS ;) afin de voir comment votre service réagit. Pour couper Docker, il suffit de taper sudo systemctl stop docker (remplacez ‘stop’ par ‘start’ ou ‘status’ pour le redémarrer ou voir son status)

Explorez rapidement docker service ainsi que les options qu’il propose

**Essayez de “re-scaler” un service ou le mettre à jour.**

     docker service scale web-woody=3

**Mise a jour de l'image**

     docker service update --image timo62559/woodytoys:v1 web-woody



**Que se passe-t’il si vous stoppez un node ?**

Si on stope node, dans docker node ls, le nœud passera en Down. 

Dans docker service ps web-woody, le Swarm détecte la panne et déplace automatiquement la tâche qui était sur le nœud mort vers un nœud vivant.

C'est la Haute Disponibilité.


**Que se passe-t’il si vous “scalez” votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?**

Indisponibilité temporaire car il n'y a qu'une seule instance, le service devient inaccessible immédiatement après l'arrêt du node

Le Manager va détecter que le Swarm s'aperçoit du node est Down et que la consigne (replicas: 1) n'est plus respectée

Le Swarm va choisir automatiquement une autre node disponible dans le cluster et y relancer une nouvelle tâche 

Rétablissement : Après quelques secondes, le service redeviendra accessible sur tout le cluster.









## **1.4. Bilan**

**A ce stade, vous avez pu vous faire la main sur Docker Swarm, via les groupes de commandes suivantes :**

**docker swarm** pour créer et rejoindre le cluster

**docker node** pour gérer les nœuds constituant le cluster

**docker service** pour gérer les services tournant sur votre cluster

Vous avez mis en place un service basé sur une image unique à partir de laquelle vous avez lancé des tasks identiques/redondantes. Pour la suite du TP, 
nous allons travailler avec une architecture plus complexe, et étudier les problématiques qui y sont liées.











## **2. Un nouveau service Web pour WoodyToys**

## **2.1. Découverte de l’application**

Le CEO de WoodyToys est revenu vers vous : l’application vient d’être livrée par l’entreprise de dev. Vous pouvez la trouver sur ce [repository Github](https://github.com/xavier-dubruille/woodytoys).

Bonne surprise : les dev vous ont facilité le travail puisque l’application est fournie sous forme de conteneurs Docker, regroupés via Docker Compose. Jetons-y un oeil :

     version: "3.9"

     services:
       db:
         build: ./database
         cap_add:
           - SYS_NICE
         restart: always
         environment:
           - MYSQL_DATABASE=woody
           - MYSQL_ROOT_PASSWORD=pass

       api:
         build: ./api
         restart: always
         links:
           - "db"

       front:
         build: ./front

       reverse:
         build: ./reverse-proxy
         ports:
           - "80:8080"
         depends_on:
           - front
           - api

**Nous pouvons observer quatre services :**

un Reverse Proxy, qui se charge de recevoir les requêtes et les transmet au service concerné
un serveur web “front-end”, qui se charge de la gestion des fichiers statiques
un serveur web backend, fournissant une API
et une base de données, accessible uniquement à l’API.
Le schéma ci-dessous illustre cette architecture :

<img width="882" height="465" alt="image" src="https://github.com/user-attachments/assets/cf60ec36-beeb-43e2-8fad-8d3afdd9e0e9" />




**Stack Woodytoys**

**Parcourez les fichiers de ce repository : Quelle technologie se cache derrière chaque service?**

Reverse Proxy est utilise généralement Nginx. Son rôle est de recevoir tout le trafic HTTP sur le port 80 et de le dispatcher vers le front ou l'API

Front-end est un serveur de fichiers statiques, souvent basé sur Nginx, servant une application en JavaScript

API (Back-end) le fichier Dockerfile dans le dossier ./api confirme le runtime 

DB les variables d'environnement (MYSQL_DATABASE) indiquent l'utilisation de MySQL 




**Quels sont les flux de données dans cette application ?**

**1. Le Client**

L'utilisateur tape l'adresse dans son navigateur, c'est lui le client. 


**2. Le Reverse Proxy**

C'est le premier contact, il dirige la commande au bon endroit.

Si le client demande le site web, reverse proxy se tourne vers le serveur

Tout se passe en HTTP.


**3. Le Front-end, le serveur**

S'occupe de tout ce qui est visuel : les menus, les fichiers 

Il renvoie les fichiers visuels (HTML/CSS) au client via le proxy


**4. L'API (Le Cuisinier)**

C'est le cerveau. Il reçoit la commande du proxy, la prépare

Il va chercher les ingrédients dans la base de données.

Protocole HTTP 


**5. La DB (La Réserve)**

C'est là que tout est stocké (utilisateurs, stocks)

Elle donne les informations au cuisinier (l'API)

Protocole SQL/MySQL 

**Ouvrir le port 80**

     sudo ufw allow 80/tcp








## **Clonez le repository applicatif sur un de vos VPS, et lancez le fichier Docker-Compose (docker compose up --build). Arrivez-vous à accéder à la page web ?  Si ce n’est pas le cas, vérifiez votre firewall et adaptez éventuellement vos règles ou les numéros de port utilisés par cette application.**

Salut ! On doit valider cette étape du TP sur ton VPS aussi. Peux-tu tester ça ?
L'exercice 
Clone le repo : git clone https://github.com/xavier-dubruille/woodytoys
Lance l'app : cd woodytoys && docker compose up --build -d
Test l'accès : Essaie d'ouvrir http://[TON_IP_VPS] dans ton navigateur.
Si ça ne marche pas (Timeout ou Erreur) :
C'est ce qui m'est arrivé sur mon IP (91.134.138.162). Il faut que tu vérifies ton firewall :
Tape : sudo ufw allow 80/tcp pour ouvrir le port 80.
Vérifie aussi qu'un autre service (genre un Nginx déjà installé) ne bloque pas le port 80 avec : sudo lsof -i :80.


## **EN COURS  EN COURS    EN COURS    EN COURS     EN COURS**











## **2.2. Déploiement de l’application sur Docker Swarm**

La combinaison de plusieurs services, telle que celle décrite dans le docker-compose ci-dessus, correspond dans l’univers Docker Swarm à une stack. Une stackest un ensemble de services qui doivent tourner simultanément, avec des indications concernant l’état souhaité de ces services (ex : nombre de replicaspour chacun d’eux).

Pour déployer une Docker Stack, il suffit de disposer d’un fichier docker-compose.yml, avec cependant quelques différences par rapport à l’usage “manuel” : certaines directives ne seront pas prises en compte dans le mode Swarm, tandis que de nouvelles directives apparaissent. Dans notre cas, nous serons surtout intéressés par la directive replicas. N’hésitez pas à aller consulter la [documentation officielle](https://docs.docker.com/compose/compose-file/compose-file-v3/) pour en apprendre plus.

Notez également que l’usage de la directive buildn’est pas adéquate pour Docker Swarm, puisqu’elle cosntruit l’image en local. Dans un swarm, il faut disposer d’images pré-construites et placées sur un repository tel que Docker Hub.

Afin de pouvoir lancer l’application depuis Docker Swarm, il faut la rendre disponible sur votre Docker Hub. Lancez le build des images manuellement, et pushez-les sur votre compte Docker Hub après vous y être connecté avec docker login. Vous pouvez adapter et utiliser le script build_push.shsi vous le souhaitez. Une manière simple de l’adapter est d’utiliser sedpour remplacer le username DockerHub par le vôtre : sed -i 's/xdubruille/<votre-username-docker-hub>/g' build_push.sh
Modifiez le fichier Docker Compose pour qu’il utilise les images stockées sur Docker Hub plutôt que de faire un build. Ensuite, lancez l’application sur votre Swarm avec cette commande : docker stack deploy -c docker-compose.yml <votre_stack>





**On clone le depôt du prof**

     git clone https://github.com/xavier-dubruille/woodytoys
     cd woodytoys
     sed -i 's/xdubruille/timo62559/g' build_push.sh

**Construction de l'image**

Rendre le script exécutable
     chmod +x build_push.sh

Se connecter à Docker Hub 
      docker login -u timo62559

Lancer la construction et l'envoi 
      ./build_push.sh


**Modification de nano docker-compose.yml**

     nano docker-compose.yml


      version: "3.9"

      services:
        db:
          image: timo62559/woody_database:latest
          environment:
            - MYSQL_DATABASE=woody
            - MYSQL_ROOT_PASSWORD=pass
          deploy:
            replicas: 1

        api:
          image: timo62559/woody_api:latest
          deploy:
            replicas: 2

        front:
          image: timo62559/woody_front:latest
          deploy:
            replicas: 2

        reverse:
          image: timo62559/woody_rp:latest
          ports:
            - "80:8080"
          deploy:
            replicas: 1


**On déploi le stack**

    docker stack deploy -c docker-compose.yml woodystack

**Test avec docker service ps**

     docker service ps

<img width="1367" height="173" alt="image" src="https://github.com/user-attachments/assets/c92b2df8-1a50-44b6-bbeb-6ebe3ee42a61" />











## **3. Analyse de la robustesse**

Votre application a été déployée sur votre Swarm. Vous pouvez à présent y accéder depuis n’importe quel VPS, même si le Reverse Proxy ne tourne pas sur ce noeud : vérifiez-le !

En pratique, Docker Swarm utilise un Load Balancer interne qui permet aux requêtes d’accéder à l’application depuis n’importe quel point d’entrée. Cela fournit un mécanisme de résilience efficace : si l’un des noeuds du swarm vient à disparaitre, les deux autres prendront le relais.

Grâce à cela, on peut définir n’importe quel noeud comme étant le point d’entrée du service, qu’il le fasse tourner ou non. Oui, mais … que se passera-t’il si ce point d’entrée est justement celui qui n’est plus accessible (ou trop surchargé pour répondre) ?

Tout d’abord, dans un cas réel, on s’arrangerait pour que le “point d’entrée” soit le plus fiable possible, notamment en configurant ce node pour qu’aucune tâche ne lui soit attribuée. C’est d’ailleurs la configuration préconisée par Docker pour tout les nodes “manager”, afin qu’ils ne soient pas surchargés et qu’ils puissent remplir leur rôles de gestionnaire du Swarm.

Mentionnons qu’il existe d’autres méthodes, dont par exemple le [DNS round-robin](https://fr.wikipedia.org/wiki/DNS_round-robin). Cette technique consiste simplement à avoir plusieurs RR de type A pour votre FQDN, chacune avec une IP différente. Par exemple, pour le service NTP fr.pool.ntp.org, trois IPs sont fournies par le DNS, dans un ordre différent à chaque fois. Le client choisira en général la première IP. Cette technique permet de faire un équilibrage de charge simple.


<img width="952" height="139" alt="image" src="https://github.com/user-attachments/assets/df9e99a3-a4c5-4668-ab46-f4d496b8a3f8" />


En cas de panne sur une des trois machines, seuls les utilisateurs utilisant l’IP correspondante sont impactés par la panne. Dans ce cas, le navigateur peut (selon sa version) utiliser un mécanisme de fallback et tester la seconde adresse IP reçue. Néanmoins, cette technique, si elle a le mérite d’être simple, est loin d’être la meilleure en terme de temps de basculement, et souffre de la présence éventuelle de caches.

Mettez en place un round-robin sur votre DNS.

**Récapitulatif**

Grâce à Docker Swarm et au Round Robin, l’application est résistante aux pannes suivantes :

Panne d’un des services : Si un container plante, Docker Swarm en relance immédiatement un second. De plus, si le nombre de réplicas est supérieur à 1, l’autre réplica est disponible pour prendre le relai pendant que Docker relance celui qui a planté.
Panne d’un des noeuds : Là aussi, Docker Swarm va automatiquement redémarrer un nouveau container sur un autre noeud.
Panne du point d’entrée : Si le service est disponible sur base d’un FQDN (ce qui est généralement le cas) et que le nom DNS est associé à une seule IP d’entrée, la panne du noeud correspondant rend l’application indisponible, même si elle reste parfaitement fonctionnelle et accessible via les autres noeuds. Un Round Robin DNS peut réduire la probabilité d’indisponibilité, mais ne garantit pas son absence.







**On entre ds le fchier de zone du DNS**

     cd ~/tps-admin-ii-2026-2tl2-4/dns/zones/db
Ajouter ca 
      www  IN  A     91.134.138.162    ; IP Manager 1
      www  IN  A     91.134.137.17     ; IP Manager 2


**Ajout de l'ip manager2**

91.134.137.17

     docker ps | grep dns
     docker restart bind9

**Test si on a plusieirs serveur**

     host www.l2-4.ephec-ti.be

<img width="981" height="64" alt="image" src="https://github.com/user-attachments/assets/1bcffbf4-a717-4035-830a-3d420677f2e5" />












## **4. Analyse et ajustement des performances**

Si vous avez un peu observé le comportement de cette application, vous vous êtes probablement rendu compte que les performances n’étaient pas extraordinaires. De plus, cette application n’est pas particulièrement robuste : chaque container n’existe qu’en un seul exemplaire.

Votre objectif est à présent d’améliorer à la fois la robustesse et la performance de cette application. Commençons par identifier les points qui posent problème.

Ceux d’entre vous qui ont parcouru le code applicatif auront sans doute noté que les ralentissements applicatifs sont artificiels : par exemple, le serveur Flask (s’occupant de l’API) est limité à une seule connexion simultanée. De même, le front est ‘throtlé’ et la base de données est aussi limitée à une seule connexion. Gardons ici en tête que nous jouons le rôle de l’équipe “infra”, et que nous n’avons pas la main sur le code (qui, en situation normale, n’aurait pas de tels défauts). Voyons donc ce qu’il est possible de faire en changeant l’architecture applicative et non son code.






     

## **4.1. Campagne de mesures**

Pour rappel, le schéma ci-dessous illustre l’architecture de l’application WoodyToys. Chacun des quatre services est potentiellement source de ralentissement :

Le Reverse Proxy reçoit toutes les requêtes et doit les rediriger. Il devrait normalement être en mesure de traiter un grand nombre de requêtes en parallèle !
Le Front-End fournit les fichiers statiques, potentiellement volumineux.

Le Back-End Flask doit répondre aux requêtes API en provenance du code Front-End, et interroger la base de données si besoin.

Et la base de données peut avoir à gérer des requêtes SQL potentiellement coûteuses.


<img width="888" height="463" alt="image" src="https://github.com/user-attachments/assets/cf8eadd8-57ea-403e-b897-8df3a5bdaca7" />


Voici les différentes opérations réalisées par cette application. Vous pouvez les retrouver en détails en observant le fichier index.html principal sur le frontend, ainsi que le code de l’API (fichiers main.py et woody.py).

Chargement initial de la page : Code HTML, JS, CSS + images
“Short Computation” (route /api/misc/time au niveau de l’API) : se contente de renvoyer l’heure.
“Heavy Computation” (route /api/misc/heavyau niveau de l’API) : Effectue une opération lente sur base d’un paramètre, puis combine le résultat avec l’heure.
“Add Product” (route /api/products/) : Ajoute une entrée dans la DB.
“Get Last Product” (route /api/products/last) : Récupère le dernier produit en DB. Cette requête SQL est particulièrement lente !
“Order Product” (route /api/orders/do) : Cette requête est longue à cause du traitement du paiement. Il est dommage que le client doive attendre aussi longtemps avant d’avoir la confirmation de sa commande…
“Check Order ID” (route /api/orders) : Semble fonctionner de manière satisfaisante.
Comme vous ne l’ignorez certainement pas, pour réaliser une campagne de mesures pertinentes, il est important de réaliser plusieurs fois les mesures. Cela permet d’évaluer non seulement les métriques elles-mêmes, mais également leur variabilité : quel est l’écart entre deux mesures? Toutes les mesures sont-elles proches, ou bien voit-on parfois une différence importante selon le contexte (ex : premier chargement de la page) ?

**Plusieurs dimensions sont à considérer ici :**

les requêtes elles-mêmes, indépendamment de la charge existante
la capacité du service à traiter un grand nombre de requêtes simultanées (et ce, au niveau chaque serveur du service)
la cause de chaque ralentissement identifié : s’agit-il d’un problème de bande passante, de délai, de calcul ou autre chose?
Voici une proposition d’outils/procédures pour mesurer tout cela :

Evaluation du chargement initial de la page depuis le navigateur
Dans votre navigateur, commencez par vider les caches.
Utilisez les DevTools pour mesurer le temps de chargement total de la page, à plusieurs reprises.
Identifiez les ressources (URL), leur ordre et temps de chargement. Lesquelles posent problème?
Mesure des requêtes isolées : pour chaque ressource (HTML, image ou API), on peut mesurer son temps en ligne de commande, par exemple via l’outil Curl. 

Voici deux exemples de script que vous pouvez adapter à votre situation (hostname, port, endpoint API, …). Le premier fait une requête de type GET, le second une requête de type POST. Dans ce cadre, chaque mesure est faite de manière individuelle, l’une après l’autre.

     for i in {1..10}; do 
      curl -X GET -H "Content-Type: application/json" -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://<hostname>:<port>/api/misc/heavy?name=tests 
     done

     for i in {1..10}; do
       curl -X POST -H "Content-Type: application/json" -d '{"clé":"valeur"}' -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://<Hostname>:     <port>/api/misc/heavy
     done

Mesure de la résistance à la charge : N’hésitez pas combiner plusieurs requêtes (identiques ou non) pour voir comment se comportent différentes requêtes consécutives, ou à faire plusieurs requêtes en même temps. Par exemple, pour tester comment se comportent une série de 10 requêtes simultanées, on peut simplement lancer les requêtes en arrière-plan de manière asynchrone avec l’ajout du ‘&’ :

     for i in {1..10}; do
       curl -X POST -H "Content-Type: application/json" -d '{"clé":"valeur"}' -o /dev/null -s -w "Temps $i: %{time_total}s\n" http://<Hostname>:<port>/api/misc/heavy &
     done

Documentez dans votre Wiki votre campagne de mesure, avec ses résultats et vos conclusions : vous devrez la reproduire à plusieurs reprises tout au long du TP.




**Mesure du temps de réponsse sur un navigateur (chrome) avec l'option inspect**

Le temps de charge est de 22 ms pour la page html

<img width="687" height="432" alt="image" src="https://github.com/user-attachments/assets/0b24f1aa-5d05-4476-9036-e42f0927c8be" />


**On effectu le test de rapidité égalment depuis le terminal**

      for i in {1..10}; do
        curl -X GET -o /dev/null -s -w "Requête $i : %{time_total}s\n" "http://www.l2-4.ephec-ti.be/api/misc/heavy?name=tests" &
      done

<img width="1122" height="553" alt="image" src="https://github.com/user-attachments/assets/b7411831-e14c-4bf0-8d55-d3a4129bb8ef" />


**Traitement Séquentiel :** 

Les résultats montrent que les requêtes sont traitées par groupes (paliers de 5s cf capture)

Cela prouve que le serveur Flask est limité dans sa capacité à gérer des connexions simultanées












## **4.2. Augmentation du nombre de containers**

Puisque certains calculs prennent du temps, peut-être serait-il possible d’éviter à un utilisateur d’attendre que le serveur ait fini de s’occuper de la requête précédente avant de recevoir une réponse. Une manière simple de faire cela consiste simplement à augmenter le nombre de serveurs.



**Augmentez le nombre de ‘replicas’ pour les services qui vous semblent pertinents. (rappelez-vous que vous ne devez pas arrêter le service concerné pour cela).**
**Relancez une série de mesures.**

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services
     ls
     nano docker-compose.yml

**Pour api et front on chage le replica de 2 par 3 puis ctrl x**

docker stack deploy -c docker-compose.yml woodystack


**Teste de validation**

     for i in {1..10}; do
       curl -X GET -o /dev/null -s -w "Requête $i : %{time_total}s\n" "http://www.l2-4.ephec-ti.be/api/misc/heavy?name=tests" &
     done

**Resulat**

On constate qu'avec ces modif les requête sont plus rapide, ont gagne environ 5s avec 3 replicas

<img width="1075" height="221" alt="image" src="https://github.com/user-attachments/assets/70b1148a-6db1-4048-8f2c-9ab54fd990f1" />



**Est-ce que l’augmentation du nombre de replicas résout certains problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification. Pour chacune des limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité).**



L'augmentation du nombre de replicas résout le problème de la concurrence (capacité à traiter plusieurs clients en même temps).

Avec 2 replicas initial: Les requêtes étaient traitées par paires (2 par 2). Pour 10 requêtes, le temps total d'attente montait jusqu'à 25 secondes.

Avec 3 replicas : Les requêtes sont traitées par groupes de 3. Comme on peut le voir dans mes mesures, 3 requêtes finissent à 5s, 3 autres à 10s, etc. Le temps total pour 10 requêtes est descendu à 20 secondes.


Le "Scaling Horizontal" (ajouter des containers) permet de vider la file d'attente plus vite. C'est efficace pour gérer un pic d'utilisateurs.

Cependant, cela ne rend pas l'application plus rapide. Chaque calcul lourd prend toujours 5 secondes car le code est bridé. 

Le goulot d'étranglement DB si on passait à 10 ou 20 replicas pour l'API, la Base de Données deviendrait le nouveau point de blocage, car elle ne pourrait pas répondre assez vite à toutes les instances de l'API en même temps.



**Est-ce qu’il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: healthchecks(pour l’api) et placement constraint (pour la base de données))**


Il y a 2 choses que nous pouvons mettrre en places : 

**Healthchecks (API)** permet à Swarm de vérifier l'état de santé réel de l'application à l'intérieur du container. Si un container Flask sature ou plante, Swarm arrête immédiatement de lui envoyer du trafic et le redémarre. 

**Placement Constraints (Base de Données)** permet de forcer le service de base de données à s'exécuter sur un nœud spécifique. Les bases de données sont "Stateful". En forçant le placement sur le nœud qui possède les volumes de données, on évite les lenteurs.











## **4.3. Mise en place d’une cache**

Une autre solution possible pour améliorer les performance est la mise en cache des informations, pour éviter de devoir recalculer plusieurs fois la même chose.

Plusieurs types de stratégies existent pour la mise en cache. Ici, nous allons utiliser la stratégie cache aside pour insérer une cache afin de réduire la charge sur la base de données. Cette stratégie consiste à laisser l’application vérifier si la donnée est en cache, et si ce n’est pas le cas, à s’occuper de la mise à jour de cette dernière.

**Dans les fonctionnalités de notre application, lesquelles pourrions-nous améliorer grâce à un mécanisme de cache ?**

Dans le cadre de ce TP, il vous est proposé d’utiliser Redis. Redis est une base de données NoSQL clé-valeur en mémoire (elle fonctionne en RAM par défaut), adéquate pour assurer le rôle de cache de calculs ou de résultats de requêtes SQL coûteux.

Par exemple, Redis permet d’enregistrer une valeur avec un temps d’expiration, ce qui nous sera très utile pour configurer notre cache.

<img width="929" height="502" alt="image" src="https://github.com/user-attachments/assets/be5bf70e-2fee-4b14-a77c-12fcd3b06cb9" />


**Voici un exemple de code Python permettant d’interagir avec Redis. Ce code pourra être exploité par notre API.**


     import redis

     redis_db = redis.Redis(host='redis', port=6379, db=0)

     # Interroge la cache Redis pour voir s'il existe une clé correspondant à la variable name
     response = redis_db.get(name)
     if response is None : # La cache ne contient rien
     	response = heavy_computation(name) # Calcul de la réponse
     	redis_db.setex(name, 60, response) # Mise en cache de la réponse pour 60 seconde


Rajoutez un service Redis dans votre docker-compose.yml.
Adaptez le code du backend Flask (fichier main.py) sur base de l’extrait donné ci-dessus pour que la cache soit utilisée pour un premier endpoint.
Relancez une campagne de mesures pour évaluer s’il y a un gain en performance.
Recommencez éventuelleement pour d’autres endpoints.




**Ajout du service Redis**

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services
     nano docker-compose.yml

**Ajout de ces ligne à la fin du docker compose**

     redis:
         image: redis:alpine
         deploy:
           replicas: 1
           placement:
             constraints: [node.role == manager]

**On met a jour**

     docker stack deploy -c docker-compose.yml woodystack
     docker service ls

<img width="1401" height="333" alt="image" src="https://github.com/user-attachments/assets/c8a679ef-052f-4961-945d-fe6b0e2e9e77" />

**Modification du fichier main dans l'API**

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/api

     nano main.py

_J'ajoute ces deux lignes en haut du fichier_

     import redis
     redis_db = redis.Redis(host='redis', port=6379, db=0, decode_responses=True)

**On chnage cette focntion par ca**

@app.route('/api/misc/heavy', methods=['GET'])
     def get_heavy():
         name = request.args.get('name')
    
         # 1. On regarde si le résultat pour ce "name" est déjà dans Redis
         cached_result = redis_db.get(name)
    
         if cached_result is not None:
             # Si oui, on renvoie le résultat stocké immédiatement !
             return f'{datetime.now()} (CACHED): {cached_result}'
    
         # 2. Si non, on fait le calcul lent (5 secondes)
         r = woody.make_some_heavy_computation(name)
    
         # 3. On enregistre le résultat dans Redis pour 60 secondes
         redis_db.setex(name, 60, r)
    
         return f'{datetime.now()}: {r}'


**On reexecute**

     docker service update --force woodystack_api

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services
     ./build_push.sh
     docker service update --image timo62559/woody_api:latest --force woodystack_api

**Sur ce site on teste**

http://www.l2-4.ephec-ti.be/api/misc/heavy?name=tests

<img width="995" height="140" alt="image" src="https://github.com/user-attachments/assets/2f125c3c-8178-42a7-a886-8630c8da7b4f" />

La 1er fois le site mais 5s a chargé puis aprés 
<img width="679" height="348" alt="image" src="https://github.com/user-attachments/assets/252ff192-07d5-42b0-8a08-8facd86256ef" />

Si on refresh il en met 34ms

<img width="680" height="338" alt="image" src="https://github.com/user-attachments/assets/5a214170-87d4-48db-8457-d29a02e424eb" />



**Test depuis le terminal**

     for i in {1..10}; do
       curl -X GET -o /dev/null -s -w "Requête $i : %{time_total}s\n" "http://www.l2-4.ephec-ti.be/api/misc/heavy?name=tests" &
     done





**Est-ce que cette cache améliore les performances ? De combien ? Pour toutes les requêtes?**

Oui cette cache améliore les performances. En utilisant la stratégie Cache Aside, l'application ne recalcule plus les données déjà demandées. 

Le gain est spectaculaire : 
Sans cache : ~5 000 ms 

Avec cache : ~34 ms.

Donc, le temps de réponse est divisé par environ 150

3. Pour toutes les requêtes ?
Non, le cache n'améliore que les requêtes identiques

La toute première requête (Cache Miss) reste lente (5s) car il faut générer la donnée.




**Dans les fonctionnalités de notre application, lesquelles pourrions-nous améliorer grâce à un mécanisme de cache ?**


Les détails d'un produit spécifique 

Les sessions utilisateurs 



**Bonnus**

http://91.134.138.162/

<img width="1074" height="777" alt="image" src="https://github.com/user-attachments/assets/a08aee84-4e4e-4e35-83e2-3ef91878c1f7" />

http://91.134.137.17:81/

<img width="1118" height="774" alt="image" src="https://github.com/user-attachments/assets/caf2f881-6479-4ecc-921c-a700bb3052e2" />


















## **Recap :**

**Le but de l'exercice**

**L'objectif est de rendre un site avec redondance. **

Zéro coupure                Puissance                         Vitesse 

**Sur TOUS les VPS (Reset)**

     docker swarm leave --force
     docker system prune -f

**Sur le Manager 1 (Initialisation)**

     docker swarm init --advertise-addr <IP_MANAGER_1>
     docker swarm join-token manager
     (Copié la commande qui s'affiche pour les autres VPS)

**Sur les VPS 2 et 3 (Jonction)**

     # Colle ici la commande générée au-dessus
     docker swarm join --token SWMTKN-1-... <IP_MANAGER_1>:2377

**Déploiement et Optimisation (Manager 1)**

Lancer l'application
     docker stack deploy -c docker-compose.yml woodystack

**Booster les performances (Scaling)**

      docker service scale woodystack_api=3 woodystack_front=3

**Forcer la mise à jour (après modif)**

     docker service update --image <ton_pseudo>/woody_api:latest --force woodystack_api

**Vérifier que tout tourne**

     docker service ls
     docker node ls

**Tests de rapidité 10 requête en mem temps (Terminal)**

     for i in {1..10}; do curl -s -o /dev/null -w "Temps: %{time_total}s\n" "http://www.l2-4.ephec-ti.be/api/misc/heavy?name=test" & done





