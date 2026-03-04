Arboressence des fochiers
<img width="715" height="194" alt="image" src="https://github.com/user-attachments/assets/8821e763-2135-4791-8019-342a2b153b14" />

commande pour cloner git commit tt le monde
ssh-keygen
cat /home/debian/.ssh/id_rsa.pub
-> on copie et colle dans git ds setting
git clone git@github.com:EphecLLN/tps-admin-ii-2026-2tl2-4.git

On travaille toujours avec user pour moi dans le vps tps-admin-ii-2026-2tl2-4

Mise en place du vps sur le PC DES AUTRES PB 

user@vps-fae4cc15:~/tps-admin-ii-2026-2tl2-4$

Changer utilisateur su - user












# **TP4 : Mise en place et sécurisation du DNS public**

## **Introduction**

A présent que vous disposez de ressources matérielles permettant l’hébergement de services publics, nous allons pouvoir commencer la mise en place de ces derniers au bénéfice de l’entreprise fictive WoodyToys. Nous allons démarrer par un service essentiel : un serveur de nom pour la zone DNS publique de l’entreprise. En effet, c’est grâce à lui que les autres services pourront être rendus disponibles aux utilisateurs. Nous verrons également comment le sécuriser, et mettrons notamment en place le DNSSEC pour authentifier les ressources records


## **1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS**

**1.1. Préparation**

Pour commencer, définissez ensemble votre cadre de travail sur vos VPS :

**Quelle sera votre hiérarchie de répertoires?**

Nous vous conseillons de vous définir un utilisateur unix non privilégié avec lequel tout le groupe pourra travailler (vous pouvez l’associer à plusieurs clés publiques pour l’accès). Pour vous faciliter la vie et éviter de taper un mot de passe root à chaque commande docker, ajoutez cet utilisateur au groupe docker.


**Creation de l'utilisateur user et des fichiers**

     sudo adduser user

     sudo usermod -aG docker user

     su - user

     mkdir -p ~/dns/conf ~/dns/zones

**Voir les utilisateurs**

<img width="330" height="41" alt="image" src="https://github.com/user-attachments/assets/246e882d-8703-4308-84a7-c9c251b47e0b" />

**Voir les fichiers crée**

<img width="379" height="105" alt="image" src="https://github.com/user-attachments/assets/816fd862-0366-45d8-97fb-0bd61c019df8" />


**Quelle structure allez-vous donner au repository et au wiki ?**

Dans ce dossier tps-admin-ii-2026-2tl2-4, avec le compte user, je crée un dossier dns avec dedans un dossier conf et zones

     mkdir -p dns/conf dns/zones


## **Méthode de configuration**

**Quelle procédure de gestion des configurations votre groupe a-t’il choisi ?**


J'ai choisit d'utiliser pour la mise en place, des Bind Mount car cette méthode permet aprés un redémarage du conteneur de voir les modofications sur le VPS

Pour la mise en production nous allons utiliser un Dockerfile

Pour la maintenance nous allons utilisez un Bind Mount


## **Nom de domaine**

Pour pouvoir disposer d’un DNS public, il faut avant tout disposer d’un nom de domaine. Nous utiliserons comme domaine parent le domaine ephec-ti.be, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : [l|m][1|2]-[#groupe].ephec-ti.be. Par exemple, le groupe 2TL1-1 disposera du nom de domaine l1-1.ephec-ti.be.


     touch dns/conf/named.conf

     touch dns/zones/db.l2-4.ephec-ti.be

Puis on commit :

     git add .

     git commit -m "Creation de fichers"

     git push

     git pull


## **1.2. Mise en place du serveur autoritaire**

## **1.2.1 Premier test du container**

Voici la commande Docker à utiliser pour démarrer un container Bind destiné à devenir serveur autoritaire.

     docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        internetsystemsconsortium/bind9:9.18

**Cette commande va mapper les ports DNS du container sur les ports 53 du VPS.**

**Testez-le depuis votre VPS :**

Ca ne marche pas, il faut ajouter cette commande

      sudo apt update && sudo apt install dnsutils -y

On teste avec :

      dig @localhost www.google.com

<img width="836" height="433" alt="image" src="https://github.com/user-attachments/assets/65ac5d3e-3400-4267-bbb1-80b9d9250593" />


**Qu’observez-vous comme comportement pré-défini dans ce serveur Bind? Indiquez vos observations et vos conclusions.**

J'observe que le statut est serfail et answer et vide. Dons le serveur est installé mais sécurisé part défaut. Le serveur est bien joignable par le port 53 mais n'a aucune donnée.








## **1.2.2. Configuration du mode autoritaire**

La résolution de noms n’est pas le mode souhaité pour notre container, puisque nous voulons un serveur de noms pour notre zone. Notre serveur DNS doit plutôt être configuré avec les fonctionnalités suivantes :

Interdiction de la récursion et de la mise en cache
Requêtes acceptées depuis tout l’Internet (nous souhaitons définir une zone publique)
Définition du serveur en tant que maître de la zone, en lui indiquant le fichier de zone à utiliser.
Nous n’avons actuellement qu’un seul serveur autoritaire (serveur primaire). Il faut donc désactiver le transfert de zone puisqu’il n’y a pas de serveur secondaire.
Voici un exemple de fichier named.confqui remplit ce cahier des charges :

options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "<your-zone>.ephec-ti.be." {
  type master;
  file "/etc/bind/<yourzone>.zone";
  allow-transfer {
    none;
  };
};

**Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre?**

Nous pouvons bloqué les recgerhces sur internet avec le phénoméne de récursion : recursion no

Accepter les qyestions : allow-querry

Le serveur est le chef de la zone : type master

**Pourquoi interdit-on la récursion ?**

On l'interdit pour la sécurité pour pas que le serveur cerhce des sites qui pourrait attaquer le réseau.

**Devez-vous configurer une zone inverse pour votre sous-domaine ? Pourquoi ?**

Nous ne devons pas configurer une zone inverse car l'IP appartient à OVH, donc c'est eux qui gére.

**Fichier du VPS : dans dns/conf/named.conf**

options {
  directory "/var/cache/bind";
  // version statement for security to avoid hacking known weaknesses
  // if the real version number is revealed
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l2-4.ephec-ti.be" {
  type master;
  file "/etc/bind/db.l2-4.ephec-ti.be";
  allow-transfer {
    none;
  };
};


**Pour tester :**

dig @localhost www.12-4.ephec-ti.be

<img width="1172" height="491" alt="image" src="https://github.com/user-attachments/assets/bc73bce6-b89a-4727-ad32-18a639ea9a27" />

**Ensuoite dans le fichier dans /zones/db.12-4.ephec-ti.be ont met l'IP :**

Voici le code :

<img width="592" height="263" alt="image" src="https://github.com/user-attachments/assets/161e4442-10f6-4980-a291-d3231ab31bc5" />


On supprimee l'ancien container :

docker rm -f dns :

     docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        --mount type=bind,source=<host directory>/named.conf,target=/etc/bind/named.conf \
        --mount type=bind,source=<hostdirectory>/<zonefile>.zone,target=/etc/bind/<zonefile>.zone \
        internetsystemsconsortium/bind9:9.18

**Validation**
**Pour vérifier si votre container fonctionne, testez-le avec dig :**

      dig @localhost www.12-4.ephec-ti.be

<img width="885" height="521" alt="image" src="https://github.com/user-attachments/assets/7c364525-de35-478b-a3f0-704915a10943" />








## **1.2.3. Construction d’une image pour votre serveur autoritaire**

Une fois que votre serveur autoritaire a l’air de fonctionner comme attendu, vous pouvez “figer” la configuration dans une image dédiée.

Voici une proposition de Dockerfile qui peut réaliser cela. Notez qu’on a écrasé la commande CMD disponible dans l’[image de départ](https://hub.docker.com/layers/internetsystemsconsortium/bind9/9.18/images/sha256-c08a28db9ce5302157bf76e14e5bb0f696bc6b092cba3eaacdb220dec128b00b?context=explore) en changeant le -fen -g, afin de rediriger les logs sur stderr et ainsi permettre à Docker de collecter les logs.

FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD <your-zone>.zone /etc/bind/<your-zone>.zone
RUN chown -R bind:bind /etc/bind/

CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]

Créez votre Dockerfile
Testez-le pour en valider le bon fonctionnement.


**Dans le dossier dns je crée le Dockedrfile **

     nano Dockerfile

<img width="698" height="217" alt="image" src="https://github.com/user-attachments/assets/c5d1f033-2472-4fba-977c-33a67a0d3951" />


**Construction de l'image**

     docker build -t dns-l2-4 .

<img width="938" height="342" alt="image" src="https://github.com/user-attachments/assets/74afb12b-ed7d-4688-bf1c-1ffdc741dc8b" />

**On supprime l'ancien conteneur**

      docker rm -f dns 

**On lance le conteneur**

      docker run -d --name=dns -p 53:53/udp -p 53:53/tcp dns-l2-4

      dig @localhost www.l2-4.ephec-ti.be

<img width="981" height="486" alt="image" src="https://github.com/user-attachments/assets/b03be622-7e4f-48ea-9dbc-92c71ae435d3" />


