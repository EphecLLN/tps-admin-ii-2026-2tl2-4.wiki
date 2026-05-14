## **TP10 : Centralisation des logs de deux applications Flask avec la stack Elastic (ELK)**

Lors du déploiement de tout système informatique, il est important de pouvoir surveiller si l’exécution se passe comme prévu. Pour cela, les développeurs s’assurent que leurs applications puissent afficher des informations sur le déroulement des opérations, sous forme de logs. Dans une architecture composée de plusieurs éléments générant des logs, il est essentiel de pouvoir les regrouper afin de les analyser simultanément et pouvoir corréler les événements. Nous allons donc dans le cadre de ce TP découvrir une solution technologique permettant de centraliser et regrouper des logs. Il s’agit de la stack ELK.

**La Stack Elastic (ELK) pour les Logs**

**Elasticsearch :** C’est une base de données NoSQL distribuée et un moteur de recherche très puissant. Il stocke les logs (généralement au format JSON) et permet des recherches rapides et complexes.
Logstash : C’est un pipeline de traitement de données côté serveur. Il peut ingérer des données de multiples sources (dont nos logs applicatifs), les transformer (parser, enrichir, filtrer) et les envoyer vers une ou plusieurs destinations (appelées “stash”), comme Elasticsearch.
Kibana : C’est une plateforme de visualisation et d’exploration de données. Elle se connecte à Elasticsearch pour permettre de créer des graphiques, des tableaux de bord (dashboards) et d’explorer interactivement les logs.
L’objectif de ce séance sera d’envoyer les logs provenant de deux instances d’une application Python Flask vers Logstash, qui les préparera puis les transmettra à Elasticsearch pour stockage. Nous pourrons alors les visualiser dans Kibana. Nous mettrons en évidence l’importance de la synchronisation des horloges et de la gestion des timestamps.

## **Arborescence des Fichiers à Créer**

<img width="1067" height="677" alt="image" src="https://github.com/user-attachments/assets/c0771c0b-6e54-4fb9-925a-2c22e67f12e2" />






## **Partie 1 : Mise en place de l’environnement**

**Créez le répertoire principal elk-flask-exercice.**

     mkdir elk-flask-exercice

     nano docker-compose.yml





     services:
       elasticsearch:
         image: docker.elastic.co/elasticsearch/elasticsearch:7.17.9 # Utilisez une version compatible
         container_name: elasticsearch
         environment:
           - discovery.type=single-node
           - ES_JAVA_OPTS=-Xms256m -Xmx256m 
           - xpack.security.enabled=false # Désactiver la sécurité pour la simplicité de l'exercice
         ulimits:
           memlock:
             soft: -1
             hard: -1
           nofile:
             soft: 65536
            hard: 65536
         volumes:
           - es_data:/usr/share/elasticsearch/data
         ports:
           - "9200:9200" # Port API Elasticsearch
         networks:
           - elk_net

       logstash:
         image: docker.elastic.co/logstash/logstash:7.17.9
         container_name: logstash
         volumes:
           - ./logstash/pipeline:/usr/share/logstash/pipeline:ro # Monte le pipeline de Logstash
         ports:
           - "5000:5000/tcp" # Port pour recevoir les logs de Flask
        depends_on:
           - elasticsearch
         networks:
           - elk_net
         environment:
             LS_JAVA_OPTS: "-Xms256m -Xmx256m" # Allouer de la mémoire

       kibana:
         image: docker.elastic.co/kibana/kibana:7.17.9
         container_name: kibana
         ports:
           - "5601:5601" # Port UI Kibana
         depends_on:
           - elasticsearch
         networks:
           - elk_net
         environment:
           ELASTICSEARCH_HOSTS: '["http://elasticsearch:9200"]' # Dit à Kibana où trouver Elasticsearch

       flask_app_1: # Anciennement flask_app
         build: ./app
         container_name: flask_app_1
         ports:
           - "5001:8000" # Application Flask 1 accessible sur http://localhost:5001
         environment:
           - LOGSTASH_HOST=logstash
           - LOGSTASH_PORT=5000
           - APP_INSTANCE_ID=app1 # Identifiant pour cette instance
           - APP_TIMESTAMP_OFFSET_SECONDS=0 # Pas de décalage pour la première app
         depends_on:
           - logstash
         networks:
           - elk_net

       flask_app_2: # Nouvelle instance de Flask
         build: ./app # Utilise la même image
         container_name: flask_app_2
         ports:
           - "5002:8000" # Application Flask 2 accessible sur http://localhost:5002
         environment:
           - LOGSTASH_HOST=logstash
           - LOGSTASH_PORT=5000
           - APP_INSTANCE_ID=app2 # Identifiant pour cette instance
           - APP_TIMESTAMP_OFFSET_SECONDS=-3600 # Simule un décalage d'une heure en arrière
         depends_on:
           - logstash
         networks:
           - elk_net

     volumes:
       es_data: # Docker gère ce volume pour la persistance des données d'Elasticsearch

     networks:
       elk_net:
         driver: bridge


     


**Ensuite on crée le logstash**


     mkdir logstash

     cd logstash

     mkdir pipeline

     cd pipeline

     nano logstash.conf



     # logstash/pipeline/logstash.conf

     input {
       tcp {
         port => 5000
         codec => json_lines # On s'attend à recevoir des lignes JSON de Flask
       }
     }

     # La section filter est optionnelle ici, mais c'est là qu'on pourrait
     # parser des dates, ajouter/supprimer des champs, utiliser grok pour du texte non structuré, etc.
     # Si on voulait s'assurer que event_timestamp devienne le @timestamp principal:
     # filter {
     #   if [extra][event_timestamp] {
     #     date {
     #       match => [ "[extra][event_timestamp]", "ISO8601" ]
     #       target => "@timestamp"
     #     }
     #   }
     # }

     output {
       elasticsearch {
         hosts => ["http://elasticsearch:9200"] # Adresse du service Elasticsearch
         index => "flask-logs-%{+YYYY.MM.dd}"  # Nom de l'index dans Elasticsearch (quotidien)
       }
       # Pour le débogage, on peut aussi afficher les logs dans la console de Logstash
       # stdout { codec => rubydebug }
     }
     






**Crée le dossier app**

     mkdir app

     cd app

     nano Dockerfile

     FROM python:3.9-slim
     WORKDIR /app
     COPY requirements.txt .
     RUN pip install --no-cache-dir -r requirements.txt
     COPY . .
     EXPOSE 8000
     CMD ["python", "app.py"]




     nano requirements.txt

     python-logstash-async # Pour envoyer les logs à Logstash




     nano app.py

     import logging
     import os
     import time
     import random
     from datetime import datetime, timezone, timedelta
     from flask import Flask
     from logstash_async.handler import AsynchronousLogstashHandler

     app = Flask(__name__)

     # Configuration du logger pour envoyer à Logstash
     logstash_host = os.environ.get('LOGSTASH_HOST', 'localhost')
     logstash_port = int(os.environ.get('LOGSTASH_PORT', 5000))
     app_instance_id = os.environ.get('APP_INSTANCE_ID', 'unknown_flask_app')
     # Lire le décalage en secondes, par défaut 0
     timestamp_offset_seconds = int(os.environ.get('APP_TIMESTAMP_OFFSET_SECONDS', 0))


     # Créer un logger standard Python
     logger = logging.getLogger(f'flask-logstash-logger-{app_instance_id}')
     logger.setLevel(logging.INFO) # Capturer les logs à partir du niveau INFO

     # Ajouter le handler Logstash
     logstash_handler = AsynchronousLogstashHandler(
         host=logstash_host,
         port=logstash_port,
         database_path=None # Désactiver la mise en cache sur disque pour la simplicité
     )
     logger.addHandler(logstash_handler)

     def log_with_custom_fields(level, message, extra_fields=None):
         # Simuler une latence réseau avant l'envoi du log
         time.sleep(random.uniform(0, 2)) # Délai aléatoire entre 0 et 2 secondes

         # Générer le timestamp de l'événement par l'application
         # Appliquer le décalage simulé
         event_time_utc = datetime.now(timezone.utc) + timedelta(seconds=timestamp_offset_seconds)
            
         base_log_data = {
             'source_app': app_instance_id,
             'event_timestamp': event_time_utc.isoformat() # Format ISO8601 avec Z pour UTC
         }
         if extra_fields:
             base_log_data.update(extra_fields)
            
         if level == logging.INFO:
             logger.info(message, extra=base_log_data)
         elif level == logging.WARNING:
             logger.warning(message, extra=base_log_data)
         elif level == logging.ERROR:
             # exc_info=True ne peut pas être passé directement via 'extra', donc on le gère ici
             # Pour logger.error avec exc_info, il faut appeler logger.error directement.
             # Cette fonction helper est simplifiée pour l'exemple.
             # Pour une solution complète, il faudrait gérer exc_info séparément.
             logger.error(message, extra=base_log_data)
              # ... ajouter d'autres niveaux si nécessaire

     @app.route('/')
     def index():
         log_with_custom_fields(
             logging.INFO,
             "Page d'accueil visitée.",
             extra_fields={'client_ip': '127.0.0.1', 'endpoint': '/'}
         )
         return f"Hello from {app_instance_id}! Log INFO envoyé."

     @app.route('/action')
     def action():
         log_with_custom_fields(
             logging.WARNING,
             "Une action sensible a été déclenchée.",
             extra_fields={'user_id': 'dev_user', 'action_name': 'trigger_event'}
         )
         return f"Action effectuée par {app_instance_id}. Log WARNING envoyé."

     @app.route('/error')
     def error_route():
         try:
             x = 10 / 0
         except ZeroDivisionError as e:
             # Pour les erreurs avec traceback, il est préférable d'appeler logger.error directement
             # car exc_info doit être un argument de la méthode de logging.
             time.sleep(random.uniform(0, 2)) # Latence
             event_time_utc = datetime.now(timezone.utc) + timedelta(seconds=timestamp_offset_seconds)
             log_data = {
                 'source_app': app_instance_id,
                 'event_timestamp': event_time_utc.isoformat(),
                 'error_code': 'DIV_BY_ZERO',
                 'context': 'calculation_module'
             }
             logger.error(
                 f"Une erreur de division par zéro s'est produite: {str(e)}",
                 exc_info=True, # Ajoute automatiquement les informations de traceback
                 extra=log_data
             )
         return f"Erreur intentionnelle générée et loguée par {app_instance_id}.", 500

     if __name__ == '__main__':
         # Le log de démarrage n'utilisera pas la latence simulée ni le timestamp d'événement pour la simplicité
         startup_message = f"Application Flask {app_instance_id} (avec logs vers ELK) démarrée. Timestamp offset: {timestamp_offset_seconds}s."
         logger.info(startup_message, extra={'source_app': app_instance_id})
         print(startup_message) # Aussi sur la console pour le debug de docker-compose logs
         app.run(host='0.0.0.0', port=8000, debug=False)

     
**Démarrez les services :**

Vérifiez que vous avez suffisamment de ressources sur votre host (par exemple avec ‘htop’) et coupez les services que vous n’utilisez pas présentement.

Ça peut être utile de vous créer une swap, car vous n’en avez pas sur votre VPS et votre ram est très limité:



     sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress 
     sudo chmod 600 /swapfile 
     sudo mkswap /swapfile 
     sudo swapon /swapfile 
     echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab



**Puis, depuis la racine de elk-flask-exercice, exécutez :**


     export DOCKER_API_VERSION=1.41

     docker compose up -d --build







**Quelles sont les endpoints/routes disponibles au niveau des deux applications ?**

Les deux applications possèdent les trois mêmes routes définies dans app.py :

/ : Point d'entrée principal, il génère un log info

/action : Simule une activité utilisateur il génère un log WARNING

/error : Provoque une division par zéro il génère un log ERROR





**Les deux applications ne sont pas exactement similaires. Quelles sont les différences entre les deux?**

La différence réside dans les variables d'environnement injectées via le docker-compose.ym. L'une est identifiée comme app1, l'autre comme app2.

flask_app_2 simule une horloge désynchronisée avec un décalage d'une heure en arrière, contrairement à flask_app_1 qui est à l'heure réelle.





**Quels sont les logs générés par les applications Flask? Quel est leur format?**

Les logs applicatifs sont INFO, WARNING et ERROR.

Et le format est JSON.




**Regardez les configurations des trois containers ELK. Quel est le flux de données depuis les deux applications ? Où sont physiquement stockés les logs? Sur base des configurations des trois éléments de la stack, quel est, dans notre architecture, le rôle exact de chacun?**


Le flux de données les applications Flask envoient les logs en TCP sur le port 5000 vers Logstash, qui les transmet ensuite à Elasticsearch pour l'indexation.

Le stockage physique utilise des logs qui sont stockés dans le volume persistant es_data rattaché au conteneur Elasticsearch.


**Rôles :**

**Logstash** est un collecteur et "nettoyeur" (ingère et transforme le JSON).

**Elasticsearch** est un moteur de stockage et de recherche.

**Kiban**a est une interface de visualisation (permet d'explorer les logs).







**Info**

**Logs structurés, timestamps et sources multiples**

Elasticsearch fonctionne mieux avec des données structurées. Chaque “champ” dans le JSON (ex: @timestamp, level, message, extra.source_app, extra.event_timestamp) peut être indexé, donc utilisé comme index dans la DB afin d’augmenter les performances des requêtes.
Cela permet de faire :

des recherches ciblées, par ex : extra.source_app : "app2" and extra.user_id : "dev_user"
des aggrégations, par ex. : compter le nombre d’erreurs par extra.error_code.
des visualisations riches, dans Kibana.
Par ailleurs, notre app.py ajoute deux champs dans le JSON, avec le préfixe “extra” (qui indique des informations propres à l’application) :

extra.source_app pour identifier l’origine du log,
et extra.event_timestamp pour enregistrer le moment où l’événement s’est produit du point de vue de l’application (potentiellement affecté par la désynchronisation de l’horloge et avant la latence d’envoi simulée).
Lorsque le log est généré par l’application, il possède donc un premier timestamp extra.event_timestamp . A la réception de l’information en provenance d’un container Flask, Logstash va ajouter @timestamp, qui correspond au moment où il a reçu et traité le log.

Rôle de Logstash dans le Pipeline

Même si dans cet exercice notre logstash.conf est simple, Logstash est très puissant. Dans la section filter du fichier de config (actuellement commentée), on pourrait :

Parser des logs non structurés : Si Flask écrivait du texte simple à la place de données JSON, Logstash pourrait utiliser des patterns pour extraire des champs.
Enrichir les logs : Par exemple ajouter des informations basées sur l’IP source (géolocalisation), modifier des champs, ou encore en supprimer.
Normaliser les données : S’assurer que les timestamps sont dans le bon format, ou que les niveaux de sévérité sont cohérents entre différentes sources de logs. Par exemple, on pourrait configurer Logstash pour utiliser extra.event_timestamp comme @timestamp principal si on le jugeait plus pertinent (voir exemple commenté dans logstash.conf).
Logstash agit comme un ETL (Extract, Transform, Load) pour vos logs avant qu’ils n’atteignent Elasticsearch.












## **Partie 2 : Génération et visualisation des logs**

**Générez des logs : Ouvrez votre navigateur et visitez les URLs des deux applications Flask :**

Application 1 (pas de décalage d’horloge simulé) :

http://91.134.138.162:5001/

http://91.134.138.162:5001/action

http://91.134.138.162:5001/error



<img width="1313" height="198" alt="image" src="https://github.com/user-attachments/assets/35a79151-9f41-4cd7-80c9-d9e749f0906f" />

<img width="1446" height="155" alt="image" src="https://github.com/user-attachments/assets/afca3032-7ada-4743-bc5e-7bfc281e6fc2" />

<img width="1203" height="197" alt="image" src="https://github.com/user-attachments/assets/fbe10960-f74f-4f2d-b362-1bb1d7e46a07" />







**Application 2 (avec décalage d’horloge simulé d’une heure en arrière) :**

http://91.134.138.162:5002/

http://91.134.138.162:5002/action

http://91.134.138.162:5002/error 


<img width="1308" height="220" alt="image" src="https://github.com/user-attachments/assets/5bd38081-4a40-4e7e-a496-5ca3e3ed0bd1" />

<img width="1282" height="212" alt="image" src="https://github.com/user-attachments/assets/a30b69f1-54ee-4b95-b7a3-8a74cc779d72" />

<img width="1382" height="176" alt="image" src="https://github.com/user-attachments/assets/22e0b5a5-852d-4508-864d-e676e92d189d" />





**Accédez à Kibana : Ouvrez http://91.134.138.162:5601 dans votre navigateur.**

http://91.134.138.162:5601

Configurez un “Index Pattern” dans Kibana (première fois seulement) : Lorsque Logstash envoie des données à ElasticSearch, ce dernier les regroupe dans des “index”, qui sont des conteneurs de document JSON partageant une ou des caractéristiques communes (par ex. tous les logs d’une même journée). Pour pouvoir traiter ensemble une série d’index, Kibana utilise la notion d’Index Pattern. Nous allons créer un pattern afin de pouvoir exploiter les logs de nos deux containers Flask.
Cliquez sur le menu “hamburger” (☰) en haut à gauche, puis allez dans Management > Stack Management.
Sous Kibana, cliquez sur Index Patterns.
Cliquez sur Create index pattern.
Dans le champ “Index pattern name”, tapez flask-logs-* (cela correspond à l’index que nous avons défini dans logstash.conf).
Pour “Time field”, choisissez @timestamp (Logstash ajoute ce champ automatiquement et c’est généralement le plus fiable pour le tri chronologique général car il est centralisé).

**Cliquez sur Create index pattern.**

<img width="1765" height="671" alt="image" src="https://github.com/user-attachments/assets/61b98b1c-8681-4355-aff5-0be891e75594" />





**Visualisez les logs :**

Cliquez à nouveau sur le menu “hamburger” (☰).
Sous Analytics, cliquez sur Discover.
Vous devriez voir vos logs apparaître ! Si ce n’est pas le cas, vérifiez le sélecteur de plage de temps en haut à droite (ex: “Last 15 minutes”).
Ajoutez les colonnes extra.source_app et extra.event_timestamp à la vue pour faciliter la comparaison. Cliquez sur un nom de champ dans la liste “Available fields” à gauche, puis sur l’icône “+” qui apparaît.

<img width="1919" height="791" alt="image" src="https://github.com/user-attachments/assets/e37669bf-6b41-4b34-ad54-ad6a3c087810" />






**Exploration de Kibana :**

**Quels sont les valeurs des champs level, message, extra.source_app et du champ personnalisé extra.user_id ?**

Pour un log généré par la visite de la page, les valeurs observées sont :

level : INFO

message : Visite de la page action sur app1

extra.source_app : app1

extra.user_id : user123





**Cliquez sur un des documents de log pour l’étendre. En plus des champs de la question précédente, citez deux autres champs présents dans ce log, avec leurs valeurs.**

En ouvrant le détail du log, on peut voir :

extra.func_name : action_page 

extra.interpreter : /usr/local/bin/python 

(Alternative possible) : extra.logger_name : flask-logstash-logger-app1.





**Notez en particulier la valeur de @timestamp et extra.event_timestamp**

@timestamp : Apr 14, 2026 @ 18:25:58.432, C'est l'heure à laquelle le log a été indexé

Comme nous l'avons vu dans le fichier logstash.conf, la section filter est commentée (#). Par conséquent, extra.event_timestamp n'est pas transformé en champ de date reconnu par Kibana et reste une simple donnée textuelle ou vide, contrairement au @timestamp qui est le champ temporel de référence.



**Générez quelques logs depuis flask_app_1 (pas de décalage) puis immédiatement après, quelques logs depuis flask_app_2 (décalage d’une heure en arrière).**
**Dans Kibana Discover, triez les logs par @timestamp (le plus récent en premier).**

Observez l’ordre des logs des deux applications.
Maintenant, examinez attentivement les valeurs de @timestamp (heure de réception par Logstash) et extra.event_timestamp (heure de l’événement selon l’application) pour les logs de flask_app_2.

<img width="1911" height="822" alt="image" src="https://github.com/user-attachments/assets/0e79e007-b794-486e-b697-e3fc3e6ab8df" />



**Quelle différence majeure observez-vous entre ces deux timestamps pour flask_app_2 ?**
On observe un décalage d'environ une heure entre les deux valeurs :

@timestamp (généré par Logstash) indique l'heure réelle à laquelle le log a été reçu (ex: 18:25).

extra.event_timestamp (généré par l'application) affiche une heure située une heure plus tôt (ex: 17:25), car l'environnement de flask_app_2 a été configuré avec un décalage simulé de -3600 secondes dans le fichier docker-compose.yml.





**Si vous deviez reconstituer la séquence exacte des événements tels qu’ils se sont produits chronologiquement dans le monde réel, et que les horloges de vos serveurs applicatifs n’étaient pas parfaitement synchronisées (comme simulé ici), lequel de ces timestamps (@timestamp ou extra.event_timestamp) serait le plus trompeur si utilisé seul ? Pourquoi ?**

Le timestamp le plus trompeur serait extra.event_timestamp.

**Pourquoi ?** Parce qu'il reflète l'heure d'une horloge interne "fausse" ou mal réglée. Si on l'utilisait pour trier les logs, les actions de flask_app_2 sembleraient s'être déroulées bien avant celles de flask_app_1, alors qu'elles ont eu lieu au même moment. Le @timestamp de Logstash est ici plus fiable car il agit comme une horloge centrale unique pour tous les logs arrivants.

Expliquez brièvement pourquoi il est crucial que tous les serveurs d’un système distribué aient leurs horloges synchronisées (par exemple, en utilisant NTP - Network Time Protocol).

Il est crucial de synchroniser les horloges car, dans un système distribué, les événements sont corrélés. Sans synchronisation (via NTP) :

Il est impossible de déterminer la causalité (quel service a provoqué l'erreur en premier).

Le débogage devient complexe car les logs ne s'alignent pas chronologiquement.

Les mécanismes de sécurité (comme l'expiration des jetons d'authentification) peuvent échouer.





**Dans notre cas, quel timestamp devient alors le plus fiable pour retracer l’ordre des événements ?**

le timestamp le plus fiable devient extra.event_timestamp.

Une fois les horloges identiques partout, le timestamp généré à la source (par l'application) est le plus précis car il marque l'instant exact de l'événement, sans subir les délais de transmission réseau ou le temps de traitement de Logstash qui peuvent légèrement fausser le @timestamp.











## **Partie 3 : Filtrage et recherche dans Kibana**

Kibana utilise KQL (Kibana Query Language) dans sa barre de recherche (en haut de la page Discover).

Filtrer par niveau : level : "ERROR" .

Filtrer par champ personnalisé : extra.error_code : "DIV_BY_ZERO" (les champs de extra sont imbriqués).

Filtrer par source applicative : extra.source_app : "app2"

Filtrer par texte dans le message : message : "Page d'accueil" (recherche de phrase exacte) ou message : Page d'accueil (recherche des mots).

Combiner : extra.source_app : "app1" and level : "ERROR" and extra.context : "calculation_module"





**Isoler toutes les erreurs**

level : "ERROR"

<img width="1897" height="580" alt="image" src="https://github.com/user-attachments/assets/abc1a2d8-eda8-42aa-bf71-6222a642699b" />


**Trouver un bug spécifique**

extra.error_code : "DIV_BY_ZERO"

<img width="1903" height="585" alt="image" src="https://github.com/user-attachments/assets/16472c77-913a-4d73-afc8-82f6d920910a" />


**Voir les logs d'un seul serveur**

extra.source_app : "app2"

<img width="1886" height="585" alt="image" src="https://github.com/user-attachments/assets/5482c5d2-b644-4dfe-a609-ed40b35031be" />




**Quelle requête KQL utiliseriez-vous dans Kibana pour afficher uniquement les messages de niveau WARNING de flask_app_2 qui contiennent la chaîne de caractères sensible dans le champ message ?**

extra.source_app : "app2" and level : "WARNING" and message : "sensible"

<img width="1896" height="565" alt="image" src="https://github.com/user-attachments/assets/09c2e7a6-339e-4b93-b27b-b548d201d32c" />




**Quel est le principal avantage de stocker les logs dans Elasticsearch (par rapport à des fichiers texte sur chaque serveur) lorsque vous devez rechercher des erreurs spécifiques qui se sont produites sur plusieurs jours et sur plusieurs applications différentes (comme flask_app_1 et flask_app_2) ?**


**Centralisation :** On ne fouille plus manuellement les fichiers sur chaque serveur via SSH ; tous les logs de app1 et app2 sont regroupés au même endroit.

**Vitesse :** Contrairement à un grep sur du texte brut qui est très lent sur plusieurs jours, Elasticsearch utilise un index inversé qui permet de retrouver une erreur parmi des millions de logs en quelques millisecondes.

**Filtrage :** Comme on stocke des objets JSON, on peut cibler précisément une application, un niveau d'erreur ou un utilisateur spécifique sans avoir à lire des lignes inutiles.














## **Synchronisation des horloges et NTP**

Dans cette architecture, le décalage temporel a été forcé pour les besoins de la démo. Dans une situation réelle, ce décalage peut se produire pour plusieurs raisons : désynchronisation des horloges, problème de configuration de fuseau horaire, …. Cela impacte plusieurs aspects : l’analyse des logs devient compliquée puisqu’il est difficile de corréler les événements. La gestion des certificats TLS ou les systèmes d’authentification, qui ont besoin de validation temporelle, peuvent également être impactés, avec des conséquences importantes sur le fonctionnement de l’infrastructure.
Pour synchroniser les machines d’une infrastructure, il faut en pratique travailler sur deux dimensions :

l’heure système, qui peut être synchronisée via NTP (voir ci-dessous). Il s’agit de l’heure “brute”, dite UTC (Temps Universel Coordonné).
la configuration du fuseau horaire, donc le décalage par rapport au temps UTC.
Le protocole NTP (Network Time Protocol) est un standard réseau conçu pour synchroniser l’heure des ordinateurs et des appareils sur un réseau avec une grande précision, souvent de l’ordre de la milliseconde. Il fonctionne selon une architecture hiérarchique où les clients se synchronisent avec des serveurs de référence (stratum 1) connectés à des sources d’heure atomique, qui eux-mêmes peuvent servir de références pour des serveurs de niveau inférieur. NTP compense intelligemment la latence réseau et les variations de fréquence des horloges pour maintenir une cohérence temporelle stable.

Déployer un serveur NTP local garantit que tous les services de l’infrastructure partagent une source de temps unique accessible avec une latence quasi nulle, éliminant les dérives causées par la durée des échanges vers les serveurs NTP sur internet.











**Dans le cas de containers Docker qui partagent le noyau du même hôte, qu’en est-il de cette problématique de synchronisation ?**

La problématique est inexistante ou minimale. Les containers Docker ne possèdent pas d'horloge matérielle propre ; ils lisent directement l'heure du noyau (kernel) de la machine hôte. Si l'hôte est à l'heure, tous les containers le sont automatiquement. Il est impossible de modifier l'heure à l'intérieur d'un container sans que cela ne change l'heure de l'hôte.




**Même question dans le cas de containers appartenant à une stack Docker Swarm tournant sur plusieurs noeuds.**

Les containers sont répartis sur plusieurs VPS différents, chaque hôte possède sa propre horloge interne. Si les horloges des nœuds dérivent (même de quelques secondes), cela fausse la chronologie des logs, invalide les jetons d'authentification (TTL) et peut corrompre la cohérence des bases de données distribuées.




**Et enfin, qu’en est-il de machines virtuelles et de leur hyperviseur?**

Les VM simulent un matériel complet, incluant une horloge RTC virtuelle. Elles sont sujettes au "Clock Drift" (dérive temporelle) car l'émulation de l'horloge peut être ralentie par la charge CPU de l'hyperviseur.

La synchronisation se fait de deux manières :

Via les outils de l'invité qui recalent périodiquement la VM sur l'heure de l'hyperviseur.

Via un client NTP interne à la VM qui communique avec une source de temps externe.




**Comment pourriez-vous assurer la synchronisation temporelle dans :**

**l’infrastructure des TPs 4 à 7**

Ces TPs traitent de services publics (DNS, Web, Mail). La synchronisation est essentielle pour la validité des certificats SSL/TLS (HTTPS) et la vérification des signatures (DKIM/SPF pour le mail).

Configurer le service systemd-timesyncd ou chrony sur chaque serveur pour qu'il se synchronise sur des serveurs NTP publics fiables

**l’infrastructure des TPs 8 et 9**

Ces TPs introduisent la Haute Disponibilité et les Microservices. Ici, la synchronisation garantit que les messages dans le Message Broker (TP9) arrivent dans le bon ordre et que l'équilibrage de charge reste cohérent.

Utiliser une source de temps commune pour tous les nœuds de l'infrastructure (le cluster Swarm). On utilise souvent un serveur NTP local au réseau pour réduire la latence, qui lui-même se synchronise sur une horloge.






## **Fin de l’exercice**

Vous avez maintenant deux applications Flask qui envoient leurs logs à une stack Elastic complète, et vous savez comment les visualiser et les interroger basiquement dans Kibana. Vous avez également exploré l’importance des timestamps et de la synchronisation des horloges.

**Pour arrêter et supprimer les conteneurs, les volumes et les réseaux :**

     docker-compose down -v

















## **Recap :** 

**Centralisation des logs (Stack ELK)**

L'objectif est de ne plus avoir à se connecter sur chaque serveur pour lire des fichiers textes. On crée un cerveau central qui aspire, trie et affiche les logs de toute l'infrastructure.

**Centraliser :** Regrouper les logs de app1 et app2 au même endroit.

**Surveiller :** Voir en temps réel les erreurs (404, 500, crash).

**Corréler :** Comprendre l'ordre des événements, même si les serveurs n'ont pas la même heure (importance du NTP).

**Préparation du VPS**

La stack ELK est très gourmande en mémoire vive (RAM). Sans swap, le VPS risque de planter.
```
# 1. Créer un fichier swap de 2 Go
sudo dd if=/dev/zero of=/swapfile bs=1M count=2048 status=progress
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 2. Créer le dossier du projet
mkdir elk-flask-exercice && cd elk-flask-exercice
```

**Configuration (Les 3 piliers)**

**Le Docker-Compose**

Il définit les 5 services : Elasticsearch (la base de données), Logstash (le trieur), Kibana (l'interface), et 2 Apps Flask qui génèrent les logs.

**Le Pipeline Logstash (logstash.conf)**

C'est ici qu'on définit comment on reçoit les logs.
```
# Fichier : logstash/pipeline/logstash.conf
input {
  tcp { port => 5000 codec => json_lines } # Flask envoie du JSON ici
}
output {
  elasticsearch { 
    hosts => ["http://elasticsearch:9200"] 
    index => "flask-logs-%{+YYYY.MM.dd}" # Un index par jour
  }
}
```
**3. L'application Flask (app.py)**
Elle utilise AsynchronousLogstashHandler pour envoyer les logs en arrière-plan vers le port 5000 du conteneur Logstash.

Commandes pour tout lancer
# Lancer l'infrastructure (build obligatoire pour l'app Flask)
export DOCKER_API_VERSION=1.41
docker compose up -d --build

# Vérifier que tout tourne (ES met du temps à démarrer)
docker ps

**Validation et Recherche (Kibana)**

Une fois lancé, sur http://<_IP>:5601.

Créer l'Index Pattern :  dans Stack Management > Index Patterns et crée flask-logs-*.

Découvrir (Discover) : C'est ici les logs.

**Requêtes KQL :**

Filtrer les erreurs : level : "ERROR"

Isoler une application : extra.source_app : "app2"


**Le point sur le temps (NTP)**

Le TP simule un décalage d'une heure sur app2.

**Le problème :** Si les horloges ne sont pas synchronisées via NTP, les logs s'affichent dans le désordre. On ne peut pas savoir quel service a fait planter l'autre.

**La solution :** NTP garantit que tous les nœuds (Docker Swarm, VMs) partagent la même heure atomique.


**Nettoyage pour arreter**

      docker compose down -v

