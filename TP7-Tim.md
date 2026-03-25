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






Verifier les port mail ouvert

ss -tuln | grep -E '25|143|587|993'

<img width="1256" height="212" alt="image" src="https://github.com/user-attachments/assets/da6b6178-0639-4b83-b542-2a524e1f9403" />



ajouter et lancer le reccord dns



# 1. Générer les clés de signature DKIM pour ton domaine
docker exec -it mailserver setup config dkim domain 'l2-4.ephec-ti.be'

# 2. Afficher la clé publique que tu dois copier dans ton DNS
cat docker-data/dms/config/opendkim/keys/l2-4.ephec-ti.be/mail.txt

<img width="1440" height="309" alt="image" src="https://github.com/user-attachments/assets/ccbb765c-3998-4883-b8f5-e80cee28820e" />


dig @localhost mail._domainkey.l2-4.ephec-ti.be TXT pb

<img width="1452" height="575" alt="image" src="https://github.com/user-attachments/assets/fee9923e-6f87-4cc6-ba91-5fec865d02df" />



Dans le seerveru dns ajouter ca a la fin du dossier dns zones PUIS DB / 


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

mail._domainkey IN TXT ( "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArSRVrcohRpKTCOjOzZ/eu/+9A3/t9YXDxuCE4Ljs3TFy/mFvmk5T99GqAX+dF2OtT+/xSzVpr/GKLgse2ONKnCqjxLqDH9nWyG89gQ5ptIZjkmHnFvROIZN810/+F6PDMJ72HqSe2iiDoPw3EISHVm986iWWpPnNLJ40lF1+mn/gP4ixQw6mas1oiEFd1wI1WUL08K8qPkFjG" "dsQrOZk0kCwD9e0qdGUhbcmea6n5R8VIcWmYfNIGUgzAqsGddoWsYQcZ/9u/V7CtOlLOAsLCzeP2PkVJbAcCmlLRRYvR/KDLnsL/o9r+ykNoxv9o3taZoG2nOuaulg6WxV32NhtwIDAQAB" )




Verif des emails

 docker exec -it mailserver setup email list

admin@l2-4.ephec-ti.be 





Sur ce site on a recup une adresse emal

https://www.mail-tester.com/

<img width="725" height="250" alt="image" src="https://github.com/user-attachments/assets/c4a3deee-1459-466d-8523-dd86990c8c5c" />


docker exec -i mailserver sendmail -f admin@l2-4.ephec-ti.be test-4jg055zyu@srv1.mail-tester.com <<EOF
From: admin@l2-4.ephec-ti.be
To: test-4jg055zyu@srv1.mail-tester.com
Subject: Test de configuration TP7

Test sur mailmaster

<img width="1234" height="468" alt="image" src="https://github.com/user-attachments/assets/37de1b8f-7892-4753-a272-4e9dd982ea02" />


Le serveur DNS de la l2-4 est au top, voici le test DKIM et SPF !
EOF




<img width="1258" height="74" alt="image" src="https://github.com/user-attachments/assets/e4268842-ea5e-44c1-a252-df47b1bbbfa9" />






















MAIL EN COURS D ENVOIE

TP7 - Demande de configuration PTR - Groupe 2TL2-4


Bonjour Madame,

Dans le cadre du TP7 sur la mise en place du service mail, nous devons configurer le record PTR de notre VPS. Comme demandé dans l'énoncé, voici les informations de notre serveur pour que vous puissiez faire la modification chez OVH :

Nom souhaité pour le MX : mail.l2-4.ephec-ti.be

Adresse IP du VPS : 91.134.138.162

Nom DNS actuel : vps-fae4cc15.vps.ovh.net

En vous remerciant d'avance pour cette modification,

Groupe 2TL2-4









***











## **1.2. Récupération des fichiers du serveur mail**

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








Recup fchier env

DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/mailserver.env"


nano mailserver.env

ajout de ca 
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

Istalation de certbot

sudo apt update && sudo apt install certbot -y

sudo certbot certonly --standalone -d mail.l2-4.ephec-ti.be

Certificat obenu

<img width="1480" height="541" alt="image" src="https://github.com/user-attachments/assets/64b17933-1768-4a40-8f40-d200db4ff273" />


docker restart mailserver

On donne les droit

sudo chmod -R 755 /etc/letsencrypt/live/
sudo chmod -R 755 /etc/letsencrypt/archive/

On redemare 

docker compose down
docker compose up -d

<img width="942" height="164" alt="image" src="https://github.com/user-attachments/assets/201d68b7-ee9c-4aae-bd81-104e63c727a7" />



docker logs mailserver | tail -n 20

<img width="1758" height="458" alt="image" src="https://github.com/user-attachments/assets/b294dafb-da2f-4364-bb69-1abd8a71c480" />

Pour eter sur sur que ssl et tls sont ok

openssl s_client -connect mail.l2-4.ephec-ti.be:993 -quiet

<img width="1405" height="170" alt="image" src="https://github.com/user-attachments/assets/feb891fd-77d1-4ba5-b2cb-4ed6e00b3f09" />

