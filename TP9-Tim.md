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





On Mise à jour du le docker compose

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

  redis:
    image: redis:alpine
    deploy:
      replicas: 1
      placement:
        constraints: [node.role == manager]









Revere proxy maj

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


On redémare

DOCKER_API_VERSION=1.41 docker compose up -d --build

docker-compose up -d --build

# S'assurer d'être dans le bon dossier
cd ~/tps-admin-ii-2026-2tl2-4/woodytoys/services

# Reconstruire et relancer les conteneurs avec les nouvelles configurations
docker compose up -d --build








