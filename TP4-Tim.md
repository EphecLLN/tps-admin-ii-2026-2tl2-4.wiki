# **TP4 : Mise en place et sécurisation du DNS public**

## **Introduction**

A présent que vous disposez de ressources matérielles permettant l’hébergement de services publics, nous allons pouvoir commencer la mise en place de ces derniers au bénéfice de l’entreprise fictive WoodyToys. Nous allons démarrer par un service essentiel : un serveur de nom pour la zone DNS publique de l’entreprise. En effet, c’est grâce à lui que les autres services pourront être rendus disponibles aux utilisateurs. Nous verrons également comment le sécuriser, et mettrons notamment en place le DNSSEC pour authentifier les ressources records

A la fin de ce TP, vous devez être capable de :

Définir un fichier de zone pour les services publics de l’entreprise WoodyToys
Configurer un serveur de nom qui fera autorité sur cette zone
Sécuriser la zone en mettant en place le DNSSEC.

