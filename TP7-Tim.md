## **TP7 : Sécurisation du service mail**



**Introduction**

Après le service web, nous allons nous attaquer à la sécurisation du service mail. Nous ne nous attarderons pas sur la configuration, mais creuserons plus en détails les mécanismes permettant la sécurisation du mail.


## **1. Mise en place du service mail**

Nous travaillerons sur base de l’image Docker docker-mail-server, disponible sur le [Docker Hub](https://hub.docker.com/r/mailserver/docker-mailserver#!). Sa documentation est très compète, et accessible [ici](https://docker-mailserver.github.io/docker-mailserver/latest/). En cas de souci, n’hésitez pas à consulter la page d’[aide au troubleshooting](https://docker-mailserver.github.io/docker-mailserver/latest/config/debugging/).

## **1.1. Configuration au niveau du DNS**

Les [étapes préliminaires](https://docker-mailserver.github.io/docker-mailserver/latest/usage/#preliminary-steps) demandées dans la doc nécessitent des modifications au niveau de votre zone DNS :

Définir un Resource Record de type MX pour indiquer le nom de votre serveur de mail
S’assurer de la présence d’un record A pour la machine tenant le rôle de serveur mail
Configurer le Resource Record PTR du VPS avec le nom du serveur MX dans le domaine (typiquement, mail.lx-y.ephec-ti.be. Dans notre cas, le PTR se configure au niveau du fournisseur du VPS (qui possède les IPs). Actuellement, ce PTR pointe vers des noms de type vps-<idd>.vps.ovh.net. Pour réaliser cette étape et changer ce nom, contactez M. Van den Schrieck par mail en lui donnait le nom souhaité pour votre MX, son IP et son nom DNS actuel (vps-<idd>.vps.ovh.net).



     mkdir mail-server 
     cd mail-server

     nano docker-compose.yml

     services:
       mailserver:
         image: ghcr.io/docker-mailserver/docker-mailserver:latest
         container_name: mailserver
    # Le nom d'hôte doit correspondre à ton record A et MX
    hostname: mail
    domainname: l2-4.ephec-ti.be 
    ports:
      - "25:25"    # SMTP
      - "143:143"  # IMAP (non chiffré/STARTTLS)
      - "587:587"  # Submission (SMTP chiffré)
      - "993:993"  # IMAPS (IMAP chiffré)
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
    environment:
      - ENABLE_SPAMASSASSIN=1
      - ENABLE_CLAMAV=0
      - ENABLE_FAIL2BAN=1
      - DMS_DEBUG=0
    restart: always


     export DOCKER_API_VERSION=1.41

     docker compose up -d

     docker exec -it mailserver setup email add admin@l2-4.ephec-ti.be "Timo2006"




**Verifier les port mail ouvert**

     ss -tuln | grep -E '25|143|587|993'

<img width="1256" height="212" alt="image" src="https://github.com/user-attachments/assets/da6b6178-0639-4b83-b542-2a524e1f9403" />


**Générer les clés de signature DKIM pour ton domaine**

     docker exec -it mailserver setup config dkim domain 'l2-4.ephec-ti.be'

**Afficher la clé publique que tu dois copier dans ton DNS**

     cat docker-data/dms/config/opendkim/keys/l2-4.ephec-ti.be/mail.txt

<img width="1440" height="309" alt="image" src="https://github.com/user-attachments/assets/ccbb765c-3998-4883-b8f5-e80cee28820e" />


     dig @localhost mail._domainkey.l2-4.ephec-ti.be TXT pb

<img width="1452" height="575" alt="image" src="https://github.com/user-attachments/assets/fee9923e-6f87-4cc6-ba91-5fec865d02df" />



**Dans le server dns ajouter ca a la fin du fichier dans le dossier dns zones PUIS DB**

     $TTL 86400
     @   IN  SOA ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
                 2026032507 ; Serial (on l'incrémente encore)
                 3600       ; Refresh
                 1800       ; Retry
                 604800     ; Expire
                 86400 )    ; Minimum TTL

     @   IN  NS  ns.l2-4.ephec-ti.be.

     @   IN  A   91.134.138.162
     ns  IN  A   91.134.138.162
     www IN  A   91.134.138.162
     blog IN CNAME www
     mail IN  A   91.134.138.162

     @    IN  MX  10 mail.l2-4.ephec-ti.be.

     @    IN  TXT "v=spf1 mx -all"

     mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa;      p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArSRVrcohRpKTCOjOzZ/eu/+9A3/t9YXDxuCE4Ljs3TFy/mFvmk5T99GqAX+dF2OtT+/xSzVpr/GKLgse2ONKnCqjxLqDH9nWyG89gQ5ptIZ     jkmHnFvROIZN810/+F6PDMJ72HqSe2iiDoPw3EISHVm986iWWpPnNLJ40lF1+mn/gP4ixQw6mas1oiEFd1wI1WUL08K8qPkFjG"      "dsQrOZk0kCwD9e0qdGUhbcmea6n5R8VIcWmYfNIGUgzAqsGddoWsYQcZ/9u/V7CtOlLOAsLCzeP2PkVJbAcCmlLRRYvR/KDLnsL/o9r+ykNoxv9o3taZoG2nOuaulg6WxV32NhtwIDAQAB" )



**Verif des emails**

     docker exec -it mailserver setup email list

admin@l2-4.ephec-ti.be 



**Sur ce site on a recup une adresse email**

https://www.mail-tester.com/

<img width="725" height="250" alt="image" src="https://github.com/user-attachments/assets/c4a3deee-1459-466d-8523-dd86990c8c5c" />

     docker exec -i mailserver sendmail -f admin@l2-4.ephec-ti.be test-4jg055zyu@srv1.mail-tester.com <<EOF
     From: admin@l2-4.ephec-ti.be
     To: test-4jg055zyu@srv1.mail-tester.com
     Subject: Test de configuration TP7

**Test sur mail master**

<img width="1234" height="468" alt="image" src="https://github.com/user-attachments/assets/37de1b8f-7892-4753-a272-4e9dd982ea02" />

**Le serveur DNS de la l2-4 est top**

<img width="1258" height="74" alt="image" src="https://github.com/user-attachments/assets/e4268842-ea5e-44c1-a252-df47b1bbbfa9" />




**MAIL EN COURS D ENVOIE**

TP7 - Demande de configuration PTR - Groupe 2TL2-4


Bonjour Madame,

Dans le cadre du TP7 sur la mise en place du service mail, nous devons configurer le record PTR de notre VPS. Comme demandé dans l'énoncé, voici les informations de notre serveur pour que vous puissiez faire la modification chez OVH :

Nom souhaité pour le MX : mail.l2-4.ephec-ti.be

Adresse IP du VPS : 91.134.138.162

Nom DNS actuel : vps-fae4cc15.vps.ovh.net

En vous remerciant d'avance pour cette modification,

Groupe 2TL2-4






## **1.2. ey 1.2  Récupération des fichiers du serveur mail**

La documentation indique de récupérer les fichiers pour le container mail en utilisant les commandes suivantes :

DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"

Cela permet de disposer de deux fichiers :

Un fichier Docker Compose sur lequel vous pourrez vous baser pour configurer votre serveur
Un fichier mailserver.env qui permettra d’affiner la configuration via des variables d’environnement
Editez le fichier Compose en ajustant le champ hostname : indiquez le FQDN correspondant à votre MX
Prenez connaissance des paramètres liés aux volumes et aux ports. Vous pourriez être amenés à les modifier plus tard.
Editez également le fichier mailserver.env :
Mettez la variable SSL_TYPE à la valeur letsencrypt : Nous utiliserons les certificats générés par certbot

Pour la configuration SSL/TLS, il faut mettre une combinaison clé privée/certificat à disposition de votre serveur mail. Pour être conforme à la configuration SSL_TYPE, ces derniers doivent être placés dans le répertoire /etc/letsencrypt (comme cela a été fait pour le serveur mail).

Si votre VPS n’a pas encore de certificat à sa disposition correspondant à son nom d’hôte, générez-en un avec l’outil certbot.
Ajustez le fichier Compose pour créer un volume mettant les certificats à disposition du container mail.




**Recup fchier env**

     DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
     wget "${DMS_GITHUB_URL}/mailserver.env"


     nano mailserver.env

**Ajouté de ça**

     SSL_TYPE=letsencrypt

     LETSENCRYPT_DOMAIN=mail.l2-4.ephec-ti.be

     nano docker-compose.yml

     services:
       mailserver:
         image: ghcr.io/docker-mailserver/docker-mailserver:latest
         container_name: mailserver
         # Le nom d'hôte doit correspondre à ton record A et MX (FQDN complet)
         hostname: mail.l2-4.ephec-ti.be
         # Chargement du fichier d'environnement
         env_file: mailserver.env
              ports:
           - "25:25"    # SMTP
           - "143:143"  # IMAP (non chiffré/STARTTLS)
           - "587:587"  # Submission (SMTP chiffré)
           - "993:993"  # IMAPS (IMAP chiffré)
         volumes:
           - ./docker-data/dms/mail-data/:/var/mail/
           - ./docker-data/dms/mail-state/:/var/mail-state/
           - ./docker-data/dms/mail-logs/:/var/log/mail/
           - ./docker-data/dms/config/:/tmp/docker-mailserver/
           - /etc/localtime:/etc/localtime:ro
           - /etc/letsencrypt:/etc/letsencrypt:ro # Ajout du volume Let's Encrypt
         environment:
           - ENABLE_SPAMASSASSIN=1
           - ENABLE_CLAMAV=0
           - ENABLE_FAIL2BAN=1
           - DMS_DEBUG=0
         restart: always



     docker compose down

     docker compose up -d


**Instalation de certbot**

     sudo apt update && sudo apt install certbot -y

     sudo certbot certonly --standalone -d mail.l2-4.ephec-ti.be

**Certificat obenu**

<img width="1480" height="541" alt="image" src="https://github.com/user-attachments/assets/64b17933-1768-4a40-8f40-d200db4ff273" />

     docker restart mailserver

**On donne les droits**

     sudo chmod -R 755 /etc/letsencrypt/live/

     sudo chmod -R 755 /etc/letsencrypt/archive/

**On redémare**

     docker compose down

     docker compose up -d

<img width="942" height="164" alt="image" src="https://github.com/user-attachments/assets/201d68b7-ee9c-4aae-bd81-104e63c727a7" />


     docker logs mailserver | tail -n 20

<img width="1758" height="458" alt="image" src="https://github.com/user-attachments/assets/b294dafb-da2f-4364-bb69-1abd8a71c480" />

**Pour etre sur sur que ssl et tls sont ok**

     openssl s_client -connect mail.l2-4.ephec-ti.be:993 -quiet

<img width="1405" height="170" alt="image" src="https://github.com/user-attachments/assets/feb891fd-77d1-4ba5-b2cb-4ed6e00b3f09" />










## **1.4. Démarrage et test du serveur**

Une fois le TLS configuré, le serveur est prêt à démarrer avec un docker compose up. Le serveur mail peut être administré via un simple script setup.sh, qui permet notamment d’ajouter des utilisateurs. Ce script peut être appelé depuis l’hôte, comme ceci : docker exec -it \<containername\> setup \<commande\>

La commande helpvous donnera une vision de l’ensemble des commandes disponibles.

Lors du démarrage, le serveur mail va demander la configuration d’une première adresse mail endéans les deux minutes. Cela peut se faire via la commande 

     docker exec -ti \<CONTAINER NAME\> setup email add user@example.com

N’hésitez pas à créer un second utilisateur pour les tests ultérieurs. Le mode d’emploi du container conseille également la création d’un alias pour l’adresse postmaster:

     docker exec -ti \<CONTAINER NAME\> setup alias add postmaster@example.com user@example.com

Démarrez le serveur web et créez deux comptes utilisateur ainsi que l’alias postmaster
Configurer un logiciel client mail (ex : thunderbird) sur votre PC de travail pour pouvoir consulter les deux adresses mail créées
Testez le serveur en envoyant des mails. Gardez un oeil sur les logs pour identifier les différentes étapes (soumission, établissement de connexion TLS, placement dans les mailboxes, …).
Mails entre les deux comptes de votre domaine
Mail entrant : depuis un autre domaine vers votre domaine
Mail sortant : depuis une adresse de votre domaine vers l’extérieur
Au stade actuel, nous n’avons pas mis en place de mécanisme permettant d’authentifier le domaine : il est donc possible / probable que votre mail soit rejeté (dans ce cas, vous recevrez un mail en retour) ou placé dans les spams. Vérifiez donc vos dossiers “indésirables”.

Pour apprendre à connaître un peu votre serveur mail, n’hésitez pas à parcourir les répertoires disponibles sur les volumes, ainsi que ceux à l’intérieur du container. Essayez de répondre aux questions suivantes :

Comment sont gérés les utilisateurs? Via les utilisateurs Unix, un fichier, une DB?
Quel est le format de mailbox utilisé?
Nous pouvons effectuer une première évaluation du service mail. Cela peut se faire via le site “MXToolbox”. Utilisez pour cela le test “Test Email Server” de l’onglet “SuperTool”. L’objectif de la section suivante sera de répondre à tous les éléments du tests.




**Ajouter un second utilisateur**

     docker exec -it mailserver setup email add testuser@l2-4.ephec-ti.be "Timo2006"

**Créer l'alias postmaster**

     docker exec -it mailserver setup alias add postmaster@l2-4.ephec-ti.be admin@l2-4.ephec-ti.be

**Puis telecharger le logiciel thunderbuild**

**avec c'est info**

Ajouter le compte

Nom : Admin L2-4

Adresse : admin@l2-4.ephec-ti.be

Mot de passe : Timo2006

**Clique sur Configuration manuelle.**

<img width="974" height="396" alt="image" src="https://github.com/user-attachments/assets/22269fb6-fd8f-4b73-8514-95e70adba9df" />

**Test avec envoi d un mail**

<img width="784" height="130" alt="image" src="https://github.com/user-attachments/assets/8df2cb40-f526-46a4-b962-a568187dcc4b" />

<img width="956" height="208" alt="image" src="https://github.com/user-attachments/assets/6fb22e76-5012-4675-b695-87f1e0d4153d" />

<img width="780" height="226" alt="image" src="https://github.com/user-attachments/assets/3d75aae7-2a07-468a-acae-4391244ac7f0" />

**Comment sont gérés les utilisateurs ?**

Ils sont gérés virtuellement via des fichiers textes (notamment /tmp/docker-mailserver/postfix-accounts.cf), ce ne sont pas des utilisateurs Unix du système hôte.

**Quel est le format de mailbox utilisé ?**

 C'est le format Maildir. Contrairement au format Mbox (qui met tous les mails dans un seul gros fichier), Maildir crée un fichier distinct pour chaque mail, ce qui est beaucoup plus fiable et rapide

**Evaluation du service mail**

MXTOOLBOX le site

<img width="1342" height="685" alt="image" src="https://github.com/user-attachments/assets/862cb03a-1aa8-4f60-a92f-e13adb09f752" />

<img width="1389" height="558" alt="image" src="https://github.com/user-attachments/assets/3439cbfa-bfa0-4356-8b73-f123e6244c76" />












## **2. Sécurisation du service mail**

Nous allons travailler la sécurisation du service mail selon deux axes :

le chiffrement
la lutte contre le spam via l’authentification du domaine et l’utilisation de filtre anti-spam.

## **2.1. Analyse du chiffrement TLS**

Normalement, le TLS a été activé pour SMTP et IMAP lors de la configuration initiale du serveur mail. Vous avez du constater son fonctionnement lors de la première analyse MXToolbox.

Vous avez également sans doute noté que notre serveur mail écoute sur plusieurs ports, étant donc ouvert à la fois au TLS implicite et explicite (vérifiez-le avec un docker psou netstat).

Démarrez une capture Wireshark sur votre poste client avant d’envoyer un message depuis un compte de votre domaine, puis de le recevoir.

Pour l’envoi, quel est le numéro de port utilisé? S’agit-il de TLS implicite ou explicite (voir STARTTLS) ?
Même question pour la réception.


**Voirt les port ouvert sur le conteneur**

     docker port mail server

<img width="1109" height="210" alt="image" src="https://github.com/user-attachments/assets/60395686-91e1-4a40-aba7-b729e31a2e5c" />



**Port 25 (SMTP) :** Port standard pour la communication entre serveurs (Relay). Il commence en clair et peut basculer en chiffré via la commande STARTTLS 

**Port 143 (IMAP) :** Port standard pour la relève du courrier. La connexion débute en clair et bascule en chiffré via STARTTLS 

**Port 587 (Submission) :** Port dédié à l'envoi de mails par les clients (comme notre Thunderbird). Il utilise le TLS explicite (STARTTLS).

**Port 993 (IMAPS) :** Port sécurisé pour la relève du courrier. Il utilise le TLS 


**Test sur wireshark**

<img width="1919" height="972" alt="image" src="https://github.com/user-attachments/assets/f40dd65c-ba56-413a-9b9e-449a1c1444cb" />


Pour la réception, le port utilisé est le 993 (IMAPS). Comme le montre la capture Wireshark, il s'agit de TLS implicite. Dès que la connexion TCP est établie, le protocole bascule immédiatement en TLS (chiffrement) avant même qu'aucune commande IMAP ne soit échangée en texte clair.

Pour l'envoi : Le port utilisé est le 587 (Submission). Il s'agit de TLS explicite (STARTTLS). Comme on le voit sur la capture Wireshark, la communication commence en texte clair (le serveur se présente et le client dit EHLO), puis le client envoie explicitement la commande STARTTLS pour demander le chiffrement de la suite de la connexion.

Pour la réception : Le port utilisé est le 993 (IMAPS). Comme le montre la capture Wireshark, il s'agit de TLS implicite. Dès que la connexion TCP est établie, le protocole bascule immédiatement en TLS (chiffrement) avant même qu'aucune commande IMAP ne soit échangée en texte clair.












## **2.2. Authentification du domaine**


Afin de garantir aux autres utilisateurs Internet que notre domaine est bien configuré pour éviter de servir pour la génération de spam, quatre étapes peuvent être suivies. La documentation du container docker-mailserver donne [des explications et procédures claires pour la configuration de certaines d’entre elles](https://docker-mailserver.github.io/docker-mailserver/latest/config/best-practices/dkim_dmarc_spf/#dmarc), n’hésitez pas à vous y référer en cas de difficulté.

## **2.2.1. L’alignement des records MX-PTR-A**

Pour garantir qu’une machine est bien le MX d’un domaine, les serveurs mail et logiciels anti-spam vérifient les éléments suivants lorsqu’un serveur envoie un mail :

Le nom du serveur mail est bien celui renvoyé par le record MX du domaine annoncé
L’adresse IP du record A pour le nom donné par le MX possède un record PTR correspondant.
Vous vous êtes normalement déjà occupé de cette configuration dans le point 1.1.

Vérifiez dans l’outil MXToolbox les tests effectués sur ces trois records.


**MXTOOLBOX**

**Le Record MX :** Dans ma zone DNS, j'ai défini que mail.l2-4.ephec-ti.be est le serveur responsable des mails.

**Le Record A :** J'ai configuré ce nom pour qu'il pointe vers l'IP de mon VPS (91.134.138.162).

**Le Record PTR :** Suite à la demande faite à M. Van den Schrieck, le fournisseur (OVH) a configuré l'inverse : l'IP 91.134.138.162 renvoie désormais vers mail.l2-4.ephec-ti.be.









## **2.2.2. SPF**

Un second moyen de validation d’un domaine consiste à annoncer publiquement, via le service DNS, les adresses des serveurs autorisés à envoyer des mails pour le domaine. De la sorte, lorsqu’un serveur reçoit un mail via SMTP, il peut vérifier si l’IP du serveur qui le contacte est légitime pour l’envoi de ce message. Il va pour cela effectuer un requête DNS de type TXT sur le domaine de l’adresse source, et se baser sur l’information reçue pour accepter l’email ou pas.

Un record typique pour un domaine simple est le suivant :

     example.com. IN TXT "v=spf1 mx -all"

Il indique que le domaine example.comenverra des emails depuis son MX uniquement. Toute autre adresse IP doit être rejetée (-all)

Encodez un record SPF sur votre domaine
Vérifiez avec l’outil “SPF Record Lookup” que ce record est accessible et correct
Si vous aviez précédemment tenté d’envoyer un mail vers une adresse Gmail, vous avez probablement vu votre message refusé. Réessayez à présent et voyez si cela fonctionne mieux.




**Mise a jour du fichier db dans le soier dns puis zones**

<img width="1503" height="536" alt="image" src="https://github.com/user-attachments/assets/818acc57-e374-4f11-aa02-e0cf8caf0ab5" />

**Mail recu depuis l app gmail**

<img width="717" height="187" alt="image" src="https://github.com/user-attachments/assets/7fda174a-cc86-4f81-bbe8-c0aaef400399" />











## **2.2.3. DKIM**

Afin de garantir que l’email provient bien du serveur du domaine et n’a pas été modifié, on peut demander à notre serveur mail de calculer une signature DKIM. Ce mécanisme utilise lui aussi la cryptographie asymétrique : pour vérifier la signature d’un mail, on va donc faire appel à la clé publique correspondante à la clé privée utilisée pour la signature.

Notre image Docker-mailserver intègre déjà un logiciel permettant d’effectuer cette signature. Il s’agit de l’outil OpenDKIM. Pour le configurer, il lui faut une paire de clés privée/publique. Pour les générer, on utilise la commande setupsuivante :

     docker exec -it \<CONTAINER NAME\> setup config dkim

Après cela, les clés seront disponibles dans le répertoire config/dkim accessible depuis votre VPS via les volumes. Le fichier mail.txt contient le RR à placer dans la zone DNS pour mettre la clé publique à disposition des serveurs souhaitant vérifier la signature.

Générez une paire de clés DKIM, puis placez le RR ainsi généré dans votre zone.
Redémarrez le serveur web (docker compose downpuis up)
Testez le DKIM :
Sur base de MXToolbox : vérification de la disponibilité et du format du RR DKIM dans le DNS
Vérifiez la présence de la signature dans les en-têtes des messages envoyés
Utilisez le site [DKIM Validator](https://dkimvalidator.com/) pour vérifier si vos mails sont bien signés : le site vous donne une adresse email à laquelle envoyer un message, afin que le serveur puisse analyser la signature DKIM.




**1. Vérification du format (MXToolbox)**

<img width="1287" height="837" alt="image" src="https://github.com/user-attachments/assets/44c827f4-00ac-4222-9b35-dfe8abdd4f57" />

Le test d'envoi vers Gmail (Affichage de l'original) confirme le succès de l'authentification. On observe la mention 'PASS' avec le domaine l2-4.ephec-ti.be pour le DKIM. Cela prouve que mon serveur signe correctement les messages et que la clé publique publiée dans mon DNS est fonctionnelle.

<img width="1626" height="628" alt="image" src="https://github.com/user-attachments/assets/92c0f593-2dd7-454b-9f80-fecbdddd5059" />

**Test sur dmkinvalidator**

<img width="1106" height="870" alt="image" src="https://github.com/user-attachments/assets/3e4fca6a-47cb-443b-9bd5-851fc79a23d5" />

**Modification du db dans dsn puis zones**

     $TTL 86400
     @   IN  SOA ns.l2-4.ephec-ti.be. admin.l2-4.ephec-ti.be. (
                 2026032515 ; Serial (Mis à jour pour DMARC)
                 3600       ; Refresh
                 1800       ; Retry
                 604800     ; Expire
                 86400 )    ; Minimum TTL

     @   IN  NS  ns.l2-4.ephec-ti.be.

     @   IN  A   91.134.138.162
     ns  IN  A   91.134.138.162
     www IN  A   91.134.138.162
     blog IN CNAME www
     mail IN  A   91.134.138.162

     @    IN  MX  10 mail.l2-4.ephec-ti.be.

     @    IN  TXT "v=spf1 mx -all"

     mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; "      "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArSRVrcohRpKTCOjOzZ/eu/+9A3/t9YXDxuCE4Ljs3TFy/mFvmk5T99GqAX+dF2OtT+/xSzVpr/GKLgse2ONKnCqjxLqDH9nWyG89gQ5ptI     ZjkmHnFvROIZN810/+F6PDMJ72HqSe2iiDoPw3EISHVm986iWWpPnNLJ40lF1+mn/gP4ixQw6mas1oiEFd1wI1WUL08K8qPkFjG"      "dsQrOZk0kCwD9e0qdGUhbcmea6n5R8VIcWmYfNIGUgzAqsGddoWsYQcZ/9u/V7CtOlLOAsLCzeP2PkVJbAcCmlLRRYvR/KDLnsL/o9r+ykNoxv9o3taZoG2nOuaulg6WxV32NhtwIDAQAB" )

     _dmarc IN  TXT "v=DMARC1; p=none; rua=mailto:admin@l2-4.ephec-ti.be"


**Redémarrer le service DNS**

     docker restart bind9

**Vérifier que le record DMARC est bien visible localement**

     dig _dmarc.l2-4.ephec-ti.be TXT

**Test**

<img width="1370" height="577" alt="image" src="https://github.com/user-attachments/assets/7791860c-ed3a-4ba9-90f9-362e354446dd" />

**DMARC Record Published :** Le record est bien trouvé.

**DMARC Syntax Check :** La syntaxe est impeccable.

**DMARC External Validation :** Ton adresse mail de rapport (rua) est bien acceptée.



















## **2.2.4. DMARC**

DMARC permet d’annoncer aux autres serveurs mail ce qu’il faut faire en cas de réception de mail “douteux” (typiquement, en passant pas les checks SPF et DKIM).

[Cet outil (cliquez sur DMARC guide)](https://dmarcguide.globalcyberalliance.org/) propose un formulaire à remplir pour générer le record DMARC correspondant à la politique souhaitée. Des exemples de politiques DMARC classiques sont également disponibles

Ajoutez un record DMARC à votre zone DNS
Testez le résultat via l’outil MXToolbox DMARC Lookup
Normalement, après avoir mis en place ces trois éléments, votre service mail devrait obtenir un très bon score sur le test [MXToolbox Email Health](https://mxtoolbox.com/emailhealth)

Une autre manière de vérifier si notre serveur mail obtient un score d’identification de spam correct est de passé par le site [DKIM Validator](https://dkimvalidator.com/). Ce dernier inclut un test d’identification de spam en utilisant l’outil SpamAssassin. Un score négatif montre que le mail 



**Configuration DNS**
**J'ai ajouté l'enregistrement DMARC dans mon fichier de zone**

     ~/tps-admin-ii-2026-2tl2-4/dns/zones/db.l2-4.ephec-ti.be

**Ligne ajoutée en fin de fichier :**

     _dmarc  IN  TXT "v=DMARC1; p=none; rua=mailto:admin@l2-4.ephec-ti.be"


**Vérification du Record (dig)**

**Test avec la commande**

     dig _dmarc.l2-4.ephec-ti.be TXT

<img width="1300" height="466" alt="image" src="https://github.com/user-attachments/assets/175ff5c1-acef-400d-a1c0-60291d988141" />


**Analyse SpamAssassin (via DKIM Validator)**

**Compréhension du score :**

Le score SpamAssassin est calculé par l'outil DKIM Validator. C'est un système de points : les tests de sécurité réussis comme SPF_PASS et DKIM_VALID retirent des points (score négatif), ce qui prouve la légitimité de l'expéditeur.

Reverse DNS (Record PTR) : Configurer l'IP 91.134.138.162 pour qu'elle pointe vers mail.l2-4.ephec-ti.be chez l'hébergeur pour supprimer le malus RDNS_NONE.

Contenu du message : Éviter les objets (Subject) vides et les corps de messages trop courts qui sont pénalisés par les filtres bayésiens.

**Test sur le site mxtool**

<img width="777" height="396" alt="image" src="https://github.com/user-attachments/assets/d5c8cd77-b9d8-4ad6-bbe8-0948f8565e24" />

**Comprenez-vous les tests appliqués ?**

Je comprends les tests : ils analysent la cohérence technique (SPF/DKIM), la réputation de l'IP et la structure du message. Chaque test positif diminue le score global pour confirmer que le mail n'est pas un spam."









## **2.3. Filtrage du spam**

Un premier filtre anti-spam est disponible, et une série de vérifications sont effectuées à la réception d’un email. Notamment, l’outil OpenDKIM que nous avons activé sur les mails sortant s’occupe également de la vérification des signatures sur les mails entrants. - Open DKIM effectue la vérification DKIM entrante

Nous avons déjà mentionné l’outil SpamAssassin pour vérifier nos mails sortants. Nous allons à présent l’activer sur les mails entrants. Pour cela, il faut mettre la variable d’environnement ENABLE_SPAMASSASSINà 1 dans le fichier mailserver.env. N’hésitez pas à jeter un oeil aux paramètres de config SpamAssassin dans ces mêmes variables d’environnement.

Activez SpamAssassin sur votre serveur, et redémarrez-le
Envoyez un mail à une adresse de votre domaine. Affichez les entêtes du mail : vous devriez voir des champs “X-Spam-Level” et “X-Spam-Status”
Vérifiez ce qu’il se passe en envoyant un mail “suspect” à une adresse de votre domaine. Vous pouvez par exemple utiliser [le contenu indiqué ici](https://spamassassin.apache.org/gtube/), fait sur mesure pour obtenir un haut score de spam.



**Modifie le fichier de configuration Debian :**

     nano /etc/amavis/conf.d/20-debian_defaults

**Cherche la ligne $sa_tag_level_deflt (c'est le niveau 1) et change la valeur :**

**Remplace 2.0 par -999 :**


     $sa_tag_level_deflt  = -999; 


     docker exec mailserver supervisorctl restart amavis


**Relancer le serveur :**


     export DOCKER_API_VERSION=1.41

     docker compose down

     docker compose up -d


**Modifier le fichier de configuration principal**

**On va modifier le docker-compose.yml car c'est lui qui "écrase" tes autres réglages.**

     nano ~/tps-admin-ii-2026-2tl2-4/mail-server/docker-compose.yml

**Dans la section environment:, on modifie les lignes:**

     environment:
           - ENABLE_RSPAMD=0
           - ENABLE_SPAMASSASSIN=1
           - ENABLE_CLAMAV=0
           - ENABLE_FAIL2BAN=1
           - DMS_DEBUG=0

      export DOCKER_API_VERSION=1.41
      docker compose down
      docker compose up -d

**Pour forcer**

     docker exec mailserver sed -i 's/$sa_tag_level_deflt  = 2.0;/$sa_tag_level_deflt  = -999;/g' /etc/amavis/conf.d/20-debian_defaults
docker exec mailserver supervisorctl restart amavis

**Pour libérer**

      docker exec mailserver sed -i 's/$final_spam_destiny.*=.*/$final_spam_destiny = D_PASS;/g' /etc/amavis/conf.d/20-debian_defaults

      docker exec mailserver supervisorctl restart amavis


**Test par injection**

     swaks --to admin@l2-4.ephec-ti.be --from test@gmail.com --server localhost --body "XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X"

<img width="1901" height="814" alt="image" src="https://github.com/user-attachments/assets/bc7f3113-edc3-44d4-844b-82f6ba82f406" />


**Mail recu c'est OK**

<img width="1020" height="150" alt="image" src="https://github.com/user-attachments/assets/f62283d1-1832-43b3-808c-605adbacebbe" />

**Affichage de la sorce vaidé car X-Quarantine-ID: <vCVia81BF6LA> X-Spam-Flag: YES  X-Spam-Score: 1002.174**

<img width="1807" height="658" alt="image" src="https://github.com/user-attachments/assets/0c2a6cac-1bb1-4196-a96b-db96530d06bc" />











## **Serveur mail fiche récap**

**Configuration Docker **

nano ~/mail-server/docker-compose.yml

     services:
       mailserver:
         image: ghcr.io/docker-mailserver/docker-mailserver:latest
         container_name: mailserver
         hostname: mail
         domainname: l2-4.ephec-ti.be
         env_file: mailserver.env
         ports:
           - "25:25"    # SMTP (Relais entre serveurs)
           - "143:143"  # IMAP (Lecture STARTTLS)
           - "587:587"  # Submission (Envoi sécurisé client STARTTLS)
           - "993:993"  # IMAPS (Lecture SSL/TLS Implicite)
         volumes:
           - ./docker-data/dms/mail-data/:/var/mail/
           - ./docker-data/dms/mail-state/:/var/mail-state/
           - ./docker-data/dms/mail-logs/:/var/log/mail/
           - ./docker-data/dms/config/:/tmp/docker-mailserver/
           - /etc/localtime:/etc/localtime:ro
           - /etc/letsencrypt:/etc/letsencrypt:ro
         restart: always





**Variables d'Environnement env**

nano ~/mail-server/mailserver.env

     # Configuration SSL/TLS
     SSL_TYPE=letsencrypt

     # Activation des filtres et sécurités
     ENABLE_SPAMASSASSIN=1
     ENABLE_CLAMAV=0
     ENABLE_FAIL2BAN=1
     ENABLE_DKIM=1
     ENABLE_DMARC=1

     # Logs et Debug (0 pour la production)
     DMS_DEBUG=0

     # Configuration SpamAssassin
     SA_TAG=-999.0       # Pour marquer tous les spams durant les tests
     SA_TAG2=5.0        # Seuil de score pour être considéré comme spam
     SA_KILL=6.31       # Seuil pour rejet pur et simpl


**Configuration DNS **

nano ~/tps-admin-ii-2026-2tl2-4/dns/zones/db.l2-4.ephec-ti.be

Code entier (à ajouter après tes records A et NS) 

     Plaintext
     ; --- Records pour le service Mail ---
     mail IN  A   91.134.138.162
     @    IN  MX  10 mail.l2-4.ephec-ti.be.

     ; --- SPF : Autorisation d'envoi ---
     @    IN  TXT "v=spf1 mx -all"

     ; --- DKIM : Signature cryptographique (Clé publique) ---
     mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa;           p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArSRVrcohRpKTCOjOzZ/eu/+9A3/t9YXDxuCE4Ljs3TFy/mFvmk5T99GqAX+dF2OtT+/xSzVpr/GKLgse2ONKnCqjxLqDH9nWyG89gQ5ptIZ     jkmHnFvROIZN810/+F6PDMJ72HqSe2iiDoPw3EISHVm986iWWpPnNLJ40lF1+mn/gP4ixQw6mas1oiEFd1wI1WUL08K8qPkFjGdsQrOZk0kCwD9e0qdGUhbcmea6n5R8VIcWmYfNIGUgzAqsGddoWsYQc     Z/9u/V7CtOlLOAsLCzeP2PkVJbAcCmlLRRYvR/KDLnsL/o9r+ykNoxv9o3taZoG2nOuaulg6WxV32NhtwIDAQAB" )

     ; --- DMARC : Politique de sécurité ---
     _dmarc IN  TXT "v=DMARC1; p=none; rua=mailto:admin@l2-4.ephec-ti.be"


**Relancer le serveur mail proprement :**

cd ~/mail-server && docker compose down && docker compose up -d

**Relancer le DNS pour appliquer les records :**

docker restart bind9


**Créer les comptes utilisateurs :**

docker exec -it mailserver setup email add admin@l2-4.ephec-ti.be "Timo2006"

**Alias postmaster obligatoire**

docker exec -it mailserver setup alias add postmaster@l2-4.ephec-ti.be admin@l2-4.ephec-ti.be

**Commandes de vérification **

Vérifier les ports 

ss -tuln | grep -E '25|143|587|993'

**Vérifier la validité du certificat SSL 993**

openssl s_client -connect mail.l2-4.ephec-ti.be:993 -quiet











## **Bonus**

**Envoyer un mail depuis le vps**

login admin@l2-4.ephec-ti.be
mdp Timo2006



     swaks --server mail.l2-4.ephec-ti.be --port 587 \
     --to timothee.cuny@outlook.com \
     --from admin@12-4.ephec-ti.be \
     --auth-user admin@12-4.ephec-ti.be \
     --auth-password Timo2006 \
     --tls \
     --header "Subject: Test samedi " \
     --body "Ceci est un test d'envoi.samedi"


