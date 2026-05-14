## **TP9 : Microservices et Message Broker**

**Introduction**

Jusqu’ici, nous avons vu des techniques pour rendre notre infrastructure plus robuste aux pannes (en rajoutant de la redondance notamment) et capable de traiter plus de trafic (en rajoutant de la cache, un CDN, un load balancer, … ). Maintenant, nous allons nous attarder sur la “scalabilité” de notre application en adoptant une structure de micro-services. Nous allons aussi mettre en place un Message Broker pour permettre une communication asynchrone entre les différents (micro) services. Notez que les techniques peuvent parfois être les même entre les différentes problématiques (haute disponibilité, haute performance et haute scalabilité), ce qui est tout à fait normal étant donné qu’elles sont fortement liées.

La haute scalabilité est la capacité d’un système à s’adapter à une augmentation ou une diminution de la demande en ressources de manière fluide et efficace. Cela signifie que le système peut gérer un plus grand nombre d’utilisateurs, de transactions ou de données sans compromettre les performances ou la disponibilité.

Nous allons continuer sur la stack présentée au précédent TP sur [cette page github](https://github.com/xavier-dubruille/woodytoys) , combinée à ce qui a été rajouté lors du TP précédent (Cache et CDN).



## **1. Microservices**

Nous avons vu au TP précédent que ‘scaler’ le container API permettait d’optimiser certaines fonctionnalités posant des problèmes de performances. Cette approche peut être optimisée de manière à “scaler” spécifiquement les points problématiques. L’architecture en “micro-services” permet justement cette optimisation fine en divisant une application de sorte que chaque fonctionnalité soit prise en charge par un serveur (ou container) dédié.

Les micro-services étant découplés et indépendants, il est possible de les “scaler” individuellement en fonction de leur charge respective. Cela permet d’allouer des ressources de manière plus précise et efficace aux services les plus sollicités, sans gaspiller des ressources pour les services moins utilisés.

Par exemple, dans notre application, si on dédie un micro-service à la fonctionnalité “heavy computation”, il est possible de scaler uniquement cette partie précise, sans avoir besoin de scaler également les fonctionnalités moins gourmandes.

Vous allez mettre en place une division de l’application “Woodytoys” en différents micro-services. Rappelez-vous que cette découpe doit se baser sur les fonctionnalités. Les routes des endpoints devraient vous guider dans cetteétape.

Dans l’idéal, il faudrait diviser le code de l’API et créer une image dédiée pour chaque micro-service. Pour des raisons de simplicité, dans le cadre de ce TP, nous nous contenterons d’utiliser l’image de l’API originale pour chaque micro-service. La répartition des requêtes se fera au niveau du Reverse Proxy qui transférera les requêtes au container ad-hoc selon le endpoint sollicité. Même si chaque container contient le code pour toutes les routes, il ne s’occupera que de celles qui lui sont attribuées.


**En pratique :**

Modifiez votre docker-compose.yaml pour ne plus avoir une seule API, mais un ensemble de micro-services, chacun étant dédié à une fonctionnalité / un groupe de endpoints.

Editez la configuration de votre nginx pour qu’il effectue le routage vers les containers “API/Flask” adéquats, en fonction du endpoint. Vous trouverez ci-dessous un exemple de configuration nginx sur lequel vous pouvez vous baser.

Réfléchissez à un “scaling” de chaque microservice indépendamment des autres. Quels endpoints pourraient être les plus sollicités ou les plus lents ?

Vérifiez expérimentalement que les endpoints sont à présent indépendant les uns des autres. Consignez vos observations sur le wiki.

<img width="975" height="498" alt="image" src="https://github.com/user-attachments/assets/b33b4419-b167-4f19-b18a-db99f1a7efe2" />

     Woody microservices
         server {
             listen 80;
             server_name api.example.com;

             # Redirection des endpoints /api/users/* vers le service d'authentification
             location /api/users {
                 proxy_pass http://auth-service:8082;
                 proxy_set_header Host $host;
             }

             # Configuration par défaut pour les autres requêtes
             location / {
                 root /var/www/html;
                 index index.html index.htm;
             }
         }

Exemple de redirection de endpoint dans nginx

Bien que les microservices présentent de nombreux avantages en matière de scalabilité, il est important de noter qu’ils ne constituent pas une solution miracle. La migration vers une architecture de microservices implique une planification, une conception et une mise en œuvre soigneuses. De plus, cela rajoute une complexité de gestion qui n’est parfois pas nécessaire.


**On commence par mettre à Mise à jour le docker compose**

     nano docker-compose.yml

     version: "3.9"

     services:
       db:
         image: timo62559/woody_database:latest
         environment:
           - MYSQL_DATABASE=woody
           - MYSQL_ROOT_PASSWORD=pass
         deploy:
           replicas: 1

       # --- VOS MICRO-SERVICES (Remplacent l'ancienne 'api' unique) ---
       api-auth:
         image: timo62559/woody_api:latest
         deploy:
           replicas: 1

       api-toys:
         image: timo62559/woody_api:latest
         deploy:
           replicas: 1

       api-heavy:
         image: timo62559/woody_api:latest
         deploy:
          replicas: 1
       # ---------------------------------------------------------------

       front:
         image: timo62559/woody_front:latest
         deploy:
           replicas: 3

       reverse:
         image: timo62559/woody_rp:latest
         ports:
           - "80:80"
         deploy:
           replicas: 1
        volumes:
           - ./reverse-proxy/default.conf:/etc/nginx/conf.d/default.conf

       redis:
         image: redis:alpine
         deploy:
           replicas: 1
           placement:
             constraints: [node.role == manager]

**Revere proxy maj**

     nano services/reverse-proxy/default.conf


     server {
       listen 8080;

       # 1. Routage vers le micro-service d'authentification
       location /api/users {
         proxy_pass http://api-auth:5000;
       }

       # 2. Routage vers le micro-service du catalogue (jouets)
       location /api/toys {
         proxy_pass http://api-toys:5000;
       }

       # 3. Routage vers le micro-service des calculs lourds
       location /api/heavy {
         proxy_pass http://api-heavy:5000;
       }

       # --- Configuration par défaut pour le front-end (Inchangée) ---
       location / {
         proxy_pass http://front:80;

         # This limit has to stay because it's used to simulate a high traffic situation
         limit_rate 300k;
       }
     }


**On redémare**

     DOCKER_API_VERSION=1.41 docker compose up -d --build

     docker-compose up -d --build

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services

     # Reconstruire et relancer les conteneurs
     docker compose up -d --build


**On change le default.conf**

     nano ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/reverse-proxy/default.conf

     server {
       listen 8080;

       # 1. Routage vers le micro-service du catalogue
       location /api/products {
         proxy_pass http://api-toys:5000;
       }

       # 2. Routage vers le micro-service des calculs lourds
       location /api/misc/heavy {
         proxy_pass http://api-heavy:5000;
       }

       # 3. Routage vers le 3ème micro-service (Commandes)
       location /api/orders {
         proxy_pass http://api-auth:5000;
       }

       # Configuration par défaut pour le front-end
       location / {
         proxy_pass http://front:80;
         limit_rate 300k;
       }
     }


     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services
     DOCKER_API_VERSION=1.41 docker compose up -d --build


**On teste avec la commande curl**

     curl -I http://localhost/api/products

<img width="1055" height="182" alt="image" src="https://github.com/user-attachments/assets/66d20196-e086-4fd3-8437-034f69faaef6" />


**Réfléchissez à un “scaling” de chaque microservice indépendamment. Quels endpoints pourraient être sollicités ou lents ?**

L'endpoint /api/products est le plus sollicité par le trafic utilisateur, tandis que /api/misc/heavy est structurellement le plus lent. Grâce aux microservices, on peut scaler horizontalement le front pour le trafic, et multiplier uniquement les workers pour traiter les tâches lourdes sans ralentir le reste du système.

**Vérifiez expérimentalement que les endpoints sont à présent indépendants les uns des autres.**

En lançant plusieurs requêtes sur /api/misc/heavy, on observe que le serveur répond instantanément (202) et que l'accès à /api/products reste immédiat (200 OK). Cette isolation prouve que la saturation du worker asynchrone n'impacte plus la disponibilité des autres microservices, contrairement à une architecture monolithique.










## **2. Communication Asynchrone**

Dans le contexte des micro-services et de la haute scalabilité, la communication asynchrone (entre les services) joue un rôle crucial.  La communication asynchrone est un mode d’échange de messages où l’émetteur ne bloque pas son exécution en attendant une réponse immédiate.

Dans une architecture de microservices, cela implique généralement l’utilisation d’une file d’attente (queue) ou d’un bus d’événements : l’émetteur dépose le message dans la file et continue son traitement, tandis qu’un service récepteur (consommateur) traitera la demande plus tard. Cette approche permet de découpler les services, d’améliorer la tolérance aux pannes et de gérer les pics de charge sans bloquer l’ensemble du système.

Dans le cadre de ce TP, nous allons utiliser RabbitMQ, qui est un service de messagerie (Message Broker) basé sur des files d’attente : des (micro)services peuvent envoyer des messages dans une file d’attente, et d’autres services peuvent lire ces messages et les prendre en charge.

Ce système (RabbitMQ ou autre) permet de :

Découpler vos services: vos micro-services deviennent donc plus indépendants.
De rendre votre système plus résilient : si l’un des services lâche, votre application peut continuer.
De gérer les pics (temporaire) de demande : un pic remplit juste la file d’attente sans ‘noyer’ le système.
D’avoir une scalabilité indépendante : Par exemple un service peut remplir la file et 10 autres peuvent en traiter les messages.

<img width="804" height="427" alt="image" src="https://github.com/user-attachments/assets/e49b7da3-6695-4f4f-bdfe-addd0e93839e" />



Identifiez, dans les bottlenecks vus précédemment, ceux qui pourraient être améliorés grâce à un Message Broker (il y a des indices dans le code) : certaines parties du code sont lentes et bloquantes, il serait intéressant de les confier à un processus ou un service séparé (ex : container Python).
Mettez en place un Message Broker RabbitMQ, et mesurez le gain en performance. Pour cela, vous devrez :
Ajouter un container RabbitMQ, qui jouera le rôle de file d’attente

Modifier le code “producteur de message” pour qu’il envoie un message au lieu d’appeler la fonction lourde qu’on souhaite découpler du code principal.

Ajouter un ou plusieurs containers “consommateur”, dont le rôle sera de surveiller la file d’attente. Á la réception d’un message, le consommateur exécute la fonction “lente”. (Note : ces containers auront besoin de la librairie “woody.py” disponible dans le code de l’API).

Validez votre implémentation : est-ce que l’utilisateur perçoit le gain en performance? Est-ce que l’opération “lente” est toujours correctement effectuée? Et est-ce que ce système tient la montée en charge? Documentez vos observations sur votre wiki.

N’hésitez pas à prendre connaissance de ce tutoriel RabbitMQ : [‘Hello World’ officiel en python](https://www.rabbitmq.com/tutorials/tutorial-one-python)

Si ca ne marche pas ou que RabbitMQ ne vous inspire pas, vous pouvez utiliser Mousquitto (si vous aimez le MQTT) ou Redis ou …


**Le Fichier API**

Ce fichier reçoit la requête HTTP et dépose le message dans la file d'attente.

     nano  ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/api/main.py

     import pika
     import redis
     import time
     from flask import Flask, request

     app = Flask(__name__)
     # Connexion à Redis pour le cache
     redis_db = redis.Redis(host='redis', port=6379, db=0)

     @app.route('/api/misc/heavy', methods=['GET'])
     def get_heavy():
         name = request.args.get('name') or "test"
    
         # 1. On vérifie si le résultat est déjà dans le cache Redis
         cached = redis_db.get(name)
         if cached:
             return f"(CACHE) {name}: {cached.decode()}"

         # 2. Tentative d'envoi du message à RabbitMQ
         try:
             # On ouvre la connexion
             connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
             channel = connection.channel()
        
             # On déclare la file d'attente
             channel.queue_declare(queue='task_queue', durable=True)
        
             # On publie le message
             channel.basic_publish(
                 exchange='',
                 routing_key='task_queue',
                 body=name,
                 properties=pika.BasicProperties(delivery_mode=2) # Message persistant
             )
             connection.close()
        
             # RÉPONSE IMMÉDIATE (Asynchrone)
             return f"Demande pour {name} envoyée au worker !", 202
        
         except Exception as e:
             return f"Erreur de communication avec le broker : {str(e)}", 500

     if __name__ == "__main__":
         # Petit délai pour laisser les autres services démarrer
         time.sleep(5)
         app.run(host='0.0.0.0', port=5000)



**2. Le Fichier Worker**

Ce fichier tourne en arrière-plan, récupère les messages et fait le travail.

     nano ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/worker/worker.py

     import pika
     import redis
     import time
     import woody # Import de la logique métier Woodytoys

     # Connexion au cache Redis
     redis_db = redis.Redis(host='redis', port=6379, db=0)

     print(" [*] L'ouvrier attend que RabbitMQ soit prêt...")

     # Boucle pour attendre que RabbitMQ soit totalement démarré
     while True:
         try:
             connection = pika.BlockingConnection(pika.ConnectionParameters(host='rabbitmq'))
             break
         except:
             time.sleep(3)

     channel = connection.channel()
     channel.queue_declare(queue='task_queue', durable=True)

     def callback(ch, method, properties, body):
         name = body.decode()
         print(f" [x] Début du calcul lourd pour : {name}")
    
         # Simulation du calcul lourd via la librairie woody
         result = woody.make_some_heavy_computation(name)
    
         # Stockage du résultat dans Redis (expire après 60 sec)
         redis_db.setex(name, 60, result)
    
         print(f" [x] Calcul terminé et mis en cache pour {name}")
    
         # On confirme à RabbitMQ que le message est traité
         ch.basic_ack(delivery_tag=method.delivery_tag)

     # Un seul message à la fois par worker
     channel.basic_qos(prefetch_count=1)
     channel.basic_consume(queue='task_queue', on_message_callback=callback)

     print(' [*] En attente de messages. Pour sortir, faites CTRL+C')
     channel.start_consuming()



**3. Le Fichier Docker Compose**

C'est lui qui définit les liens entre l'API, RabbitMQ et le Worker.

     nano ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/docker-compose.yml

     services:
       # ... (db, api-auth, api-toys, redis restent identiques)

       # L'API qui reçoit le HTTP et parle à RabbitMQ
       api-heavy:
         image: timo62559/woody_api:latest
         user: root
         command: sh -c "pip install pika redis && python3 /app/main.py"
         volumes:
           - ./api/main.py:/app/main.py
           - ./api/woody.py:/app/woody.py
         deploy:
           replicas: 1

       # Le cerveau de la file d'attente
       rabbitmq:
         image: rabbitmq:3-management
         ports:
           - "15672:15672" # Interface web
           - "5672:5672"   # Port de communication
         deploy:
           replicas: 1

       # L'ouvrier qui fait le travail dans l'ombre
       worker:
         image: timo62559/woody_api:latest
         user: root
         command: sh -c "pip install pika redis && python3 /app/worker.py"
         volumes:
           - ./worker/worker.py:/app/worker.py
           - ./api/woody.py:/app/woody.py
         depends_on:
           - rabbitmq
         deploy:
           replicas: 1

       # Le Proxy qui redirige tes requêtes vers api-heavy
       reverse:
         image: timo62559/woody_rp:latest
         ports:
           - "80:80"
         volumes:
           - ./reverse-proxy/default.conf:/etc/nginx/conf.d/default.conf
         deploy:
           replicas: 1


**4. Le Fichier de Configuration Nginx** 

**C'est lui qui dit si l'URL contient /heavy, envoie ça vers le conteneur api-heavy**

     nano ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/reverse-proxy/default.conf

     server {
         listen 80;

         # Catalogue de jouets
         location /api/products {
             proxy_pass http://api-toys:5000;
         }

         # CALCUL LOURD ASYNC (Celui qui nous intéresse)
         location /api/misc/heavy {
             proxy_pass http://api-heavy:5000;
         }

         # Authentification et Commandes
         location /api/orders {
             proxy_pass http://api-auth:5000;
         }

         # Site Web (Front-end)
         location / {
             proxy_pass http://front:80;
         }
     }


**1. On nettoie tout**

     DOCKER_API_VERSION=1.41 docker compose down

**2. On lance tout en arrière-plan**

     DOCKER_API_VERSION=1.41 docker compose up -d

**3. On suit l'installation de pika**

     docker logs -f services-api-heavy-1



**Pour tester**
**202 obtenut**

     docker exec services-api-heavy-1 curl -I "http://localhost:5000/api/misc/heavy?name=victoire"

<img width="951" height="374" alt="image" src="https://github.com/user-attachments/assets/03060b38-757f-4ad0-a7da-efaa8cb4802a" />


**Message du test**

     docker exec services-redis-1 redis-cli get victoire_finale

<img width="936" height="76" alt="image" src="https://github.com/user-attachments/assets/36f0f1aa-0a6b-4c1c-ad24-7279d6098bc2" />



**Identifiez les bottlenecks qui pourraient être améliorés grâce à un Message Broker.**

Le bottleneck principal est l'endpoint /api/misc/heavy, qui exécute une fonction synchrone un calcul lourd. Actuellement, cette fonction bloque le thread de l'API, empêchant le serveur de répondre à d'autres requêtes tant que le calcul n'est pas terminé. En confiant cette tâche à RabbitMQ, on libère immédiatement l'API.


**Validez votre implémentation : gain perçu, exécution correcte et tenue à la montée en charge.**

L'utilisateur perçoit un gain immense puisque la réponse est instantanée (code 202) au lieu d'attendre 10 secondes. L'opération est toujours effectuée correctement en arrière-plan par le worker, qui stocke le résultat final dans Redis pour une consultation ultérieure. Le système tient mieux la charge car RabbitMQ joue le rôle de tampon (buffer), évitant la saturation des ressources HTTP de l'API.











## **3. API Gateway**

Une API Gateway bien conçue est un élément essentiel pour atteindre une haute scalabilité dans les architectures d’API modernes. Elle offre une abstraction simplifiée, une sécurité renforcée, une gestion efficace du trafic et une évolutivité pour répondre aux demandes croissantes.

Plusieurs solutions spécifiques existent, mais pour pas complexifier d’avantage ce TP, nous resterons sur Nginx (malgré ses limitations en version gratuite) et le loadbalancer intégré à Docker Swarm.

Vous avez déjà implémenté avec Nginx plusieurs aspects important qu’on retrouve dans une API Gateway, tels que le https et les redirections en fonction des URLs. Une API Gateway fournit d’autres fonctionnalités importantes autour de la sécurité et la gestion des sessions, mais ils sont soit trop compliqués pour ce TP, soit non disponibles en version gratuite.

Dans cet exercice, il vous est demandé de protéger votre API contre une utilisation abusive, en limitant le nombre de requêtes par minute.

Protégez votre api contre une utilisation abusive, en limitant le nombre de requêtes par minute (voir [ici](https://www.f5.com/company/blog/nginx/deploying-nginx-plus-as-an-api-gateway-part-2-protecting-backend-services/#rate-limit))
Prouvez dans votre Wiki le bon fonctionnement de cette limitation, en effectuant des mesures adéquates et convaincantes.



**On commence par modifie le fichié conf**

     nano ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/reverse-proxy/default.conf

          limit_req_zone $binary_remote_addr zone=mylimit:10m rate=1r/s;

     server {
         listen 80;

         # On applique la limite à toute l'API
         limit_req zone=mylimit burst=5 nodelay;
         limit_req_status 429; # Code erreur "Too Many Requests"

         location /api/products {
             proxy_pass http://api-toys:5000;
         }

         location /api/misc/heavy {
             proxy_pass http://api-heavy:5000;
         }

         location /api/orders {
             proxy_pass http://api-auth:5000;
         }

         location / {
             proxy_pass http://front:80;
         }
     }




     DOCKER_API_VERSION=1.41 docker compose -f woodytoys/services/docker-compose.yml restart reverse




**1. Arrête Nginx s'il tourne en dehors de Docker**

     sudo systemctl stop nginx

**2. Tue tout processus qui utilise le port 80**

     sudo fuser -k 80/tcp

**3. Relance proprement tes services**

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services
     DOCKER_API_VERSION=1.41 docker compose up -d --force-recreate reverse



## **ICI J AI EU UN PB CF EXPLICATION**

**La commande manquante**

     for i in {1..20}; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost/api/products; done

PB JE N AI QUE DES 200 AU LIU DES 429

<img width="949" height="536" alt="image" src="https://github.com/user-attachments/assets/66cd1ce7-5be1-4b95-af68-dd5a5be029b0" />


Ce que j'aurais dû avoir Une série de codes 429 Too Many Requests, prouvant que Nginx rejette les requêtes dès que le quota de 1r/m est dépassé.


















## **Recap :**

La haute scalabilité, avoir un service ultra disponible meme si beaucoup de pers en meme temps sur le site

**Découper :** Séparer l'API en 3 microservices indépendants.

**Déléguer :** Utiliser RabbitMQ pour que les calculs de 10 secondes ne bloquent plus l'utilisateur.

**Protéger :** Limiter le nombre de requêtes pour éviter de saturer les serveurs.

**Le nouveau docker-compose.yml**

Modifier le fichier dans ~/tps-admin-ii-2026-2tl2-4/woodytoys/services/ pour créer les microservices et RabbitMQ.
```version: "3.9"
services:
  # Base de données
  db:
    image: timo62559/woody_database:latest
    deploy:
      replicas: 1

  # Microservice 1 : Authentification et Commandes
  api-auth:
    image: timo62559/woody_api:latest
    deploy:
      replicas: 1

  # Microservice 2 : Catalogue (Jouets)
  api-toys:
    image: timo62559/woody_api:latest
    deploy:
      replicas: 2

  # Microservice 3 : Celui qui envoie les calculs lourds à RabbitMQ
  api-heavy:
    image: timo62559/woody_api:latest
    command: sh -c "pip install pika redis && python3 /app/main.py"
    deploy:
      replicas: 1

  # File d'attente (Le Broker)
  rabbitmq:
    image: rabbitmq:3-management
    deploy:
      replicas: 1

  # L'ouvrier qui fait le calcul lourd en arrière-plan
  worker:
    image: timo62559/woody_api:latest
    command: sh -c "pip install pika redis && python3 /app/worker.py"
    deploy:
      replicas: 2 # On peut mettre 2 workers pour aller plus vite !

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
```


**Configuration du Reverse Proxy (Aiguillage)**

Dans services/reverse-proxy/default.conf pour rediriger les URLs vers les bons microservices et activer la protection.
```
# Zone de mémoire pour limiter le trafic (1 requête par seconde)
limit_req_zone $binary_remote_addr zone=mylimit:10m rate=1r/s;
server {
    listen 8080;

    # Protection contre les abus sur toute l'API
    limit_req zone=mylimit burst=5 nodelay;
    limit_req_status 429;
    # 1. Vers le microservice Jouets
    location /api/products {
        proxy_pass http://api-toys:5000;
    }
    # 2. Vers le microservice Calculs Lourds (Async)
    location /api/misc/heavy {
        proxy_pass http://api-heavy:5000;
    }
    # 3. Vers le microservice Auth/Orders
    location /api/orders {
        proxy_pass http://api-auth:5000;
    }
    # 4. Vers le Front-end
    location / {
        proxy_pass http://front:80;
    }
}
```

**Commandes pour tout lancer**

     cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services

**Nettoyer et relancer proprement**

     docker stack rm woodystack

**Attendre 10 secondes que tout s'arrête**

     docker stack deploy -c docker-compose.yml woodystack


**Les tests de validation**

Test 1 : L'asynchronisme (Le but de RabbitMQ) Lance une requête lourde. Tu dois recevoir une réponse immédiate (202 Accepted).

      curl -I "http://localhost/api/misc/heavy?name=tim"

Test 2 : La montée en charge (Le but du Scaling) Vérifie que tes 2 workers se partagent le travail dans les logs :

      docker service logs -f woodystack_worker

Test 3 : La protection (Le but du Rate Limit) Bourrine le serveur avec 20 requêtes. Tu dois voir des erreurs 429 apparaître.

      for i in {1..20}; do curl -s -o /dev/null -w "%{http_code}\n" http://localhost/api/products; done

