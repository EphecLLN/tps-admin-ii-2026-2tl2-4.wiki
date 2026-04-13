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

Créez le répertoire principal elk-flask-exercice.