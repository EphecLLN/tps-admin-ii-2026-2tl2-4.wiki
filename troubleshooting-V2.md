Nom du groupe : 2TL2-4
Noms des auteurs du bug report : Timothee

## 1. Description du bug
Le catalogue de woodytoys a un probleme, le tableau comme ci dessous ne s'affiche plus. Maintenant, seul une erreur php est afficher.

Résultat attendu :  
<img width="1924" height="526" alt="image" src="https://github.com/user-attachments/assets/af55ee22-f75d-42da-ab1f-8513547cf118" />

Résultat obtenu :  
<img width="1924" height="195" alt="image" src="https://github.com/user-attachments/assets/f119d5ca-f906-4cda-a5f4-99d4bdea69f5" />

## 2. Description du système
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


*Cette section décrit précisément la configuration dans lequel le bug se produit :* 
-  *Schéma réseau de l'infrastructure impliquée*
- *logiciels utilisés (avec leur version)*
- *configurations utilisées (pointeurs vers les fichiers)*
- *instructions pour lancer l'infrastructure, au départ d'un clone de votre repository sur les VPS de l'équipe menant l'enquête.* 

## 3. Etapes pour reproduire le bug 

*Donnez ici les instructions pour que l'équipe menant l'enquête puisse constater le bug documenté, au départ de votre infrastructure démarrée sur base de la procédure de la section précédente.* 