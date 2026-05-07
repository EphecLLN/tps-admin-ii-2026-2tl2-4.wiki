# VPS hors service: 
*Désolé, à cause d'un problème, arrivé en dernière minute, il n'est plus possible de réaliser le bug. Nous sommes en attente de l'aide des profs pour le régler. Pensez à vérifier régulièrement que tout refonctionne. 
bonne journée et encore désolé.*
## **Bug Report : Catalogue WoodyToys**

## **1. Description du bug**

Le catalogue de WoodyToys présente un défaut technique majeur : le tableau des produits ne s'affiche plus, il affiche une erreur PHP mais ce n'est pas ca le pb.

Auteur du rapport : Timothée William Oumou

Utilisation d'IAG : Reverso (correction orthographe)

http://www.l2-4.ephec-ti.be/products.php

**Site avec le pb :** 

<img width="1924" height="195" alt="image" src="https://github.com/user-attachments/assets/f119d5ca-f906-4cda-a5f4-99d4bdea69f5" />

**Résultat attendu :**

<img width="1924" height="526" alt="image" src="https://github.com/user-attachments/assets/af55ee22-f75d-42da-ab1f-8513547cf118" />


**2. État du système (Infrastructure)**

L'architecture Docker se compose de trois containers interconnectés :

- nginx-tp6 (Frontal)

- php-app-tp6 (Exécution)

- mariadb-tp6 (Base de données)


**Pour confirmer le bug réseau, exécutez cette commande :**

     sudo docker exec php-app-tp6 php -r "echo gethostbyname('mariadb-tp6');"

Si la commande renvoie mariadb-tp6 au lieu d'une adresse IP, le container PHP est incapable de joindre la base de données.




## **3. Orientation pour la résolution**

Le problème ne vient pas du code PHP, mais de la configuration système. Deux fichiers doivent être corrigés :

## **Fichier 1 : docker-compose.yaml**

     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/


## **Fichier 2 : nginx/default.conf**

     cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/nginx



## **4. Procédure de remise en route**

Une fois les fichiers modifiés, suivez ces étapes pour appliquer les changements :

**Étape 1 : Redéploiement de l'infrastructure**

     export DOCKER_API_VERSION=1.41
     sudo docker rm -f nginx-tp6 php-app-tp6 mariadb-tp6
     sudo docker network prune -f
     sudo -E docker compose -p tp6-final up -d --build


**Étape 2 : Validation finale**

Test IP : sudo docker exec php-app-tp6 php -r "echo gethostbyname('mariadb-tp6');" (doit renvoyer une IP).

Test Web : Accédez à http://www.l2-4.ephec-ti.be/products.php