# **TP7 : Sécurisation du service mail**

**Introduction**

Après le service web, nous allons nous attaquer à la sécurisation du service mail. Nous ne nous attarderons pas sur la configuration, mais creuserons plus en détails les mécanismes permettant la sécurisation du mail.




## **1. Mise en place du service mail**

Nous travaillerons sur base de l’image Docker docker-mail-server, disponible sur le [Docker Hub](https://hub.docker.com/r/mailserver/docker-mailserver#!). Sa documentation est très compète, et accessible [ici](https://docker-mailserver.github.io/docker-mailserver/latest/). En cas de souci, n’hésitez pas à consulter la page d’[aide au troubleshooting](https://docker-mailserver.github.io/docker-mailserver/latest/config/debugging/).

## **1.1. Configuration au niveau du DNS**

Les [étapes préliminaires](https://docker-mailserver.github.io/docker-mailserver/latest/usage/#preliminary-steps) demandées dans la doc nécessitent des modifications au niveau de votre zone DNS :

Définir un Resource Record de type MX pour indiquer le nom de votre serveur de mail
S’assurer de la présence d’un record A pour la machine tenant le rôle de serveur mail
Configurer le Resource Record PTR du VPS avec le nom du serveur MX dans le domaine (typiquement, mail.lx-y.ephec-ti.be. Dans notre cas, le PTR se configure au niveau du fournisseur du VPS (qui possède les IPs). Actuellement, ce PTR pointe vers des noms de type vps-<idd>.vps.ovh.net. Pour réaliser cette étape et changer ce nom, contactez M. Van den Schrieck par mail en lui donnait le nom souhaité pour votre MX, son IP et son nom DNS actuel (vps-<idd>.vps.ovh.net).


