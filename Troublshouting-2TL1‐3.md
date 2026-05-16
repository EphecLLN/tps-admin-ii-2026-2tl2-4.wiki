**Troublshouting 2TL2-3**


# Rapport de résolution de bug 

**Groupe :** 2T2-4  
**Composition du groupe :** Timothee, Oumou, William  
- [Lien vers l'issue Github](https://github.com/EphecLLN/tps-admin-ii-2026-2tl1-3/issues/2#issue-4316045197) du bug considéré  

## 1. Retour sur la reproduction du bug
Le bug était simple à reproduire, les étapes étaient expliquées une par une et étaient claires. Il suffisait de : 
- cloner le repository,
- générer une clef (la commande était donnée),
- faire le fichier .env (non expliquer, il a fallu du temps pour penssez que c'était le pb),
- Et de build les dockers composes.

## 2. Analyse du problème
On nous invitais tester `docker compos ps -a` et `docker compose logs web`.  
### docker compose ps -a  
<img width="1200" height="223" alt="image" src="https://github.com/user-attachments/assets/3d83b106-1733-4114-a274-cb1d48f862fa" />  
Apres avoir regarder les containers des 2 compose, on y vois que dans les deux composes, des containers sont en status `Exited`.  
Donc quelque chose fait crashé les containers.

### docker compose logs web :  
```
debian@manager2:~/tps-admin-ii-2026-2tl1-3/tp6_web$ docker compose logs web
web-1  | /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
web-1  | /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
web-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
web-1  | 10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
web-1  | 10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
web-1  | /docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
web-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
web-1  | /docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
web-1  | /docker-entrypoint.sh: Configuration complete; ready for start up
web-1  | 2026/05/08 09:26:10 [emerg] 1#1: cannot load certificate "/etc/ssl/certs/nginx-selfsigned.crt": BIO_new_file() failed (SSL: error:80000002:system library::No such file or directory:calling fopen(/etc/ssl/certs/nginx-selfsigned.crt, r) error:10000080:BIO routines::no such file)
web-1  | nginx: [emerg] cannot load certificate "/etc/ssl/certs/nginx-selfsigned.crt": BIO_new_file() failed (SSL: error:80000002:system library::No such file or directory:calling fopen(/etc/ssl/certs/nginx-selfsigned.crt, r) error:10000080:BIO routines::no such file)
```
En regardant les logs, on vois qu'il n'a pas réussi a charger le certificats (`cannot load certificate`), ce qui a surement fait crashé les containers. Le probleme viens surement des network, les container n'arrive pas tous a communiquer entre eux.

## 3. Explication du problème  
Pour mieux comprendre, on peux se rendre dans le docker compose et on vois que le container php n'est que dans le network `db_net`. Il ne peut donc pas communiquer avec la DMZ.
```yml
php:
  build: 
    context: .
    dockerfile: php.Dockerfile
  env_file:
    - ./db.env
  networks:
    - db_net
```

À cause de cela, le container Web ne peux pas récupérer le certificat ce qui cause le bug.

**L'erreur est due à 2 problèmes.**

La première erreur est le volume du conteneur web. Les certificats n'ont pas été placés dans le bon répertoire. Donc Nginx refuse de démarrer car il exige du HTTPS. Il était dans /etc/ssl/certs or il aurait du être dans tp6_web/certs

La deuxième erreur est le docker-compose.yml. On constate que le conteneur PHP n'est connecté q’au réseau db_net. Le conteneur web et donc incapable de communiquer avec le Backend PHP pour le transmettre les requêtes.




# 4. Correction du bug

**On déplace les fichiers**

     sudo chown -R debian:debian ./certs/

     cp ../certs/* ./certs/


**Puis on modifie le docker-compose.yml pour ajouter le php**

```
php:
    build:
      context: .
      dockerfile: php.Dockerfile
    env_file:
      - ./db.env
    networks:
      - dmz       # Ajouté : pour parler à Nginx
      - db_net    # Conservé : pour parler à la DB
```

Puis on recrée les conteneurs

     docker compose up -d


# 5. Validation

## Procédure
*Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.*  
1.  *Commande 1 - résultat attendu*

     docker compose ps

Le conteneur Nginx (web) ne crash plus et reste en statut "Up"

<img width="1437" height="163" alt="image" src="https://github.com/user-attachments/assets/972ef0fb-452f-464d-a0a1-abb2cd6cc949" />

2. *Commande 2 - résultat attendu*

     curl -k https://localhost:4433


Le serveur retourne le code HTML de la page d'accueil WoodyToys

<img width="1107" height="52" alt="image" src="https://github.com/user-attachments/assets/c502a215-4d2e-40ce-be6f-d7545a729587" />


3. *Commande 3 - résultat attendu*

https://91.134.137.17:4433/


Le serveur retourne le code HTML de la page d'accueil WoodyToys

<img width="1107" height="52" alt="image" src="https://github.com/user-attachments/assets/c502a215-4d2e-40ce-be6f-d7545a729587" />

**Pour conclure**, le problème de certificat est désormais réparé, car les clés de sécurité ont été placés dans le bon dossier. Le problème de réseau a été réglée car la page s'affiche enfin car Nginx et PHP peuvent communiquer ensemble. Grâce à l'ajout du dmz dans le fichier de Config.



**Déclaration d'usage de l'IA**

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage). Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).
Modele d'IA :

Chat GPT
Gemini
Reverso

**Utilisation :**

Vérification d'orthographe.
Aide pour trouver des mot clés pour certaines réponsse.

