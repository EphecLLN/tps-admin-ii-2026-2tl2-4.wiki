### **1. Description du bug**

**Contexte** : L'infrastructure a été segmentée en deux réseaux (frontend/backend) pour durcir la sécurité.

**Problème :** Le site products.php n'accède plus à MariaDB et affiche "Erreur de connexion".

**Symptômes :**
	La page dynamique ne fonctionne pas sans une intervention manuelle via docker network connect.
	Il existe une ambiguïté sur MARIADB_HOST (parfois mariadb, parfois mariadb-tp6) dans la documentation.


### **2. Description du système**

•	Services : nginx-tp6 (frontal), php-tp6 (exécution), et mariadb-tp6 (base de données MariaDB 11.1).
**•	Architecture attendue :**
o	nginx sur le réseau frontend.
o	mariadb sur le réseau backend.
o	php doit faire le pont entre les deux.
•	Flux : Client → nginx → php → mariadb.


### **3. Étapes pour reproduire le bug**

1.	Se placer dans le dossier projet-ngnix sur le VPS.
2.	Configurer l'API Docker : export DOCKER_API_VERSION=1.41.
3.	Lancer l'infrastructure : sudo -E docker compose -p tp6 up -d.
4.	Tenter d'accéder à https://<IP-VPS>:8443/www/products.php.
5.	Preuve du bug : Exécuter sudo docker exec php-tp6 php -r "echo gethostbyname('mariadb-tp6');". Si cela renvoie le nom d'hôte et non une IP, le bug est confirmé.



### **4. Résultat attendu vs observé**
•	Attendu : Le catalogue s'affiche directement après le up -d.
•	Observé : Une erreur de connexion persiste tant que le container PHP n'est pas raccordé manuellement au réseau backend.

