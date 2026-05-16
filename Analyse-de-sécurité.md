# **Analyse de sécurité**

**Groupe :** 2T2-4  
**Composition du groupe :** Timothee, Oumou, William  
**Date :** 1 mai 2026  

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).  
**Modele d'IA :**
- Chat GPT
- Gemini
- Reverso

**Utilisation :**
- Vérification d'orthographe.
- Aide pour trouver des mot clés pour certaines réponsse.
- Aide pour la réalisation de tableau en markdown
---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

*Insérez ici votre schéma réseau clair et complet. Le schéma doit utiliser les conventions habituelles et identifier :*
 
<img width="2076" height="500" alt="IMG_3770" src="https://github.com/user-attachments/assets/9bb40c11-7990-441c-b1e7-a0e3af94e2ea" />

<img width="1327" height="119" alt="image" src="https://github.com/user-attachments/assets/0099f1ca-2bf9-409c-8328-63eb2f32c843" />




### 1.2. Justification du schéma

**Expliquez vos choix architecturaux. Pourquoi cette segmentation ? Pourquoi ces adresses IP ? Vous pouvez déjà faire le lien avec l'analyse de sécurité qui vient après.**

Nous avons choisit d’utiliser la segmentation avec le réseau interne de docker qui permet d’isoler les conteneurs. L’application est découpée selon diffèrent rôle : back-end, front-end.

Le swarm est configuré avec 3 manager (3vps). le manager 1 avec l ip 91.134.138.162 puis les deux autres vps servent de réplication manager 2 91.134.137.17 et manager 3 avec 91.134.137.241. Le but est de repartir le trafic entre les vps, et d’avoir toujours un vps actif si l’un deux tombe en panne, c’est le principe de haute disponibilité.

Pour la sécurité, nous avons utilisé le par feu UFW par défaut qui permet de tout bloquer depuis l’extérieur sauf le port 80 que nous utilisons pour le web. Cela permet que la abse de données ne soit jamais exposé sur internet.







### 2.3. Identification et description des flux

*Listez et décrivez tous les flux de données qui circulent dans l'architecture. Vous pouvez pour cela utiliser un tableau tel que celui ci-dessous.  
Une représentation des flux sous forme de flèches par dessus le schéma réseau est également nécessaire.*  

| Source        | Destination   | Protocole | Port | Sens    | Justification              |
| ------------- | ------------- | --------- | ---- | ------- | -------------------------- |
| Client Web    | Reverse Proxy | HTTPS     | 443  | Entrant | Accès utilisateur sécurisé |
| Reverse Proxy | Front-end     | HTTP      | 80   | Interne | Distribution du trafic     |
| Front-end     | API Auth      | HTTP      | 8080 | Interne | Authentification           |
| Front-end     | API Toys      | HTTP      | 8080 | Interne | Catalogue                  |
| API Toys      | MySQL         | TCP       | 3306 | Interne | Accès DB                   |
| API Auth      | MySQL         | TCP       | 3306 | Interne | Auth users                 |
| API Heavy     | RabbitMQ      | TCP       | 5672 | Interne | File de tâches             |
| Worker        | RabbitMQ      | TCP       | 5672 | Interne | Consommation               |
| Worker        | Redis         | TCP       | 6379 | Interne | Cache                      |
| API           | Redis         | TCP       | 6379 | Interne | Optimisation               |








### 2.4. Analyse  des Flux

###  *Analysez ces flux sous l'angle de la sécurité.*

## - *Quels flux sont nécessaires et pourquoi ?*

Les flux de communication dans l’architecture sont essentiels au bon fonctionnement du système.
* HTTPS : 
Le flux HTTPS est obligatoire car il représente l’entrée principale des utilisateurs vers l’application. Il permet l’accès sécurisé au site web via Internet , Il protège les données sensibles (login, commandes) .

* Flux Front-end → APIs : 
Ces flux sont nécessaires car ils assurent la logique métier de l’application.

* APIs ↔ Base de données (MySQL) : 
il permet de stocker les utilisateurs.

*  API / Worker ↔ RabbitMQ : 
 ce flux permet  d’éviter de bloquer l’application , d’améliorer la performance , de gérer des traitements lourds en arrière-plan.

*  APIs / Frontend ↔ Redis : 
Ce flux améliore fortement les performances du système.


## - *Quels flux ont été bloqués ou restreints pour réduire la surface d'attaque (principe du moindre privilège) ?*

Afin de réduire la surface d’attaque, plusieurs flux ont été volontairement bloqués :

* Accès direct Internet → MySQL : 
Comme MySQL contient des données sensibles ,aucun accès externe n’est autorisé pour éviter les fuites de données ou attaques directes.

* Accès direct Internet → Redis : 
 pour éviter la lecture ou modification de données temporaires critiques.

* Accès direct Internet → RabbitMQ : 
pour empêcher l’envoi de messages malveillants.

* Accès direct Internet → APIs internes :
 pour centraliser le contrôle et filtrer les requêtes.


## - *Comment assurez-vous l'intégrité et la confidentialité de ces flux ?*

La sécurité des flux repose sur plusieurs mécanismes complémentaires :

Toutes les communications externes passent par HTTPS pour la confidentialité.
Les services communiquent via un réseau interne Docker Swarm qui est non accessible depuis l’extérieur.
Les APIs nécessitent des tokens et l’accès est contrôlé par l’API Auth pour  que seuls les utilisateurs autorisés accèdent aux services.
seuls certains ports sont ouverts pour réduire de la surface d’attaque.

---








## 3. Analyse de Sécurité

### 3.1. Identification des Biens

**Listez les actifs critiques de l'infrastructure WoodyToys (serveurs, bases de données, données utilisateurs, code source, etc.), et expliquez brièvement en quoi ils sont importants à protéger**


**Actif 1 : La base de données** 

Le conteneur db stocke les informations des clients et le catalogue des jouet wooditoy. C’est un point critique car les données ne doivent pas être volé lors d’une fuite de données.


**Actif 2 : Les serveurs VPS**

Il y a 3 machines vps, qui agissent comme 3 managers qui exécute docker avec les différents conteneurs repartis entre elles. Cela permet donc que si un vps est cassé que les autres prennent le relais automatiquement.


**Actif 3 : Le nom de domaine http://www.l2-4.ephec-ti.be**

Le nom de domaine et le DNS permet de liée une IP est une adresse plus facile à retenir. Le risque et qu’un pirate prennent le control de nom de domaine et le redirige vers un autre site.








### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Mise en place de Backup                                              |
| 2   | Base de données | Entrées utilisateurs non validées         | Injections SQL            | Moyen       | Faible (pas d'information critique dans la DB) | Moyen                | Sécurisation des champs d'input                               |
| 3   | Serveur         | Accès non limité depuis le réseau interne | Intrusion dans le système | moyenne     | Fort                                           | Elevé                | Sécurisation des VPS et isolation des services |
| 4 | Serveur | Perte d'une machine hote | Plus d'accès au VPS manager | moyenne | Faible (container "autonome") | Faible | Donner l'acces de tout les VPS à tout le groupe |
| 5 | Serveur | Attaque par déni de service | Déni de service | Faible | Faible (OVH protège nos VPS) | Faible | Augmenter les réplicas des nos container et ajouter des managers |
| 6 | Serveur | Erreur humaine | Perte de l'infrastructure | Faible | Elevé | Moyenne | Mise en place de ficher / scripts de configurations pour tout rétablir rapidement |








### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**

`*Sur base de vos risques priorisés et en tenant compte d'un budget limité (PME), choisissez, parmi les contre-mesures, celles qu'il est raisonnable de mettre en place.  `


Dans un contexte de PME, seules les mesures les plus importantes ont été retenues :

**Firewall strict : ** seul le port 443 (HTTPS) est accessible depuis Internet, les autres services (DB, Redis, RabbitMQ) sont internes

**HTTPS (TLS) :** sécurisation des échanges entre client et serveur

**Backups réguliers :** sauvegarde automatique de la base de données hors site

**Validation des entrées :** protection contre les injections SQL

**Isolation Docker (overlay network) :** limitation des communications entre services

**Authentification API :** accès sécurisé via tokens

**Docker Swarm:** redémarrage automatique et répartition des services

``**Risques résiduels  :**``

`*Quels sont les risques qui ne seront pas couvert par des contre-mesures?  En quoi est-ce acceptable?`

Certains risques restent présents mais acceptables pour une PME car leur probabilité est faible,leur impact est limité et le coût pour les éliminer complètement serait trop élevé :

Panne totale des VPS : faible probabilité, coût élevé à éviter

Attaques zero-day : imprévisibles, limitées par les mises à jour

Erreurs humaines : compensées par les backups

Compromission DNS : risque faible mais existant

---







## 4. Monitoring et maintenance

**Quels outils et processus seront utilisés pour surveiller l'infrastructure ?**

Pour surveiller l’infrastructure Docker on peut utiliser Prometheus pour récolter les données comme l’utilisation de la ram etc. Et avec Grafan on peut afficher les données sous forme de graphique . Nous pourrions aussi utiliser cAdvisor qui est un outil développer par google qui s’adapte sur docker pour analyser l’utilisation des ressources.


**Comment être prévenus en cas de problème?**

Pour être prévenu en cas de problème, on peut configurer Prometheus avec des règles qui permettent, s’il y a un pb sur un serveur d’envoyer une notification par mail aux admin.


**Comment s'assurer que les contre-mesures sont toujours fonctionnelles ?**

Pour s’assurer que les contres mesure soit toujours fonctionnelles ont peut faire des « stress test » avec Locust pour simuler plusieurs utilisateurs en même temps qui accède au même site. Cela permet de vérifier que le swarm effectue bien son travail de répartition. Ont peu aussi consulter régulièrement les logs du reverse proxy. Enfin on peut aussi crée des sauvegardes et la restaure une fois par mois pour être sur qu’elle fonctionne

---








## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

**Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?**

L’entreprise maintien son services en ligne de vente en cas de perturbation avec plusieurs méthodes :

La haute disponibilité qui est compoosé de 3 serveurs, qui ont pour effet que si un serveur tombe en panne, les autres prennent le relais. 

Le reverse proxy permet quant à lui de repartir les clients sur les diffèrent serveur pour ne pas encombrer un serveur en particulier. 

Enfin la base de données redémarre automatiquement en cas de pb sans perdre les données.





### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*

- **Objectifs :**  
  - **RTO (Recovery Time Objective) :**  
Le temps nécessaire pour tout rétablir devrait tourner dans les alentours de 15 / 30 minutes.  
Grâce au Docker Swarm, le système devrait se rétablir tout seul grâce aux autres deux. Mais dans le cas d'un problème plus important, il est nécessaire de prévoir un peu plus de temps. Si le problème provient directement du swarm, il faudra alors une intervention humaine qui prendra plus de temps. 

  - **RPO (Recovery Point Objective) :**  
24h me semble suffisant, étant donné que nous sommes dans une petite entreprise, nous pouvons donc nous permettre de ne pas faire de backup très souvent.

- **Stratégie de sauvegarde :**  
Nous mettons tous nos fichiers de configuration dans des wikis GitHub, ce qui nous permet de très facilement les remettre en place. En plus des fichiers de configuration, tout est sauvegardé dans notre repository, ce qui nous permet de pouvoir facilement apporter des modifications ou revenir à un état précédent depuis n'importe quel VPS.  
Nous pouvons aussi faire des backups de la DB (toutes les 24h pour respecter le RPO)

- **Procédure de reprise :**  
La première chose à faire est d'identifier le problème pour l'isoler et éviter qu'il touche d'autres parties de l'infrastructure. Pour trouver la source de l'attaque, nous pouvons regarder les logs.  
Une fois la menace isolée, nous pouvons regarder l'état des sauvegardes pour relancer le tout et récupérer les sauvegardes.  
Ensuite, nous devons vérifier que tout a bien retrouvé son état d'origine et que le même problème ne risque plus d'arriver.