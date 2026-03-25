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
docker exec -it mailserver setup email add admin@lx-y.ephec-ti.be "Timo2006"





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
            2026032505 ; Serial (on l'augmente encore)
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

; --- Records de Sécurisation ---
@                 IN  TXT    "v=spf1 mx -all"
mail._domainkey   IN  TXT    ( "v=DKIM1; h=sha256; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEArSRVrcohRpKTCOjOzz/eu/+9A3/t9YXDxuCE4Ljs3TFy/mFvmk5T99GqAX+dF20+/xSzVpr/GKLgse2ONKnCqjxLqDH9nWyG89gQ5ptIZjkmHnFvROIZN81O/+F6PDMJ72HqSe2iiDoPw3EISHVm986iWWpPnNLJ4OlF1+mn/gP4ixQw6mas1iEFdlwI1WUL08K8qPkFjG"
"dsQrOZk0kCwD9e0qdGUhbcmea6n5R8VIcWmYfNIGUgzAqsGddoWsYQcZ/9u/V7CtOlLOAsLCzeP2PkVJbAcCmlLRRYvR/KDLnsL/o9r+ykNoxv9o3taZoG2nOuaulg6WxV32NhtwIDAQAB" )


