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


