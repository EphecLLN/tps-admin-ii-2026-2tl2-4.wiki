### **1. Description du bug**

**Contexte** : 

L'infrastructure a été segmentée en deux réseaux (frontend/backend) pour augmenter la sécurité.

**Problème  :** 

Le site products.php http://www.l2-4.ephec-ti.be/products.php affiche "file not found" et / ou une erreur php, mais le pb n'est pas le php

La commande devrait afficher une ip et pas "mariadb-tp6"

     sudo docker exec php-app-tp6 php -r "echo gethostbyname('mariadb-tp6');"



### **2. Description du système**

•	Services : nginx-tp6 (frontal), php-tp6 (exécution), et mariadb-tp6 (base de données MariaDB 11.1).

**Architecture attendue :**

nginx sur le réseau frontend.

mariadb sur le réseau backend.

php doit faire le pont entre les deux.

**Flux :** Client → nginx → php → mariadb.


### **3. Étapes pour reproduire le bug**

**1. Se placer ds le dossier**

cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/

**2. Ouvrir le docker compose yml et le modifier**

**3. Modifié le "defaut.conf" ici "cd ~/tps-admin-ii-2026-2tl2-4/projet-ngnix/nginx/"**

**4. Realncer l'infrastructure**

**5. Verifier que le port 80 est bien lancé**



### **4. Résultat attendu vs observé**
•	Attendu : Le site doit afficher un catalogue bleu et blanc

<img width="884" height="373" alt="image" src="https://github.com/user-attachments/assets/888ce408-3fd8-45c3-b560-5b698fd76832" />


