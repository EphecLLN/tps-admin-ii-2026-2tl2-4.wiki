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

















