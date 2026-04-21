Nom du groupe : 2TL2-4  
Noms des auteurs du bug report : Timothee  
Utilisation d'IAG : Reverso (correction orthographe)  

## 1. Description du bug
Le catalogue de *WoodyToys* a un problème, le tableau comme ci-dessous ne s'affiche plus. Maintenant, seule une erreur PHP est affichée.

**Résultat attendu :**  
<img width="1924" height="526" alt="image" src="https://github.com/user-attachments/assets/af55ee22-f75d-42da-ab1f-8513547cf118" />

**Résultat obtenu :**  
<img width="1924" height="195" alt="image" src="https://github.com/user-attachments/assets/f119d5ca-f906-4cda-a5f4-99d4bdea69f5" />

## 2. Description du système
### Architecture : 
```
tps-admin-ii-2026-2tl2-4/
├── projet-ngnix/
    ├── nginix/
    │   └── default.conf
    │
    ├── html/
    │   ├── blog/
    │   └── www/
    │
    ├── php/
    ├── db/
    │   └── sql/
    │       └── woodytoys.sql
    │
    └── docker-compose.yaml
```
### Logiciels et versions : 
- nginx-tp6 -> frontal, 
- php-tp6 -> exécution, 
- mariadb-tp6 -> base de données MariaDB (11.1)

Client → nginx → php → mariadb.

### Lancement des services :  
Tous les services sont lancés par le composant se trouvant dans **~/tps-admin-ii-2026-2tl2-4/projet-ngnix/**, donc déplacez-vous dans le bon dossier pour exécuter les commandes suivantes.  

**Supprimer les anciens containers et network :**  
```
sudo docker rm -f nginx-tp6 php-app-tp6 mariadb-tp6
sudo docker network rm frontend_final backend_final
```

**Lancer le compose :**  
```
export DOCKER_API_VERSION=1.41
sudo -E docker compose -p tp6-final up -d --build
```

## 3. Etapes pour reproduire le bug 
Une fois les services lancés, nous pouvons nous rendre sur le site `http://www.l2-4.ephec-ti.be/products.php` et constater l'erreur sur la page au lieu du tableau.  
<img width="1924" height="195" alt="image" src="https://github.com/user-attachments/assets/f119d5ca-f906-4cda-a5f4-99d4bdea69f5" />