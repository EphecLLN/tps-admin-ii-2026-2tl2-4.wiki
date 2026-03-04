# **TP4 : Mise en place et sécurisation du DNS public**

## **Introduction**

A présent que vous disposez de ressources matérielles permettant l’hébergement de services publics, nous allons pouvoir commencer la mise en place de ces derniers au bénéfice de l’entreprise fictive WoodyToys. Nous allons démarrer par un service essentiel : un serveur de nom pour la zone DNS publique de l’entreprise. En effet, c’est grâce à lui que les autres services pourront être rendus disponibles aux utilisateurs. Nous verrons également comment le sécuriser, et mettrons notamment en place le DNSSEC pour authentifier les ressources records

A la fin de ce TP, vous devez être capable de :

Définir un fichier de zone pour les services publics de l’entreprise WoodyToys
Configurer un serveur de nom qui fera autorité sur cette zone
Sécuriser la zone en mettant en place le DNSSEC.



## **1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS**

**1.1. Préparation**

Pour commencer, définissez ensemble votre cadre de travail sur vos VPS :

**Quelle sera votre hiérarchie de répertoires?**

Nous vous conseillons de vous définir un utilisateur unix non privilégié avec lequel tout le groupe pourra travailler (vous pouvez l’associer à plusieurs clés publiques pour l’accès). Pour vous faciliter la vie et éviter de taper un mot de passe root à chaque commande docker, ajoutez cet utilisateur au groupe docker.


**Creation de l'utilisateur user**

     sudo adduser user

     sudo usermod -aG docker user

     su - user

     mkdir -p ~/dns/conf ~/dns/zones

**Voir les utilisateurs**

<img width="330" height="41" alt="image" src="https://github.com/user-attachments/assets/246e882d-8703-4308-84a7-c9c251b47e0b" />

**Voir les fichiers crée**

<img width="379" height="105" alt="image" src="https://github.com/user-attachments/assets/816fd862-0366-45d8-97fb-0bd61c019df8" />

